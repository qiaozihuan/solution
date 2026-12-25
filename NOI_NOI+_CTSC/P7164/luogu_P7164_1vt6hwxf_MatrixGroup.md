>凸包加线段树，码量越写越绷不住。
>
>线段树加凸包，常数遇水变大变高。

## 题意

给定长度均为 $n$ 的序列 $a$ 和 $b$，求 $\max\limits_{1\le l\le r\le n}(r-l+1)\cdot(\min\limits_{i=l}^ra_i)\cdot(\min\limits_{i=l}^rb_i)$。

$n\le2\times10^5$

## 题解

考虑分治。只需考虑 $l\in [L,M],r\in (M,R]$ 的答案。

对于每个 $i\in [L,M]$，预处理 $c_i=\min\limits_{j=i}^Ma_i,d_i=\min\limits_{j=i}^Mb_i$。对于每个 $i\in(M,R]$，预处理 $c_i=\min\limits_{j=M+1}^ia_i,d_i=\min\limits_{j=M+1}^ib_i$。那么问题转化为最大化 $\min(c_l,c_r)\min(d_l,d_r)(r-l+1)$。

由于对称性，不妨设 $c_l\le c_r$。分两种情况：

- $d_l\ge d_r$
- $d_l\le d_r$（注意 $d_l=d_r$ 时两种都计算没有问题）

在每种情况中，固定 $l/r$，符合要求的 $r/l$ 都是一个区间。

如果是 $c_l\le c_r,d_l\le d_r$，那么答案是 $c_ld_l(r-l+1)$，只需最大化 $r$ 即可。

如果 $c_l\le c_r,d_r\ge d_l$，那么答案是 $c_ld_r(r+1)-c_ld_rl$。

这是一个点积的形式。考虑用线段树维护 $(-c_ll,c_l)$ 的凸包，二分查询与 $(d_r,(r+1)d_r)$ 点积最大的即可。复杂度 $O(n\log^3n)$，无法通过。

注意到 $(d_r,(r+1)d_r)$ 斜率是单调的。因此最优决策点也是单调的。双指针维护即可。复杂度 $O(n\log^2n)$。

本题细节略多，可以参考[代码](https://loj.ac/s/1908340)。
