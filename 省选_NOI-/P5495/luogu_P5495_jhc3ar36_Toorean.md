>对于 $b_i=\sum\limits_{d\mid i}a_d$，求 $b_1,b_2,\cdots,b_n$。
>
> $n\le 2\times 10^7$。

一个简单的想法，就是枚举所有数并计算对于其他数的贡献，这个做法是 $\mathcal O(n\log n)$ 的，无法通过，考虑优化。

设 $a$ 的因子组成的集合为 $S(a)$，那么当 $d\mid a$ 时，自然有 $S(d)\subseteq S(a)$。

由于所求为 $b_i=\sum\limits_{d\mid i} a_d$，故只需要注意所有 $d\in S(i)$ 满足 $\forall d'\in S(i)$ 且 $d'\not = d$ 的 $d$，对 $b_d$ 求和即可。

对于第二个性质，实际上等价于 $i$ 为一个质数与 $d$ 之积。这与埃式筛的做法不谋而合，复杂度同埃式筛，为 $\mathcal O(n\log\log n)$。

下面换一个角度来考虑这个问题。

设 $i=\prod p_k^{\alpha_k}$，$j=\prod p_k^{\beta_k}$。若 $a_i$ 对 $b_j$ 有贡献，那么必然对于任意 $k$，都有 $\alpha_k\le \beta_k$。这完全可以转化成以每个质因子为维度的高维前缀和问题，每个维度差之和为 $1$。于是考虑枚举每个质数以及每个数，统计即可。

```cpp
for (int i = 1; i <= n; i ++) {
    if (!vis[i]) for (int j = 1; j * i <= n; j ++) a[i * j] += a[j], vis[i * j] = true;
    ans ^= a[i];
}
```
