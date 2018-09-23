# Version 0: Recursion 

Definition of TreeNode:

class TreeNode:

    def __init__(self, val):
        this.val = val
        this.left, this.right = None, None

class Solution:
 
    def inorderTraversal(self, root):
        res=[]
        self.traverse(root,res)
        return res

    def traverse(self,root,res):
        if root is None:
            return 
        res.append(root.val)
        self.traverse(root.left,res)        
        self.traverse(root.right,res)

---
# Version 1: Non-Recursion 

class Solution:
    
    @param root: The root of binary tree.

    @return: Preorder in list which contains node values.
 
    def preorderTraversal(self, root):
        stack = []
        result = []
        while root or stack:
            if root:
                result.append(root.val)
                stack.append(root)
                root=root.left
            else:
                root=stack.pop()
                root=root.right
        return result

