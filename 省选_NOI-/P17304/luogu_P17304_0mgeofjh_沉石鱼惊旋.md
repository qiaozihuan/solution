一些性质：以 $r$ 为根时候，$\operatorname{lca}(u,v)$ 是以 $1$ 为根时，$\operatorname{lca}(u,v),\operatorname{lca}(u,r),\operatorname{lca}(v,r)$ 里最深的那个。并且三个点本质只有不超过 $2$ 个 LCA。并且最深的一定只出现一次。

这很好！这说明，除了最深的，三个 LCA 异或起来，其实就是 $\operatorname{lca}_r(u,v)$！

那么我们可以把求的东西等价为 $\bigoplus_{1\leq u\lt v\leq n}\operatorname{lca}(u,v)\oplus\operatorname{lca}(u,u\oplus v)\oplus\operatorname{lca}(v,u\oplus v)$。

我们把它形式改一改。是 $(\bigoplus_{1\leq u\lt v\leq n}\operatorname{lca}(u,v))\oplus(\bigoplus_{1\leq u\lt v\leq n}\operatorname{lca}(u,u\oplus v))\oplus(\bigoplus_{1\leq v\lt u\leq n}\operatorname{lca}(u,u\oplus v))$。

而如果我们把 $\bigoplus_{1\leq v\lt u\leq n}\operatorname{lca}(u,u\oplus v)$ 换个表示方法呢？就是 $(\bigoplus_{1\leq u,v\leq n}\operatorname{lca}(u,u\oplus v))\oplus (\bigoplus_{1\leq u\lt v\leq n}\operatorname{lca}(u,u\oplus v))\oplus (\bigoplus_{1\leq u\leq n}\operatorname{lca}(u,u\oplus u))$。

注意，如果我们以 $0$ 为根，则 $\bigoplus_{1\leq u\leq n}\operatorname{lca}(u,u\oplus u)=0$。这一项可以忽略不计。而 $\bigoplus_{1\leq u,v\leq n}\operatorname{lca}(u,u\oplus v)$ 本质就是 $\bigoplus_{1\leq u,v\leq n}\operatorname{lca}(u,v)$，因为 $n$ 是 $2$ 的整次幂，$u\oplus v$ 去遍了全集。

这样一抵消，我们的形式就非常的好看：$\bigoplus_{1\leq v\leq u\leq n}\operatorname{lca}(u,v)$。

我们把 $u=v$ 的情况单独拉出来，剩下的就是无序二元组的 $\operatorname{lca}$ 异或和。这个只要枚举 $\operatorname{lca}$ 知道子树大小的奇偶性就能求出来 $\operatorname{lca}$ 需要被异或几次。

最终复杂度 $\mathcal O(n)$，只要一次 DFS 求子树大小。
