Remove all elements from a linked list of integers that have value val.

Example

Given: 1 --> 2 --> 6 --> 3 --> 4 --> 5 --> 6, val = 6

Return: 1 --> 2 --> 3 --> 4 --> 5

---
对于链表的删除添加，一定要注意头节点的操作，需要与其它节点分开处理。引入setinel作为伪头节点，可以避免分开处理简化代码。

对于删除添加操作，一般的思路都是：

定义curr指针指向当前结点，pre指针指向curr的上一个节点。本题可以用类似思路，遍历所有节点，同时保留每个节点的上一个节点，当遇到节点值是val时，删除该节点。

        new_head=pre=ListNode(0)
        pre.next=head
        while head:
            if head.val==val: 
                pre.next=head.next
            else: pre=pre.next
            head=head.next
        return new_head.next    

注意节点的操作





