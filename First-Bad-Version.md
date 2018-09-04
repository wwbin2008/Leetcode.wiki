    def firstBadVersion(self, n):
        """
        :type n: int
        :rtype: int
        """
        if n==0: return 0
        
        left=1
        right=n
        while left+1 < right:
            mid=left + (right-left)/2
            if isBadVersion(mid) == 1: right=mid
            else: left=mid
        if isBadVersion(left)==1: return left
        else: return right

pay attention that left count from 1