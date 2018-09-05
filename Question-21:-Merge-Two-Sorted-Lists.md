Merge two sorted linked lists and return it as a new list. The new list should be made by splicing together the nodes of the first two lists.

Example:

Input: 1->2->4, 1->3->4

Output: 1->1->2->3->4->4

---

归并排序（MERGE-SORT）是建立在归并操作上的一种有效的排序算法,该算法是采用分治法（Divide and Conquer）的一个非常典型的应用。将已有序的子序列合并，得到完全有序的序列；即先使每个子序列有序，再使子序列段间有序。若将两个有序表合并成一个有序表，称为二路归并。

每次2路归并的时候，就是这题了，自己的思维老是限制在了两个链表里面，让两个链表互相修改next，而没有想过跳出来，用一个新的链表组成。

        if not l1: return l2
        if not l2: return l1
        temp=result=ListNode(0)
        while l1 and l2:
            if l1.val<=l2.val: 
                temp.next=l1
                l1=l1.next
                temp=temp.next
            else: 
                temp.next=l2
                l2=l2.next
                temp=temp.next
        if l1 is None: temp.next=l2
        else: temp.next=l1
        return result.next

开头注意 if not

temp.next=l1 not l1.val (l1赋值给temp不是了l1 value)

别忘了temp=temp.next

