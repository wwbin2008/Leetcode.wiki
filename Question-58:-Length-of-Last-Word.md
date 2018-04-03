Given a string s consists of upper/lower-case alphabets and empty space characters ' ', return the length of last word in the string.

If the last word does not exist, return 0.

Note: A word is defined as a character sequence consists of non-space characters only.

Example:

Input: "Hello World"
Output: 5

---
可以用内置函数解决： len(s.strip().split(" ")[-1]) if s.split() != [] else 0

s.strip()默认删除空白符, split(" ")以空格分开

可以算两个数列长度相减






