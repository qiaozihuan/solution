刚听完 Cocoly1990 讲了一大堆神秘前缀和/差分，感觉~~只能听懂这道。~~

纸片很多，不好搞，但是数字值域（$[1,m]$）很小，所以想到把每个数分类：

1. 只属于 $n_1$，归为 $m_1$ 集合；
2. 只属于 $n_2$，归为 $m_2$ 集合；
3. 都属于；
4. 都不属于。

那么设 $s_i = \{ a_i,b_i \}$，而 $M = \bigcup\limits_{i=1}^k s_i$，则有 $M\backslash(m_1\cap m_2)$ 都属于两个集合。现在的方案数 $f_1 \times f_2$：

$$\begin{aligned}f_1&=\binom{n_1+(m-|M|)-1}{|m_1|+(|M|-|m_1|-|m_2|)+(m-|M|)-1}\\&=\binom{n_1+m-|M|-1}{m-|m_2|-1}\end{aligned}$$

$$\begin{aligned}f_2&=\binom{n_2+(m-|M|)-1}{|m_2|+(|M|-|m_1|-|m_2|)+(m-|M|)-1}\\&=\binom{n_2+m-|M|-1}{m-|m_1|-1}\end{aligned}$$

发现 $f_1$ 只与 $|m_2|$ 有关，$f_2$ 只与 $|m_1|$ 有关。则

$$\sum\limits_{m_1} f_2(m_1) \sum\limits_{m_1 \cap m_2 = \varnothing} f_1(m_2)$$

那么 $m_2$ 是 $\complement_{[m]} m_1$ 的子集，用 fwt 跑一下即可。

另一个要考虑的是哪些不交 $(m_1,m_2)$ 组合是合法的。那就是 $\forall i,(a_i \notin m_1 \lor b_i \notin m_1) \land (a_i \notin m_2 \lor b_i \notin m_2)$。发现可以拆开成 $m_1,m_2$ 各自合法。这样用 fwt 的思想我们可以预处理的。总时间复杂度应当是 $\mathcal O(m2^m)$ 的，可以通过。
