设 $f_{l,r}$ 表示区间 $[l,r]$ 内的编号为最终细胞编号的概率。

有转移：
$$
f_{l,r}=\sum_{1\leq i<l\ \land \ S(i,l-1)\leq S(l,r)}{\frac{f_{i,r}}{r-i}}+\sum_{r<i\leq n\ \land \ S(r+1,i)<S(l,r)}{\frac{f_{l,i}}{i-l}}
$$
其中 $S_{l,r}=\sum_{i=l}^ra_i$，边界条件 $f_{1,n}=1$。

朴素转移是 $O(n^3)$ 的，考虑优化。

注意到当 $l$ 固定时，$S(l,r)$ 随 $r$ 的减小而减小。设 $g_{l,r}$ 表示满足 $1\leq i<l\ \land \ S(i,l-1)\leq S(l,r)$ 的最小的 $i$，有 $g_{l,r}\geq g_{l,r+1}$；另一边同理。利用单调性继承上一次转移的指针即可做到 $O(n^2)$。

第 $i$ 个答案为 $f_{i,i}$。

[Code](https://www.luogu.com.cn/paste/eyy5m183)
