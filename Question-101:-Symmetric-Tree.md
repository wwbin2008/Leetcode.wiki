Given a binary tree, check whether it is a mirror of itself (ie, symmetric around its center).

---

递归，对于每个节点，检查树的左右节点值是否相等，同时判断：左节点的左子树和右节点的右子树是否对称、右节点的左子树和左节点的右子树是否对称。