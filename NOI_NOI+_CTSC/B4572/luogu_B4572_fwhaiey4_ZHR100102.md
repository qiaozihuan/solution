基础斯特林恒等式练习题。

假设排列 $p$ 的前缀最小值分别是 $i_1, i_2, \cdots, i_k$，那么将排列分为 $k$ 段：

$$[i_1, i_2) \cup [i_2, i_3)\cup \cdots \cup [i_k, n]$$

每一段都对应着一个集合，每个集合满足首项为最小值，不同集合之间按照首项大小从大到小排序。

因此当前缀最小值个数 $k$ 固定时，该问题可以被建模为：将 $n$ 个不同元素划分进 $k$ 个无标号圆排列的方案数，很显然答案是第一类斯特林数 ${n\brack k}$。

考虑推式子：

$$\begin{aligned}
&\sum_{0\le k \le n} {n\brack k} k^d \\ 
=&\sum_{0\le k \le n} {n\brack k} \sum_{0\le i \le d}{d\brace i}k^{\underline i}\\ 
=&\sum_{0\le i \le d}{d\brace i}\sum_{0\le k \le n} {n\brack k} k^{\underline i}\\ 
=&\sum_{0\le i \le d}{d\brace i}i!\sum_{0\le k \le n} {n\brack k} \dfrac{k^{\underline i}}{i!}\\ 
=&\sum_{0\le i \le d}{d\brace i}i!\sum_{0\le k \le n} {n\brack k} \binom{k}{i}\\ 
=&\sum_{0\le i \le d}{d\brace i}i!{n+1\brack i + 1}\\ 
\end{aligned}$$

其中第三步是通过给分母补一个 $i!$，让下降幂变成二项式系数，从而使得内层和式变成斯特林卷二项式系数的形式，可以使用斯特林恒等式化简。

由于 $d \le 50, n \le 10^6$，所以可以暴力递推出两类斯特林数。单次询问的复杂度为 $O(d)$，可以接受。
