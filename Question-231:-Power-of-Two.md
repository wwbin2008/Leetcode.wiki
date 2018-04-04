Given an integer, write a function to determine if it is a power of two.

---
可以直接解。

2的幂次 x 表示成二进制一定是一个1后面若干个0，那么 x-1 一定是一个0后面若干个1，所以 x & (x-1) = 0 ，非2的幂无法得到0。

return n > 0 and not (n & n-1)