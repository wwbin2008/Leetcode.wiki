Given a linked list, determine if it has a cycle in it.

Follow up:
Can you solve it without using extra space?

---
could use hash table O(n) or two pointers O(1).

        slow=fast=head
        while fast and fast.next:(注意停止条件)
            slow=slow.next
            fast=fast.next.next
            if slow == fast: （确实有slow和fast相等）
                return True
        return False
