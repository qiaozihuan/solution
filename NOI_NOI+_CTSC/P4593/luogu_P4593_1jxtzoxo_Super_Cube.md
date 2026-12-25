# Solution

$k=m+1$ 是能直接看出来的。

先给 $a$ 从小到大排序，并令 $a_0=0$。

$$\sum_{i=0}^m \sum_{j=1}^{n-a_i}j^{m+1}-\sum_{j=i+1}^m(a_j-a_i)^{m+1}$$

对于每次亵渎会删掉一整个连续段，后面的所有数都会做出贡献，而不存在的部分需要减去。

那一大坨自然数幂和直接套用 [CF622F](https://www.luogu.com.cn/problem/solution/CF622F)。

时间复杂度 $O(Tm^2)$。
