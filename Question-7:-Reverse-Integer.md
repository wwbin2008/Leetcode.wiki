Given a 32-bit signed integer, reverse digits of an integer.

Example 1:

Input: 123
Output:  321
Example 2:

Input: -123
Output: -321
Example 3:

Input: 120
Output: 21

Note:
Assume we are dealing with an environment which could only hold integers within the 32-bit signed integer range. For the purpose of this problem, assume that your function returns 0 when the reversed integer overflows.

---
Clever way: 

result=result*10+x%10
            
x=x//10

Also we can reverse the string:

        if x < 0:

            x = int(str(x)[::-1][-1] + str(x)[::-1][:-1])

        else:

            x = int(str(x)[::-1])

Note: int(str(x)[::-1]) 后0自动消失












