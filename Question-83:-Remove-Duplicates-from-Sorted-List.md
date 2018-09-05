Given a sorted linked list, delete all duplicates such that each element appear only once.

For example,

Given 1->1->2, return 1->2.

Given 1->1->2->3->3, return 1->2->3.

---

        if head==None or head.next==None:
            return head
        temp=result=head
        while temp.next:
            if temp.val==temp.next.val: temp.next=temp.next.next
            else: temp=temp.next
        return result

没必要用two pointers. 最后return result （和定义成head有关）, while temp.next not temp

