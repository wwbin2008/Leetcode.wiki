[动画](https://github.com/apachecn/awesome-algorithm/blob/master/docs/Algorithm_Implementation/Python/Sort/Sort.ipynb)


* insert sort

def insertionSort(nums):

    if not nums or len(nums) == 1:
        return nums
    for i in range(1, len(nums)):
        for j in range(i):
            if nums[i] < nums[j]:
                nums[i], nums[j] = nums[j], nums[i]
    return nums

---

* quick sort

快速排序的基本思想：通过一趟排序将待排记录分隔成独立的两部分，其中一部分记录的关键字均比另一部分的关键字小，则可分别对这两部分记录继续进行排序，以达到整个序列有序。

def quick_sort(nums, start, end):
   
    #交换过程不是两数直接交换，定义key后有一个空位，逐个把数字放到不同空位中，多看多理解
    i = start
    j = end
    # 结束排序
    if i >= j:
        return
    # 保存首个数值
    key = nums[i]
    # 一次排序，i和j的值不断的靠拢，然后最终停止，结束一次排序
    while i < j:
        # 和最右边的比较，如果>=key,然后j-1，慢慢的和前一个值比较;如果值<key，那么就交换位置
        while i < j and key <= nums[j]:
            j -= 1
        nums[i] = nums[j]
        # 交换位置后，然后在和最左边的值开始比较，如果<=key,然后i+1，慢慢的和后一个值比较;如果值>key，那么就交换位置
        while i < j and key >= nums[i]:
            i += 1
        nums[j] = nums[i]
    nums[i] = key
    # 左边排序
    quick_sort(nums, start, i-1)
    # 右边排序
    quick_sort(nums, i+1, end)

---
* merge sort

def MergeSort(nums):

    if len(nums) <= 1:
        return nums
    num = int(len(nums)/2)
    # 从中间，进行数据的拆分, 递归的返回数据进行迭代排序
    left = MergeSort(nums[:num])
    right = MergeSort(nums[num:])
    return Merge(left, right)


def Merge(left, right):

    l, r = 0, 0
    result = []
    while l < len(left) and r < len(right):
        if left[l] < right[r]:
            result.append(left[l])
            l += 1
        else:
            result.append(right[r])
            r += 1
    result += left[l:]
    result += right[r:]
    return result



