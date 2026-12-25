一道套着字符串皮的博弈论经典题目（其实就是 [这篇博客](https://www.luogu.com/article/7hk1nffs)）。在 trie 上考虑：

> **题意.** 给定一棵树（根结点为空），Alice 和 Bob 轮流进行游戏（Alice 先手）。每人每次可以删除一条边，与根结点不相连的部分被删除。第一个无法操作的人输掉游戏。求最优策略下，谁会获胜。
>
> 结点个数 $n \le 10^6$。

这个是公平博弈游戏，考虑用 SG 函数。我们有

$$g(\mathcal T_u) = \bigoplus_{v \in \text{son}(u)}(g(\mathcal T_v)+1)$$

> **证明.** 如果一棵树 $\mathcal T$ 的 SG 值为 $x$，那么在 $\mathcal T$ 的根节点上方再连接一个 $e$ 到新的根 $R$，新树 $\mathcal T'$ 的 SG 值为 $x+1$。
>
> 首先当 $\mathcal T$ 为单点时，结论成立。归纳假设大小 $<|\mathcal T|$ 的树都成立。
>
> 考虑树 $\mathcal T'$ 两种操作：
>
> + 断掉 $e$，SG 值变为 $0$；
> + 断掉 $\mathcal T$ 中的边，使得 $\mathcal T$ 变成了 $\mathcal T_{\text{nxt}}$。根据归纳，此时 SG 值为 $g(\mathcal T_{\text{nxt}})+1$。
>
> 所以结论就是 $g(\mathcal T)+1$，相当于原集合平移，再和 $0$ 取 $\operatorname{mex}$。

多棵子树可以看作每棵子树并上了一条父亲边，再取异或。

这样就做完了，时间复杂度线性。
