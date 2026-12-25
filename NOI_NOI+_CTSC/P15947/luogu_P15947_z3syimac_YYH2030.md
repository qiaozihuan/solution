喵喵题。

>题意：给定一棵树和一个值 $D$，树上每个点有一个权值 $a$，你需要对于每一个点 $u$ 求出：
>$$\sum_{1\le v\le n}[dis(u,v)\le D][\sum_{x\in path(u,v)}[dis(u,x)\ge a_x]\ge 1]$$
>其中，$dis(u,v)$ 为两点间距离，$path(u,v)$ 为两点间最短路径的点集。

树上路径问题，考虑点分治。

那么对于当前分治中心 $rt$，考虑如何计算。

一条路径 $(u,v)$ 合法要满足以下条件：
$$
\begin{cases}
dis(u,v)\le D\\
\exists x\in path(u,v),\ dis(u,x)\ge a_x
\end{cases}
$$

定义点集 $S$ 表示当前计算的子树，$dep_x$ 为以 $rt$ 为根时 $x$ 的深度，并且 $dep_{rt}=0$。

那么考虑把所有经过 $rt$ 的路径拆成 $u\rightarrow rt$ 和 $rt\rightarrow v$。

对于 $x$ 在 $u\to rt$ 上，$dis(u,x)=dep_u-dep_x$，条件变成 $dep_u-dep_x\ge a_x$，即 $a_x+dep_x\le dep_u$。

对于 $x$ 在 $rt\to v$ 上，$dis(u,x)=dep_u+dep_x$，条件变成 $dep_u+dep_x\ge a_x$，即 $a_x-dep_x\le dep_u$。

于是定义：
$$
h_u=\min_{x\in path(rt,u)}(a_x+dep_x)
$$
$$
f_v=\min_{x\in path(rt,v)}(a_x-dep_x)
$$

转移是简单的，那么对于点对 $(u,v)$，在 $dis(u,v)\le D$ 的前提下，合法当且仅当：
$$
h_u\le dep_u \quad \text{或} \quad f_v\le dep_u
$$

现在这个限制还是看起来不太舒服，我们可以考虑一个点分治上的经典技巧：容斥。

于是把 $dis(u,v)$ 表示为 $dep_u+dep_v$，那么对于不经过 $rt$ 的路径无法表示为这个式子，不过我们钦定现在这个是对的，在计算完后再把这部分产生的贡献减掉。

那么现在 $dis(u,v)\le D$ 这个限制就可以表示为 $dep_u+dep_v\le D$，移项得 $dep_u\le D-dep_v$。

这就是一个经典的二维数点问题了，扫描线加上树状数组维护即可，复杂度 $\mathcal{O}(n\log^2 n)$。
