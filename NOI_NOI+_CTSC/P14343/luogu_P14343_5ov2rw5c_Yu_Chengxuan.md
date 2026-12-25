广告：本文同步发表于 [Some Interesting Problems](https://www.luogu.com.cn/article/bexnmcck)。

拆绝对值有 $|a_i - a_j| = \max(a_i - a_j, a_j - a_i)$，所以可以转化为求 $\max(a_i - a_j)$ 然后做两遍。

对于一对点对 $1 \le i < j \le n$，将其的限制拆成 $j \in [l_i + i, r_i + i]$ 和 $i \in [j - r_j, j - l_j]$。

对 $j$ 进行扫描线，则 $i$ 在 $l_i + i$ 时刻加入并在 $r_i + i + 1$ 时刻删除即可满足第一个限制。在扫描到每一个 $j$ 时维护数组 $ans_i$ 表示满足 $l = i$ 且 $r \in [i, j]$ 的区间的最大值，则需要支持：

- 单点将 $b_i$ 从 $-\infty$ 修改成 $a_i$ 和将 $b_i$ 从 $a_i$ 修改为 $-\infty$，其中 $b_i$ 是当前 $i$ 点的贡献。
- 将满足 $i \in [j - r_j, j - l_j]$ 的 $ans_i$ 和 $a_i - a_j$ 取 $\max$。
- $ans_i$ 的区间 $\max$。

一颗线段树维护两个数组即可，时间复杂度 $\mathcal{O}(n \log n)$。
