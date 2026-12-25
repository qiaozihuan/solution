### 题意

给定 $m$ 张 $n$ 点无向图（每张无向图 $G_i$ 有 $k_i$ 的边数）、一棵以 $1$ 为根的树、常数 $A,B,C$。定义

$$
f(x,y)=\sum_{i=1}^{m}[x,y\text{ 在 }G_i\text{ 中连通}]\\
\qquad v(x,y)=Af(x,y)^2+Bf(x,y)+C.
$$

求

$$
\prod_{u=1}^{n}\Bigl(\sum_{\operatorname{LCA}(x,y)=u}v(x,y)\Bigr)\bmod 998244353,
$$

其中 $x,y$ 是**有序对**且允许 $x=y$。\
$n\times m\le 10^5$，$\sum k_i\le 2\times 10^5$。

### 思考

这个 $n\times m\le 10^5$ 很有意思，我们可能要使用按照某个阈值进行分治的思想，类似根号分治。\
$n$ 比较小的时候，我们对每张图跑并查集然后开一个代表连通性的 $O(n^2)$ 数组，$n^2$ 枚举点对贡献并向上传递给 LCA，那么复杂度就是 $O(mn^2+n^2\log n)$。

这一部分没有什么思维含量，主要是 $m$ 较小时的做法。
对于 $m$ 小的时候，$n$ 一般较大，那么 $O(n^2)$ 的数组以及其他一些部分就不可行了，我们重新思考。\
我们考虑怎么计算累乘后面这一些东西，显然我们直接统计是极其不方便的，我们考虑使用容斥（？）思想简化计算。\
对于这样一张图，我们定义

$$
T_u=\sum_{ \operatorname{LCA}(x,y)=u}val(x,y)
$$

$$
R_u=\sum_{x,y\in subtree(u)} val_{x,y}
$$

显然我们的 $R_u$ 更加容易统计，我们进行一个转化：

$$
T_u=R_u-\sum_{fa_c=u} R_c
$$

即总数减去不合法的方案，即减去了 LCA 非 $u$ 的情况。\
这样就转化为一个树上差分的结构，我们只要求出 $R_u$ 就可以 $O(n)$ 算出所有 $T_u$。\
然后我们尝试计算这个 $R_u$。\
根据定义：

$$
R_u=\sum_{x,y\in subtree(u)} (A\cdot f(x,y)^2+B\cdot f(x,y)+C)
$$

我们分别计算 $\sum f(x,y)^2,\sum f(x,y)$。\
我们先对于比较简单的 $f(x,y)$ 进行展开后交换求和：

$$
\sum_{x,y\in subtree(u)} f(x,y)=\sum_{x,y\in subtree(u)}\sum_{i=1}^m A(i,x,y)=\sum_{i=1}^m\sum_{x,y\in subtree(u)}A(i,x,y)
$$

后面这一部分我们可以比较清晰的表示出来，

$$
\sum_{x,y\in subtree(u)}A(i,x,y)=\sum |subtree(u)\cap C_j|^2
$$

其中 $C_j$ 为 $G_i$ 的连通块，$A(i,x,y)$ 表示 $x,y$ 在 $i$ 中的连通性。\
我们尝试做一下从下往上的一个递推。\
首先还是要对每个图跑并查集连通性，得出每个点的所属连通块。\
对于每个图单独考虑贡献（因为 $m$ 较小）。\
然后我们从下往上递推，我们考虑加入一个新的点，这个点造成的贡献是 $(siz_{col_k}+1)^2-siz_{col_k}^2$，其中 $siz_i$ 表示第 $i$ 个连通块当前加入树内的点集大小。\
你发现我们可以直接进行树上启发式合并。\
这一部分是 $O(mn\log n)$ 的。\
然后我们考虑另一个部分就是平方的那一部分。

$$
\sum_{x,y\in subtree(u)} f(x,y)^2=\sum_{x,y\in subtree(u)}(\sum_{i=1}^m A(i,x,y))^2=\sum_{x,y\in subtree(u)}\sum_{i=1}^m\sum_{j=1}^m A(i,x,y)\cdot A(j,x,y)=\sum_{i=1}^m\sum_{j=1}^m\sum_{x,y\in subtree(u)}A(i,x,y)\cdot A(j,x,y)
$$

考虑后面部分怎么求。\
我们定义 $C_{a,b}$ 为在 $i$ 图属于 $a$ 在 $j$ 图属于 $b$ 连通块的点集。\
那么还是一样的：

$$
\sum_{x,y\in subtree(u)}A(i,x,y)\cdot A(j,x,y)=\sum |subtree(u)\cap C_{a,b}|^2
$$

坏消息是我们不能开一个 $O(n^2)$ 的数组来记录 $siz$ 了。\
那怎么办呢？我们考虑到很多的 $C_{a,b}$ 是~~滚木~~不存在的，实际只有 $n$ 个会有值，那我们使用 `unordered_map` 来存就可以了，一样的，当然大概率被卡常所以我们可以手写一个 hash 表。\
复杂度是 $O(m^2n\log n)$ 的，常数略大。\
最后一项直接 $C\times siz_u^2$ 就可以了，不用在意。\
总复杂度 $O(m^2n\log n)$。\
我们平衡一两项复杂度即可，我这里取了 $lim=1200$。\
那么就推完了。\
记得求完 $R_u$ 再差分回 $T_u$。\
[完整代码](https://www.luogu.com.cn/paste/fxi5yans)。
