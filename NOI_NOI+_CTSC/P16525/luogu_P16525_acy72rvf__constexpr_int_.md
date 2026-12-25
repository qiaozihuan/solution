太困了写点 DS 提神。

先把区间加减丢到差分数组 $c_i=a_i-a_{i-1}$ 上，重新刻画三个操作：
+ $c_l \gets c_l-1$，$c_{r+1} \gets c_{r+1}+1$
+ $c_k \gets c_k-1$，$c_{n+1} \gets c_{n+1}+1$
+ $c_{k+1} \gets c_{k+1}+1$，$c_1 \gets c_1-1$

也就是说可以免费把所有 $c_k>0$ 变成 $0$，也就是说只需要考虑负数的情况，答案为 $\sum\limits_{i=1}^{n-1} \max(0,a_i-a_{i+1})-a_1$。

分别考虑两个部分在 $[l,r]$ 对答案的贡献：
+ 对 $-a_1$，对于每一个 $a_1$ 有 $\prod\limits_{i=l+1}^r (v_i+1)$ 种不同的 $\{a_{r-l+1}\}$，故这里的总贡献为 $\sum\limits_{i=1}^{v_l} \prod\limits_{i=l+1}^r (v_i+1)$。
+ 对 $\sum\limits_{i=1}^{n-1} \max(0,a_i-a_{i+1})$，考虑对于两个相邻的 $v_i$ 和 $v_{i+1}$，根据式子 $v_i\ge v_{i+1}$ 是没有贡献的，考虑 $v_{i+1} < v_i$，枚举 $a_i$ 和 $a_{i+1}$ 并限制另一个数，贡献为 $p_i=\sum\limits_{k=0}^{v_{i+1}} k^2-\sum\limits_{k=0}^{v_{i+1}} (v_i-k)k+\sum\limits_{k=v_{i+1}+1}^{v_i} k(v_{i+1}+1)=\dfrac{v_{i+1}(v_{i+1}+1)(2v_{i+1}+1)}3-\dfrac{v_iv_{i+1}(v_{i+1}+1)}2+\dfrac{(v_{i+1}+1)(v_i+v_{i+1}+1)(v_i-v_{i+1})}2$，总贡献为 $\prod\limits_{i=l}^r(v_i+1) \sum\limits_{i=l}^{r-1}  \dfrac{p_i}{(v_i+1)(v_{i+1}+1)}$。

开两个线段树分别维护 $\sum \dfrac{p_i}{(v_i+1)(v_{i+1}+1)}$ 和 $\prod (v_i+1)$ 可以做到 $\mathcal O(q \log n \log n)$，两只 $\log$ 是因为维护区间乘打标记需要 $\mathcal O(\log(r-l+1))$ 的快速幂。
