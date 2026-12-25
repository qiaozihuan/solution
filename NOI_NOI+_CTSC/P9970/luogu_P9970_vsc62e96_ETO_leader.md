这里讲一个比 std 多一个 $\log$ 但能过的做法。

首先根据 [CF1870E](https://www.luogu.com.cn/problem/CF1870E) 的解法，我们知道满足 $\forall l<l_1\le r_1<r$ 都有 $\text{mex}\{a_l\cdots a_r\}<\text{mex}\{a_{l_1}\cdots a_{r_1}\}$ 的 $(l,r)$ 数量是 $O(n)$ 的。

在这道题里面我们采用 1870E 的处理方式找出所有满足条件的 $(l,r)$，可以使用主席树+二分优化到 $O(n\log^2n)$。


我们把那满足条件的区间 $[l,r]$ 称为最小 $\text{mex}$ 区间，则我们对于每个最小 $\text{mex}$ 区间 $[l,r]$ 考虑最大的 $k$ 使得存在一个长度为 $k$ 的区间包含 $[l,r]$ 且这个区间的 $\text{mex}$ 等于 $[l,r]$ 的 $\text{mex}$。

容易发现 $k$ 为 $r$ 右边的第一个 $\text{mex}\{a_l\cdots a_r\}+1$ 的出现位置 $-$ $l$ 左边的第一个 $\text{mex}\{a_l\cdots a_r\}+1$ 出现位置 $-1$，这个过程可以线性预处理，时间复杂度是 $O(n)$。

最后我们用 ```std::set``` 维护每个时刻不存在的 $\text{mex}$，则每个时刻的答案是 ```set``` 里的最小值，时间复杂度 $O(n\log n)$。

总时间复杂度 $O(n\log^2n)$，可以通过。

~~代码里的主席树部分是贺的队友的所以就不放了...~~

[Code](https://loj.ac/s/1957162)
