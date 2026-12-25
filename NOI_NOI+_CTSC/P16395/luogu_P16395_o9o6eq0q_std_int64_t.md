前置芝士：可持久化线段树（主席树），树上差分，最近公共祖先 LCA。默认 $1$ 为根节点。

考虑使用主席树，第 $i$ 个版本维护 $1\sim i$ 的路径中每一个权值的出现次数。定义 $u$ 在 $x\sim y$ 的路径中出现次数为 $f(u,x,y)$，$\operatorname{LCA}(x,y)$ 为 $x$ 和 $y$ 的最近公共祖先，$fa_x$ 为 $x$ 的父节点。

根据树上差分，可以得到：

$$
f(u,x,y)=f(u,1,x)+f(u,1,y)-f(u,1, \operatorname{LCA}(x,y))-f(u,1,fa_{ \operatorname{LCA}(x,y)})
$$

然后这四个式子都是用主席树维护的，令 $dep_i$ 表示 $i$ 的深度，显然 $x\sim y$ 的路径长度为 $len=dep_x+dep_y-2dep_{ \operatorname{LCA}(x,y)}+1$，那么可以仿照[【模板】可持久化线段树 2](https://www.luogu.com.cn/problem/P3834) 使用差分遍历 $x\sim y$ 的所有大于第 $\lfloor\frac{len}{k}\rfloor$ 小值的数，存进答案的 `vector` 里，代码就很好写了。

设答案集为 $K$，时间复杂度 $O((m+|K|)\log n)$，空间复杂度 $O(n\log n)$，可过。
