碰到让你找所有方案的题，一定是DFS. 90%DFS的题，要么是排列，要么是组合

一般来说，如果面试官不特别要求的话，DFS都可以使用递归(Recursion)的方式来实现。

递归三要素是实现递归的重要步骤：

• 递归的定义
• 递归的拆解
• 递归的出口

---
Combination Sum 限制了组合中的数之和

• 加入一个新的参数来限制

Subsets 无重复元素，Combination Sum 有重复元素

• 需要先去重

Subsets 一个数只能选一次，Combination Sum 一个数可以选很多次

• 搜索时从 index 开始而不是从 index + 1