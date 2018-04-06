Write a program to find the node at which the intersection of two singly linked lists begins.


For example, the following two linked lists:

A:          a1 → a2

                   ↘

                     c1 → c2 → c3

                   ↗            

B:     b1 → b2 → b3

begin to intersect at node c1.


Notes:

If the two linked lists have no intersection at all, return null.

The linked lists must retain their original structure after the function returns.

You may assume there are no cycles anywhere in the entire linked structure.

Your code should preferably run in O(n) time and use only O(1) memory.

---
思路一

假设两个链表有交叉，那么交叉后的长度是一样的，而交叉前的长度可能不一致。如果我们将两个链表的交叉前的长度截成一致，那么就可以同时遍历两个链表，判断是否有相交节点。截断交叉前的不同长度等价于截断两个完整链表的不同长度。此方法需要计算两个链表长度。

思路二

事实上，可以不用计算两个链表的长度，因为本质上我们关心的是让两个链表的指针同时到达交叉点。我们可以定义两个指针，让它们都将两个链表都遍历一遍，那么它们走的总长度是一样的，倘若两个链表相交，那么这两个指针一定会在某个地方相等 （**因为最后部分相同**）。





