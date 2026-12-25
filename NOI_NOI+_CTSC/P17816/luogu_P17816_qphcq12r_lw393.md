显而易见的，存在一个结论是：

$$
S(n) = 1\oplus2\oplus\cdots\oplus n = \begin{cases}
  n & n\equiv 0\pmod 4\\
  1 & n\equiv 1\pmod 4\\
  n + 1 & n\equiv 2\pmod 4\\
  0 & n\equiv 3\pmod 4\\
\end{cases}
$$

所以直接写出答案求和式：

$$
Ans = \sum_{i=x}^y\sum_{j=1}^t i^k[i^k \bmod2 = 0]+[i^k\bmod 4 = 1 或 2]
$$

我们将加法拆开，后面两个容易直接 $O(1)$ 求出，我们只需要求加法的前一项：

$$
 \sum_{i=x}^y\sum_{j=1}^t i^k[i^k \bmod2 = 0]
$$

它是一个可以差分的式子，这样看待：

设 $P(n) = \sum_{i=1}^n\sum_{j=1}^t(2i)^j$，

那么上式可写作：$P(\lfloor\frac y2\rfloor)-P(\lfloor\frac {x-1}2\rfloor)$。

考虑快速求出 $P(n)$。

他可以写成：

$$
P(n) = P(n-1)+\frac{(2n)^{t+1}-2n}{2n-1}
$$

明显可以进行插值。

列出插值公式：

$$
S(n) = \sum_{i=0}^{t+1} S(i)\prod_{j\ne i,\, 0\le j\le t+1}\frac{n-j}{i-j}
$$

后面的式子可以直接前后缀积处理，做到单次插值 $O(n)$。
