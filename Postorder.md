class Solution:
   
    @param root: The root of binary tree.

    @return: Postorder in ArrayList which contains node values.
    
    result = []
    
    def traverse(self, root):
        if root is None:
            return
        self.traverse(root.left)
        self.traverse(root.right)
        self.results.append(root.val) 



    def postorderTraversal(self, root):
        self.results = []
        self.traverse(root)
        return self.results