Given two binary trees, write a function to check if they are the same or not.

Two binary trees are considered the same if they are structurally identical and the nodes have the same value.

---

树相关的问题一般用递归的方法最好理解。如果两棵树对应的节点都为空，则相等；如果值相等，那么就分别判断它们的左右子树是否相等，否则认为两棵树不相等。