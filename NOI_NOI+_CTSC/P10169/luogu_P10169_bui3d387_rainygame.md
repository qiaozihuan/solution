想了大概 2h，感觉这道题有点反套路？

显然 $\min$ 和 $\operatorname{mex}$ 中必有一个为 $0$。设 $\operatorname{mex}+k\ge\max$ 的方案数为 $x$，$\min+k\ge\max$ 的为 $y$，$\max\le k$ 的为 $z$，那么有答案等于 $x+y-z$。$y,z$ 是容易求出的，现在求 $x$。

考虑枚举 $r$，计算有多少个 $l$ 满足条件。设 $v_i$ 表示最大的 $j\le r$ 满足 $a_i=j$，那么显然对于 $l\in(v_{i+1},\min\limits_{j=0}^iv_j]$，$[l,r]$ 的 $\operatorname{mex}$ 为 $i+1$。可以将问题转化为每次将某个数变大到比所有数都大，查询 $\sum\limits_i\sum\limits_{j=i}^{\min\{i+k+1,n\}}[v_j\in(v_{i+1},\min\limits_{l=0}^iv_l]]$。

注意到一定要满足 $v_{i+1}<\min\limits_{l=0}^iv_l$ 才会产生区间，且区间是不交的。考虑修改 $v_x$ 的影响，显然若 $v_x$ 不是前缀最小值，那么区间不会有变动；否则会将 $O(1)$ 个区间变为若干个区间（可以模拟理解一下）。由于同时出现的区间至多只有 $O(n)$ 个，所以显然增加的区间个数也是 $O(n)$ 的。

对于每个区间 $[l,r]$ 维护可行的 $[L,R]$ 表示对于 $i\in[L,R]$ 且 $v_i\in[l,r]$ 的 $v_i$ 对答案有贡献。用 ODT 维护 $[l,r]$。考虑修改 $v_x$ 对答案的变化。
