Given a linked list and a value x, partition it such that all nodes less than x come before nodes greater than or equal to x.

You should preserve the original relative order of the nodes in each of the two partitions.

Example:

Input: head = 1->4->3->2->5->2, x = 3
Output: 1->2->2->4->3->5

---
        if head is None or head.next is None: return head
        result1=temp1=ListNode(0)
        result2=temp2=ListNode(0)
        while head:
            if head.val<x: 
                temp1.next=head
                temp1=temp1.next
            else: 
                temp2.next=head
                temp2=temp2.next
            head=head.next
        temp1.next=result2.next
        temp2.next = None
        return result1.next

result1,temp1 和 result2,temp2 要分开定义

不能用一个temp。定义两个序列

最后用temp1.next，用result1.next是头上一个元素不是末尾的元素

最有temp2一定要定义next为空，不然循环



