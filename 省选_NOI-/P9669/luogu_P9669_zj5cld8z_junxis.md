### Preface
赛时写的，没调出来开摆了，感恩 @Xiaohuba。

### Analysis

我们记 $f(i,j,k)$ 表示 $i$ 的**兄弟**（不包括 $i$）中选了 $j$ 个，$sz$ 之和为 $k$ 的方案数。

从而计算出 $g(i,k)$ 表示 $i$ 的 dfs order 比其父亲大 $k$ 的方案数。

具体地，$g(i,k)=\sum\limits_{j}f(i,j,k-1)$。

接着，记 $ans(i,j)$ 为答案。

有 $ans(i,j) = \sigma(i)\sum\limits_{k<j}ans(p,j-k)\times g(i,k)$。

其中 $\sigma(i)$ 为 $i$ 子树内部排列的方案，$p$ 为 $i$ 的父亲。
　
 
你会发现不对。


因为在这个过程中，你给 $ans$ 乘了 $\sigma$，那么在计算他的儿子的时候儿子的排列已经算在那个 $\sigma$ 里了。

那么我们修改一下，求和号里的每一项除掉一个 $\sigma(i)\times (b - 1)!$。

其中 $b$ 为 $p$ 的孩子个数。

表示把内部排列钦定掉。

然后神奇地发现 $\sigma$ 可以约掉。

边界条件 $ans(1,1)=\sigma(1)$。

做完了？

还没有。

$f$ 如果直接树上背包，是 $O(n^4)$ 的。

我们考虑使用[这题](https://atcoder.jp/contests/abc321/tasks/abc321_f)的 trick，先求出所有儿子的背包，再在计算 $i$ 时撤销掉 $i$ 的贡献，就可以通过本题了。

时间复杂度 $O(n^3)$。

对不起，@Xiaohuba。
