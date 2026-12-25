## 题意简述：

给定一棵树，边有边权。所有点点权初始为 $0$，你需要维护两种操作。

- 第一种让 $x$ 子树内每一个点 $v$ 的点权增加 $dist(v,y)$。
- 第二种查询 $x$ 子树内点权和。

---

显然有 $O(n^2)$ 做法，先 $O(n \log n)$ 预处理 LCA，然后用 $O(1)$ LCA快速求就行。

接下来要优化就比较困难了，发现这个题非常适合树剖。

发现每个点的点权增加值不能简单地等于 $dist(v,x)+dist(x,y)$，这只适用于 $y$ 在 $x$ 子树外的情况。

考虑树上差分，令 $d_x=w_x-w_{fa_x}$。显然最终的点权 $a_i=\sum_{x\in path(1,i)} d_x$。

考虑如何回答询问，我们要求。
$$
\sum_{v \in subtree_x} a_v=\sum_{v \in subtree_x} \sum_{t \in path(1,v)} d_t = siz_x \sum_{v \in path(1,x)} d_v  + \sum_{v \in subtree_x} d_v \cdot siz_v \\
$$
考虑用线段树分别维护 $d_v$ 和 $d_v \cdot siz_v$ 的变化即可。	

对于 $x$，直接让他 $d_x+=dist(x,y)$。

对 $x$ 子树内的点全部 $d_v+=w_{fa_v,v}$。

但是如果 $y$ 在 $x$ 子树内，这显然是错误的。

我们需要减掉多的部分。让 $x \to y$ 这条链上的（不包含 $x$）$d_v-=2 w_{fa_v,v}$。
