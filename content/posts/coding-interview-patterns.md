---
title: "Fourteen Coding Interview Patterns, Explained Simply"
date: 2026-12-12T09:00:00-08:00
draft: false
tags: ["Interviews", "Coding", "Algorithms", "Data Structures", "LeetCode", "Coaching", "Teach"]
summary: "The fourteen patterns behind most coding interview questions, each with the words that give it away, a plain explanation, and links to my lessons and one LeetCode problem to try cold."
images:
  - /posts/coding-interview-patterns/lead.png
---

<div class="diagram-wide">

[![A map of fourteen coding interview patterns: on the left the words a question uses, on the right the pattern to reach for](/posts/coding-interview-patterns/lead.png)](/posts/coding-interview-patterns/lead.png)

</div>

*1,300 words · 7 min read*

*Disclaimer: This post reflects my personal views and does not represent the views of my employer or my community.*

*Caveat: This was written with research assistance from AI tools, but I curated the content, edited the draft, and cross-checked the references.*

*Image: The map above and the two diagrams in this post were created with Claude Code (Claude Fable 5.2).*

## Why this page exists

I coach candidates for coding rounds, and the [Teach](/teach/) section of this site has about eighty [coding lessons](/teach/coding/), one problem per page. What was missing is the page that sits above them: the list of patterns, and how to tell which one a new question is wearing.

The prep sites mostly agree on the list. A [2019 article by Fahim ul Haq](https://hackernoon.com/14-patterns-to-ace-any-coding-interview-question-c5bb3357f6ed) named 14 patterns. [Hello Interview](https://www.hellointerview.com/learn/code) teaches 16 sections. [NeetCode 150](https://neetcode.io/practice/practice/neetcode150) sorts its problems into 18 categories, and the [Grokking course](https://www.designgurus.io/course/grokking-the-coding-interview) from Design Gurus now lists more than 40. I read them side by side and kept the fourteen that appear on nearly every list.

**Explain it to a ten-year-old.** A pattern is a recipe card. You look at what is on the kitchen table (flour, eggs, milk) and you know to pull the pancake card. In an interview the question is the kitchen table. The words in it tell you which card to pull.

The map on top is the whole post on one screen. Each pattern below has the cue I listen for, the idea in plain words, my lessons to start with, and one LeetCode problem I have not written up, so you can try it cold.

## Arrays and strings

### 1. Hash map

The question talks about pairs, counts, duplicates or groups. Think of the coat check at a wedding: you hand over a ticket and get your coat in one step, without walking along the whole rack. You spend some memory, and a search through every pair becomes a single pass. Start with [Two Sum](/teach/coding/two-sum/) and [Group Anagrams](/teach/coding/group-anagrams/). Then try [Longest Consecutive Sequence](https://leetcode.com/problems/longest-consecutive-sequence/).

### 2. Two pointers

The row is sorted and you want a pair, or the two ends matter. Two children start at opposite ends of a line and walk towards each other. Every step rules out one candidate for good. Start with [3Sum](/teach/coding/3sum/), [Container With Most Water](/teach/coding/container-with-most-water/) and [Move Zeroes](/teach/coding/move-zeroes/). Then try [Two Sum II](https://leetcode.com/problems/two-sum-ii-input-array-is-sorted/).

### 3. Sliding window

The question asks for the longest, shortest or best run of neighbours: a substring, a subarray, the last five minutes of a log. Slide a frame along the row. Add what comes in on the right and drop what leaves on the left. Start with the [fixed-length window](/teach/coding/sliding-window-fixed-length/), then [Longest Substring Without Repeating Characters](/teach/coding/longest-substring-without-repeating/) and [Minimum Window Substring](/teach/coding/minimum-window-substring/). Then try [Longest Repeating Character Replacement](https://leetcode.com/problems/longest-repeating-character-replacement/).

<div class="diagram-wide">

[![Three panels: two pointers closing in on a pair in a sorted row, a sliding window moving one step along a row, and a slow and a fast pointer going round a linked list with a loop](/posts/coding-interview-patterns/pointers.png)](/posts/coding-interview-patterns/pointers.png)

</div>

*Patterns 2, 3 and 9 side by side. All three walk a row once, where the brute-force answer walks it many times.*

### 4. Prefix sum

You are asked for the sum of many different ranges. Write the running total beside every box once, like the distance markers on a motorway. The distance between any two towns is then one subtraction. Start with [Subarray Sum Equals K](/teach/coding/subarray-sum-equals-k/) and [Product of Array Except Self](/teach/coding/product-of-array-except-self/). Then try [Range Sum Query](https://leetcode.com/problems/range-sum-query-immutable/).

### 5. Binary search

The input is sorted, or the question asks for the smallest value that still works. It is the guess-my-number game: say the middle, hear "higher" or "lower", and half the choices are gone. Start with [Binary Search](/teach/coding/binary-search/) and [Search in Rotated Sorted Array](/teach/coding/search-in-rotated-sorted-array/). [Koko Eating Bananas](/teach/coding/koko-eating-bananas/) shows the "smallest that works" version. Then try [Find Minimum in Rotated Sorted Array](https://leetcode.com/problems/find-minimum-in-rotated-sorted-array/).

## Order and priority

### 6. Stack

Brackets that must match, or "the next bigger item to the right". A stack is a pile of plates: the last plate on is the first one off. If you keep the pile in order, each item goes on once and comes off once. Start with [Stacks](/teach/coding/stacks/), [Daily Temperatures](/teach/coding/daily-temperatures/) and [Min Stack](/teach/coding/min-stack/). Then try [Largest Rectangle in Histogram](https://leetcode.com/problems/largest-rectangle-in-histogram/), which is hard.

### 7. Heap

Top K, K-th largest, or the median of numbers that keep arriving. A heap is a hospital waiting room where the most urgent patient is always seen next, and nobody bothers to sort the rest of the room. Start with [Top K Frequent Elements](/teach/coding/top-k-frequent-elements/) and [Kth Largest Element](/teach/coding/kth-largest-element-in-array/). [Find Median from Data Stream](/teach/coding/find-median-from-data-stream/) uses two heaps, and [Merge k Sorted Lists](/teach/coding/merge-k-sorted-lists/) uses one to merge many lists. Then try [K Closest Points to Origin](https://leetcode.com/problems/k-closest-points-to-origin/).

### 8. Intervals

Meetings, bookings, anything with a start and an end. Sort by start time first. After that, each interval only has to be compared with the one before it. Start with [Intervals](/teach/coding/intervals/), [Merge Intervals](/teach/coding/merge-intervals/) and [Meeting Rooms](/teach/coding/meeting-rooms/). Then try [Insert Interval](https://leetcode.com/problems/insert-interval/).

## Linked lists, trees and graphs

### 9. Fast and slow pointers

A linked list that might loop, or you need its middle. Picture two runners, one twice as fast as the other. On a circular track the fast one laps the slow one. On a straight road the fast one simply finishes first, and the slow one is at the halfway mark. Start with [Detect a Cycle in a Linked List](/teach/coding/linked-list-cycle/). Then try [Middle of the Linked List](https://leetcode.com/problems/middle-of-the-linked-list/) and [Find the Duplicate Number](https://leetcode.com/problems/find-the-duplicate-number/).

### 10. Linked list pointers

Reverse or re-link a list without building a second one. It is a conga line where each dancer lets go and turns to hold the person behind. Remember who was in front of you before you let go, or you lose the rest of the line. Start with [Reverse a Linked List](/teach/coding/reverse-a-linked-list/) and [Merge Two Sorted Lists](/teach/coding/merge-two-sorted-lists/). Then try [Reverse Linked List II](https://leetcode.com/problems/reverse-linked-list-ii/).

### 11. Tree BFS and DFS

With a tree, ask one thing first: do I need it level by level, or branch by branch? Breadth-first search (BFS) is the school photo, one row at a time. Depth-first search (DFS) is exploring a cave: follow one tunnel to the end, come back, take the next. Start with [Level Order Traversal](/teach/coding/binary-tree-level-order-traversal/) for BFS. For DFS, do [Invert a Binary Tree](/teach/coding/invert-a-binary-tree/) and [Lowest Common Ancestor](/teach/coding/lowest-common-ancestor/). Then try [Maximum Depth of Binary Tree](https://leetcode.com/problems/maximum-depth-of-binary-tree/).

<div class="diagram-wide">

[![The same seven-node tree drawn twice, numbered in breadth-first order on the left and depth-first order on the right](/posts/coding-interview-patterns/bfs-dfs.png)](/posts/coding-interview-patterns/bfs-dfs.png)

</div>

*The numbers are the order of visiting. Same tree, same nodes, a different question answered.*

### 12. Graph traversal

A grid, a network, or a list of prerequisites. It is the same BFS and DFS, with a "visited" list so you do not walk in circles. Two relatives are worth knowing: topological sort answers "what has to come first", and union-find answers "are these two connected". Start with [Number of Islands](/teach/coding/number-of-islands/), [Course Schedule](/teach/coding/course-schedule/) and [Connected Components with Union-Find](/teach/coding/connected-components-union-find/). Then try [Number of Provinces](https://leetcode.com/problems/number-of-provinces/).

## Searching over choices

### 13. Backtracking

Every combination, every path, every way to place something. Walk a maze with a piece of chalk. Try a turn and mark it. At a dead end, step back and rub the mark out. Start with [Subsets](/teach/coding/subsets/) and [Word Search](/teach/coding/word-search/). Then try [Permutations](https://leetcode.com/problems/permutations/).

### 14. Dynamic programming

Count the ways, or find the cheapest or the longest. Take a staircase you climb one or two steps at a time. The ways to reach step ten are the ways to reach step nine plus the ways to reach step eight. Write each answer down once and reuse it. Start with [Climbing Stairs](/teach/coding/climbing-stairs/), [House Robber](/teach/coding/house-robber/) and [Coin Change](/teach/coding/coin-change/). Then try [Longest Common Subsequence](https://leetcode.com/problems/longest-common-subsequence/).

## Also worth knowing

Greedy means taking the best choice available now, when you can argue it never hurts later; see [Task Scheduler](/teach/coding/task-scheduler/). A trie stores words letter by letter for prefix lookups; see [Implement Trie](/teach/coding/implement-trie/). Bit tricks come up less often, and [Single Number](https://leetcode.com/problems/single-number/) is the one to know.

## How to practise

Pick two problems per pattern before you pick a third for any of them. For each one, say the cue out loud before you write a line: "sorted, pair, so two pointers". If you cannot name the pattern in the first two minutes, practise that step. The typing is the easy part.

If time is short, the [Tech Interview Handbook](https://www.techinterviewhandbook.org/algorithms/study-cheatsheet/) marks arrays, strings, trees and graphs as high priority and dynamic programming as low. That is patterns 1 to 5, 11 and 12 on the map.

**With AI on the table.** An assistant writes any of these fourteen in seconds. So the interview has moved one step earlier. I ask which pattern fits and why, and whether you can tell when the generated code picked the wrong one.

If you want to practise out loud with someone who interrupts, I run coding mock interviews through [IGotAnOffer](https://igotanoffer.com/en/coach/rik). The books I recommend are on the [book list](/teach/books/), and the system design version of this page is [here](/posts/system-design-interview-patterns/).

## References

- Fahim ul Haq, "14 Patterns to Ace Any Coding Interview Question", HackerNoon (May 29, 2019): https://hackernoon.com/14-patterns-to-ace-any-coding-interview-question-c5bb3357f6ed
- Hello Interview, Data Structures and Algorithms: https://www.hellointerview.com/learn/code
- NeetCode 150: https://neetcode.io/practice/practice/neetcode150
- Design Gurus, "Grokking the Coding Interview: Patterns for Coding Questions": https://www.designgurus.io/course/grokking-the-coding-interview
- Tech Interview Handbook, study cheatsheet: https://www.techinterviewhandbook.org/algorithms/study-cheatsheet/
- Tech Interview Handbook, the origin of Blind 75: https://www.techinterviewhandbook.org/best-practice-questions/
- Sean Prashad, LeetCode Patterns: https://seanprashad.com/leetcode-patterns/
- LeetCode, Top Interview 150 study plan: https://leetcode.com/studyplan/top-interview-150/
- My coding lessons on this site: [https://www.rik-kisnah.ai/teach/coding/](/teach/coding/)
- My Python cheat sheet: [https://www.rik-kisnah.ai/teach/python-cheat-sheet/](/teach/python-cheat-sheet/)
