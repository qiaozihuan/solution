猎奇逆天做法，能想出这个做法的这辈子有了。

钦定 $d$ 为根，转化题意，发现等价于找一个从 $d$ 出发，到 $d$ 结束的路径 $P$（$d=P_1=P_t$）。设点 $i$ 在 $P$ 中的出现次数为 $c_i$，$\forall i,c_i\le k_i$。并且至少存在一个点 $c_i\le k_i-1$，这个点就是题目中的起点。由于最后 $d$ 这里的路径是连起来的，所以需要 $k_d\leftarrow k_d+1$。

设 $f_{u,0/1}$ 表示从 $u$ 出发，在 $u$ 子树中走，走到 $u$ 结束路径的最大收益，并且是否（$1/0$）一定存在一个路径上的点 $i$，使得 $c_i\le k_i-1$。转移方程，设 $A_v=f_{v,0}+w_{u,v},B_v=f_{v,1}+w_{u,v}$。$f_{u,0}$ 等于 $\{A_v : v\in son_u\}$ 的前 $k_u-1$ 大值之和。然后是 $f_{u,1}$，那个 $c_i\le k_i-1$ 的点可以是 $u$ 本身，答案是上述集合的前 $k_u-2$ 大值之和；也可以是 $u$ 子树中的一个点，答案就是，在 $A_v$ 和 $B_v$ 中选 $k_u-1$ 个，并且一定要有一个 $B_v$。写成数学形式就是 $\max_{S\subseteq son_u,p\in S}{\sum_{i\in S\backslash p}A_i+B_p}$。发现这个东西等价于 [CF730I Olympiad in Programming and Sports](https://codeforces.com/problemset/problem/730/I)。可以用模拟费用流解决，维护 $4$ 个优先队列即可，$O(n\log n)$。[我写了，跑得飞快。](https://www.luogu.com.cn/record/283157406)
