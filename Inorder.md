class Solution:
  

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

 use stack:

[Solution](https://www.youtube.com/watch?v=nzmtCFNae9k)
  
        res=[]
        stack=[]
        p=root
        while p or stack:
            while p:
                stack.append(p)
                p=p.left
            #if not while, while none stop
            if stack:
                p=stack.pop()
                res.append(p.val)
                p=p.right
        return res

