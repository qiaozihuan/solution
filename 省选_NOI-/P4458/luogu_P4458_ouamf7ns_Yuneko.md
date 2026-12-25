设 $a$ 为原序列，$s1$ 为前缀和一次的 $a$ 序列，$s2$ 为前缀和两次的 $a$ 序列，那么题目等价于要求

$$
\sum_{i=l}^{r} \sum_{j=i}^{n} \sum_{k=j-i+1}^{j} a_k\\

= \sum_{i=l}^{r} \sum_{j=i}^{n} (s1_j - s1_{j-i})\\

= \sum_{i=l}^{r} (\sum_{j=i}^{n} s1_j - \sum_{j=0}^{n-i} s1_{j})\\

= \sum_{i=l}^{r} s2_n - s2_{i-1} + s2_{n-i}
$$

那么我们问题就变成了 $a$ 序列区间加，维护 $s2$ 的值。

考虑这个变化量是什么状物。

设区间 $[l,r]$ 加上了 $x$，则有：

- 若 $i < l$，则 $s2_i$ 不变。
- 若 $l \le i \le r$，则 $s2_i \gets s2_i + \frac{(i-l+1)(i-l+2)}{2} \times x$。
- 若 $r < i$，则 $s2_i \gets s2_i + \frac{(r-l+1)(r-l+2)}{2} \times x + (i-r)(r-l+1) \times x$。

拆一下这两个式子：
- $\frac{(i-l+1)(i-l+2)}{2} \times x = \frac{i^2-li+2i-li+l^2-2l+i-l+2}{2} = \frac{i^2-(3-2l)i+l^2-3l+2}{2} \times x$。
- $(i-r)(r-l+1) \times x = (ri - li + i - r^2 +lr - r) \times x$。

直接线段树维护即可。
