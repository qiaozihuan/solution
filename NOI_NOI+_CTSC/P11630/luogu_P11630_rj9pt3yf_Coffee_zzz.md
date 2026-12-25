我们首先考虑一个朴素的 $\mathcal O(TnV^2)$ 的 dp：定义 $f_{i,v}$ 表示考虑到第 $i$ 个士兵且其血量被减少了 $v$ 的答案的最大值，转移时直接枚举 $f_{i-1,w}$ 即可。

接着，我们考虑一个性质：

- 当 $b_i \ge 0$ 时：
  - 若 $v \ge a_i$ 则 $v$ 的值不变；
  - 若 $v \lt a_i$ 则 $v$ 的值要么不变要么变成 $a_i$。
- 当 $b_i \lt 0$ 时：
  - 若 $v \lt a_i$ 则 $v$ 的值不变；
  - 若 $v \ge a_i$ 则 $v$ 的值要么不变要么变成 $a_i-1$。

这个性质很好理解，因为我显然没有必要把当前的 $v$ 改到一个没有收益的地方。于是我们可以把 $a_i-[b_i \lt 0]$ 和 $0$ 放一起做离散化，同时也可以优化一下转移方程。设离散化数组为 $t$，其大小为 $s$，则 $f$ 数组的定义变为了 $f_{i,j}$ 表示考虑到第 $i$ 个士兵且其血量被减少了 $t_j$ 的答案的最大值，转移方程变为了：

- 当 $b_i \ge 0$ 时：

$$
f_{i,j}=
\begin{cases}
\max\limits_{k=1}^j(f_{i-1,k}-m\times(a_i-t_k))+b_i & a_i=t_j\\
f_{i-1,j} & a_i \gt t_j\\
f_{i-1,j}+b_i & a_i \lt t_j
\end{cases}
$$

- 当 $b_i \lt 0$ 时：

$$
f_{i,j}=
  \begin{cases}
  \max\limits_{k=j}^{s}f_{i-1,k} & a_i=t_j\\
  f_{i-1,j} & a_i \gt t_j\\
  f_{i-1,j}+b_i & a_i \lt t_j
  \end{cases}
$$

直接做的时间复杂度是 $\mathcal O(Tn^2)$ 的，我们继续优化。

容易发现最难处理的部分是 $b_i \ge 0$ 且 $a_i=t_j$ 的情况，我们考虑对这个式子进行转化：
$$
\begin{aligned}
f_{i,j}&=\max\limits_{k=1}^j(f_{i-1,k}-m\times(a_i-t_k))+b_i\\
&=\max\limits_{k=1}^j(f_{i-1,k}-m\times a_i+ m \times t_k)+b_i\\
&=\max\limits_{k=1}^j(f_{i-1,k}+ m \times t_k)-m\times a_i+b_i\\
\end{aligned}
$$
转化后这个 $\max$ 里的东西就变得好看多了。此时我们可以把第一维压掉，上线段树优化，维护 $f_k+m \times t_k$ 的最大值和 $f_k$ 的最大值，支持单点修改和区间加即可。时间复杂度 $\mathcal O(Tn \log n)$，可以通过。
