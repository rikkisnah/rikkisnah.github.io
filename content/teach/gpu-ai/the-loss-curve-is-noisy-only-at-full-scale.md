---
title: "The Loss Curve Is Noisy Only at Full Scale"
date: 2026-12-07T09:00:00-08:00
difficulty: "Hard. Nothing is broken, and that is the clue"
tags: ["GPU", "NCCL", "Collectives", "Distributed Training", "Precision", "Troubleshooting"]
summary: "A very large training job has a jittery loss curve and converges slowly, but only when it runs on the whole cluster. Every node passes every check. The cause is the order in which the gradients are added up. Learn why a ring rounds n times in a row, why a tree rounds log n times, and what to change."
mermaid: true
draft: false
---

## The question

A training job runs on a hundred thousand GPUs. At full-cluster scale the loss curve is jittery and it converges slowly. At smaller scale it is fine. Every single node has clean numerics: no memory errors, no link errors. What in the collectives could cause this?

If you are stuck, I give one hint: it is algorithmic.

## Explain it to a ten-year-old

You have a hundred thousand feathers and a scale that shows only three digits. One way to weigh them: put the feathers on one at a time. Soon the pile is heavy, each new feather is too light for the scale to notice properly, and the scale rounds every single time. A hundred thousand small mistakes, one after another. The other way: weigh the feathers in pairs, then add the pairs in pairs, and so on. Now each sum joins two things of similar size, and any one feather is rounded only about seventeen times on its way to the total.

```mermaid
flowchart LR
  subgraph R["Ring: n additions in a row"]
    direction LR
    r1[g1] --> r2[+ g2] --> r3[+ g3] --> r4[+ ... + gn]
  end
  subgraph T["Tree: log n levels"]
    direction TB
    t1[g1 + g2] --> t5[sum of 4]
    t2[g3 + g4] --> t5
    t3[g5 + g6] --> t6[sum of 4]
    t4[g7 + g8] --> t6
    t5 --> t7[sum of 8]
    t6 --> t7
  end
  style r4 fill:#fed7aa,stroke:#ea580c
```

## The trick

Floating-point addition is not associative. (a + b) + c and a + (b + c) can differ in the last bit, so the order of the additions in the gradient all-reduce changes the result. A ring adds along a chain. A tree adds in levels. The number of additions is the same. What differs is how many of them depend on each other in a row, and rounding error grows with the length of that chain.

## The steps

1. **Say why the nodes are innocent.** Each node adds correctly. The error is in the order of the sum across nodes, and no per-node check can see it.
2. **Count the chain for a ring.** With n ranks, a ring all-reduce does about n dependent additions. Rounding error grows with n: linear in the worst case, closer to the square root of n in the typical case. A hundred thousand GPUs is a hundred thousand steps. If each 8-GPU server reduces locally first, it is 12,500 steps.
3. **Count the chain for a tree.** Tree, recursive halving and doubling, and Bruck-style algorithms reduce in about log n steps. For a hundred thousand ranks, log base 2 is about 17.
4. **Explain "only at full scale".** At a thousand GPUs the ring's chain is a hundred times shorter. The error grows with n, so it shows only when n is large.
5. **Test the idea before you believe it.** Run the same job with `NCCL_ALGO=Tree` and compare the loss curves. One run, one variable changed. Rule out two other causes as well: loss-scale overflow, and effects from the order of the data.
6. **Choose a remedy.**
   - Pin the algorithm with `NCCL_ALGO=Tree`, and the protocol with `NCCL_PROTO`, so the tuner does not pick a ring at large sizes.
   - Reduce in a hierarchy: inside the server over NVLink first, then across servers.
   - Reduce in FP32 even when parameters and activations are BF16. In PyTorch FSDP that is `MixedPrecision(reduce_dtype=torch.float32)`.
   - Keep gradient bucket sizes stable.
   - Use compensated (Kahan) summation where the framework supports it.

## How the facts change

- **"Why does the tuner pick a ring?"** A ring is bandwidth optimal for large messages. A tree wins on latency and on numerics. NCCL chooses by message size, and gradients are large messages. The costs are in [All-Reduce Explained](/teach/gpu-ai/all-reduce-explained/).
- **"Does the LL128 protocol change the numerics?"** No. The protocol changes how the bytes are moved. The algorithm sets the order of the additions.
- **"What about determinism from run to run?"** Pin the algorithm and the protocol. NCCL is then deterministic for a fixed topology and rank order. Accuracy and reproducibility are separate properties: a ring gives the same bits on every run for a fixed layout, and those bits carry more rounding error.
- **"Can I leave `NCCL_ALGO` set for good?"** NCCL documents that variable under debugging and advises against leaving it in production scripts. Use it to prove the cause. Then prefer a remedy the framework owns, such as the FP32 reduction.

Two cautions I give myself. NVIDIA does not publish the exact chain depths inside NCCL, so the step counts above are reasoning from the shape of each algorithm. And I have not checked the FP32 and local-reduction remedies against a vendor source. Measure them on your job.

## In GPU infrastructure

This is the ticket that burns a week of hardware time. The loss looks wrong, so someone asks for memory tests, link tests and a node-by-node diagnostic, and every one of them passes. On the fleet I work on, the rule I apply is short: when every component passes, look at what exists only at scale. Summation order is one such thing. Before anyone drains a node, ask for the cheap experiment: the same job, the same data order, one run with the tree.

Smaller number formats make it worse. BF16 keeps fewer significant bits than FP32, so each rounding step loses more. See [Number Formats: FP32 to FP8](/teach/gpu-ai/number-formats-fp32-to-fp8/).

## What I am listening for

- "Floating-point addition is not associative", said early.
- n steps against log n steps, with a number for each.
- An experiment that changes one variable, before any remedy.
- That the protocol and the algorithm are different knobs.
- No request to re-test the hardware after I said the nodes are clean.

{{< remember >}}
- **Order of addition changes the sum.** Floating point is not associative.
- **Ring: about n dependent additions. Tree: about log n.** A hundred thousand against seventeen.
- **Clean nodes, noisy loss, only at scale.** Suspect the reduction order.
- **Test with `NCCL_ALGO=Tree`.** One run, compare the curves.
- **Reduce in FP32, and locally first.** Fewer and smaller rounding steps.
{{< /remember >}}

## Go deeper

- [All-Reduce Explained](/teach/gpu-ai/all-reduce-explained/). The ring and the tree, and what each costs in time.
- [The Complete NCCL Reference Guide](/posts/nccl-complete-reference-guide/). The algorithm and protocol variables.
- [GPU and RDMA cluster debugging on Linux](/posts/gpu-rdma-cluster-debugging-on-linux/). My longer post. The last worked example is this one, with references.
- [NCCL environment variables](https://docs.nvidia.com/deeplearning/nccl/user-guide/docs/env.html). What NVIDIA says about `NCCL_ALGO` and `NCCL_PROTO`.
- [The accuracy of floating point summation](https://nhigham.com/wp-content/uploads/2023/10/high93s.pdf), Nicholas Higham. Why pairwise summation has an error bound that grows with log n.

**With AI on the table.** The assistant will explain non-associativity when you ask for it. I show you two loss curves from one job, one at a thousand GPUs and one at a hundred thousand, tell you every node is clean, and wait to see whether you ask the right question first.
