Given an array of integers, return indices of the two numbers such that they add up to a specific target.

You may assume that each input would have exactly one solution, and you may not use the same element twice.

---
Example:
Given nums = [2, 7, 11, 15], target = 9,

Because nums[0] + nums[1] = 2 + 7 = 9,
return [0, 1].

---
We can use brutal force method : O(N^2)

Method 2: first sort, then pick

        nums1=nums[:] (deep copy, since we need to locate the element in original series in the last step)

        nums1.sort() (sort 用法)

        i=0

        j=len(nums1)-1

        while nums1[i]+nums1[j]!=target:

            if nums1[i]+nums1[j]>target:

                j=j-1

            elif nums1[i]+nums1[j]<target:

                i=i+1

        a=nums1[i]

        b=nums1[j]

        for i in range(0,len(nums)):  (找元素一个从头找一个从尾找， 如果list.index()一直返回第一个元素， 碰到有相同元素情况会报错）

            if nums[i]==a: obj1=i

        for j in range(len(nums)-1,-1,-1):

            if nums[j]==b: obj2=j

        return [obj1,obj2]
        
Method 3: also we can use hash table (more efficient). 速度和method 2 similar

由于题目说了有且只有唯一解，可以考虑两遍扫描求解：第一遍扫描原数组，将所有的数重新存放到一个dict中，该dict以原数组中的值为键，原数组中的下标为值；第二遍扫描原数组，对于每个数nums[i]查看target-nums[i]是否在dict中，若在则可得到结果。 

当然，上面两遍扫描是不必要的，一遍即可，详见代码。

        keys={}

        for i in range(0,len(nums)):

            if target-nums[i] in keys:

                return [keys[target - nums[i]], i]

            if nums[i] not in keys:

                keys[nums[i]] = i





