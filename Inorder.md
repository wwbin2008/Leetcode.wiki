class Solution:
  
    @param root: The root of binary tree.

    @return: Inorder in ArrayList which contains node values.


   def inorderTraversal(self, root):
        res=[]
        self.traverse(root,res)
        return res
    def traverse(self,root,res):
        if root is None:
            return 
        self.traverse(root.left,res)
        res.append(root.val)
        self.traverse(root.right,res)
