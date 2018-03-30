Given a sorted array and a target value, return the index if the target is found. If not, return the index where it would be if it were inserted in order.

You may assume no duplicates in the array.

---
Example 1:

Input: [1,3,5,6], 5
Output: 2
Example 2:

Input: [1,3,5,6], 2
Output: 1
Example 3:

Input: [1,3,5,6], 7
Output: 4
Example 1:

Input: [1,3,5,6], 0
Output: 0

---
**Binary Search Question**

1. 二分查找适用于有序数组 

2. 等与判断尽量放在else里最后判断，但毕竟数组中不相等的情况更多，如果每次循环都判断一下是否相等，将耗费时间 

3. 至于left < right还是left <= right，我认为要视情况而定，大部分情况可以用left <= right 

4. 对于包含N个元素的表，整个查找过程大约要经过log(2)N次比较。（时间复杂度）

[[https://github.com/julycoding/The-Art-Of-Programming-By-July/blob/master/ebook/zh/04.01.md]]

用模板，最后还是要判断，只需考虑最后的情况








