We can use recursive algorithm. some need iterative algorithm (背几个程序以防问到)

计算时间复杂度，公式，看video， 二叉树时间：节点个数乘以每个节点处理时间

二叉树处理每层O(n)，一共log(n)层，nlog(n)

---

递归三要素：定义，递归拆解，递归出口

Traverse vs Divide Conquer (递归两种不同方法)：

• They are both Recursion Algorithm

• Result in parameter vs Result in return value

• Top down vs Bottom up

碰到二叉树的问题，就想想整棵树在该问题上的结果和左右儿子在该问题上的结果之间的联系是什么

---
二叉搜索树

• 左子树都比根节点小

• 右子树都不小于根节点

• 性质：中序遍历是“不下降”序列

• 功能：O(h)的时间查找，删除，插入



