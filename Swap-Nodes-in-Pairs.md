Given a linked list, swap every two adjacent nodes and return its head.

Example:

Given 1->2->3->4, you should return the list as 2->1->4->3.
Note:

Your algorithm should use only constant extra space.
You may not modify the values in the list's nodes, only nodes itself may be changed.

---

        if head is None or head.next is None: return head
        result=head
        while head and head.next:
            a=head.val
            head.val=head.next.val
            head.next.val=a
            head=head.next.next
        return result

不需要定义temp

定义temp=head， temp.val 不存在， 为什么？？



