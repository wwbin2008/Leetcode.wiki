Given an sorted integer array - nums, and an integer - target. Find the any/first/last position of target in nums.
Return -1 if target does not exist.

比O(n)更优的时间复杂度,几乎只能是O(logn)的二分法

* Time Complexity in Coding Interview

• O(1) 极少

• O(logn) 几乎都是二分法

• O(√n) 几乎是分解质因数

• O(n) 高频

• O(nlogn) 一般都可能要排序

• O(n2) 数组，枚举，动态规划

• O(n3) 数组，枚举，动态规划

• O(2n) 与组合有关的搜索

• O(n!) 与排列有关的搜索

* 面试中是否使用 Recursion 的几个判断条件 (一般用while)
1. 面试官是否要求了不使用 Recursion （如果你不确定，就向面试官询问）
2. 不用 Recursion 是否会造成实现变得很复杂
3. Recursion 的深度是否会很深
4. 题目的考点是 Recursion vs Non-Recursion 还是就是考你是否会Recursion？

* 模板

start + 1 < end

start + (end - start) / 2

A[mid] ==, <, >

A[start] A[end] ? target

* 二分位置 之 OOXX

一般会给你一个数组, 让你找数组中第一个/最后一个满足某个条件的位置, OOOOOOO...**OOXX**….XXXXXX









