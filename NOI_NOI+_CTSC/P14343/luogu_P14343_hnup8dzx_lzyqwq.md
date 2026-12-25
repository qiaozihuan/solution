小 cyx 叽里咕噜说啥呢。

首先 $|h_i-h_j|=\max\{h_i-h_j,h_j-h_i\}$，所以分开做。容易转化到以下问题：

> 长度为 $n$ 的序列 $\{h_i\}_{i=1}^n$，每个 $i$ 有取值集合 $S_i=[l_{1,i},r_{1,i}]\cup [l_{2,i},r_{2,i}]$。
>
> $q$ 次询问一个区间 $[l,r]$ 内满足 $l\le i<j\le r$ 且 $i\in S_j$ 且 $j\in S_i$ 的 $h_i-h_j$ 的最大值。
>
> $n,q\le 2\times 10^5$。

扫描 $r$，维护 $s_i$ 表示 $i$ 与 $i+1,\dots,r$ 这些位置的最大贡献。$r\rightarrow r+1$ 时，相当于要把所有 $s_i$ 对 $(i,r+1)$ 的贡献取 $\max$。那么查询就是求区间最大值。

维护 $t_i$ 表示 $h_i-h_r$，$c_i\in \{1,0\}$ 表示是否满足 $r\in S_i$ 且 $i<r$。$t_i$ 的变化是好维护的，考虑初始令 $t_i=h_i$，那么扫到一个数 $r$ 就要全局减 $h_r$，扫到 $r+1$ 之前再把 $h_r$ 加回来。接下来考虑 $c_i$ 如何维护，容易发现对于一个 $i$ 而言，使得 $c_i=1$ 的 $r$ 属于 $S_i \cap [i+1,n]$。这个范围由 $\mathcal{O}(1)$ 个区间并来，在每个区间的左端点加入 $i$，右端点的下一个位置删除 $i$ 即可。事实上本题中 $S_i$ 保证是由一个 $i$ 左边的区间和一个 $i$ 右边的区间并来，因此取交集后得到 $i$ 右边的区间。

那么，$(i,r+1)$ 有贡献，当且仅当 $c_i=1$ 且 $i\in S_{r+1}$。所以，对于 $i\in S_{r+1}$ 且 $c_i=1$ 的位置，要执行 $s_i\leftarrow \max\{s_i,t_i\}$，其余位置的 $s_i$ 不变。

考虑使用 $(\max,+)$ 矩阵乘法维护，每个位置维护一个信息 $F_i=\begin{bmatrix}s_i&t_{1,i}&t_{0,i}\end{bmatrix}$。$t_{*,i}$ 表示 $\{i\}$ 中满足 $c_i=*$ 的位置的 $t_i$ 最大值，若不存在这样的位置则为 $-\infty$。这样定义感觉很反人类，但是这是为了套上信息的合并。说人话，对于单点而言，就是把 $t_i$ 存在 $c_i$ 对应的那一维，剩下一维置 $-\infty$。

我们相当于要支持这样的操作：

- 区间 $s_i\leftarrow \max\{s_i,t_{1,i}\}$。就是 $F_i\leftarrow F_i\times \begin{bmatrix}0&-\infty&-\infty\\0&0&-\infty\\-\infty&-\infty&0\end{bmatrix}$。
- 区间（其实是全局） $t_{*,i}\leftarrow t_{*,i}+v$。就是 $F_i\leftarrow F_i\times \begin{bmatrix}0&-\infty&-\infty\\-\infty&v&-\infty\\-\infty&-\infty&v\end{bmatrix}$。
- 区间（其实是单点）$c_i$ 反转也就是交换 $t_{1,i},t_{0,i}$。就是 $F_i\leftarrow F_i\times \begin{bmatrix}0&-\infty&-\infty\\-\infty&-\infty&0\\-\infty&0&-\infty\end{bmatrix}$。

容易 $(\max,+)$ 矩阵乘法具有结合律，且对信息的合并（对应位置取 $\max$）有分配律。线段树维护即可。

认为 $n,q$ 同阶，时间复杂度 $\mathcal{O}(n\log n)$，空间复杂度 $\mathcal{O}(n)$。

我们并不需要真正实现这个矩阵乘法，可以注意到运算过程中矩阵的第一行不变，所以只需要维护 $6$ 个信息，然后手动合并。但是常数还是巨大，跑到了最劣解。
