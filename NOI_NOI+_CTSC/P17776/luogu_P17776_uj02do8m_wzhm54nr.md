# 闲话

[安](https://www.luogu.com.cn/article/rf0vom92)[岛](https://www.luogu.com.cn/article/uj02do8m) 99！

# 思路

连通性好像没什么比较优雅的办法，空间开的下的话我们先对每张图开一个并查集来判断连通性，然后就找不到突破口了。

$1\le n\cdot m\le 10^5$ 是一个比较明显的暗示，我们试试对不同大小的 $n$ 分别写暴力。设阈值为 $T$，$N=nm\le 10^5$。

## $1\le n\le T$

直接枚举 $i,j$，贡献到她们的 $\operatorname{lca}$ 上。可以用 $O(n\log n)-O(1)$ 的 $\operatorname{lca}$ 来平衡，时间复杂度 $O(n^2m)\le O(NT)$。

## $T\le n\le 10^5$

先把答案化成一个更好求的方式。$g(f(x,y))=(A+B)\sum\limits_{i=1}^m A(i,x,y)+2A\sum\limits_{i<j}A(i,x,y)A(j,x,y)+C$。

然后树上启发式合并。第一项直接开一个大小为 $m\times n$ 的桶，$t1_{i,j}$ 统计第 $i$ 个图有多少点的代表元为 $j$，复杂度 $O(nm\log n)\le O(N\log N)$。第三项相当于对于每个 $u$ 问有多少点对 $(i,j)$ 满足 $\operatorname{lca}(i,j)=u$，这个也是好求的。问题是第二项，如果仿照第一项，那么空间复杂度会达到 $O(n^2m^2)=O(N^2)$，开不过去。我们把两个代表元压成一维（开成 `long long`，前 $32$ 位存第一个，后 $32$ 位存第二个），然后开 `unordered_map`，由于最多只会有 $O(n)$ 个点，所以空间复杂度 $O(nm^2)\le O(\frac{N^2}T)$，可以开过去了，但问题是 `unordered_map` 常数太大了，时间复杂度 $O(nm^2\log n)\le O(\frac{N^2}T\log N)$ 还是过不去。所以不能偷懒，把 `unordered_map` 换成离散化即可，时间复杂度不变，但是常数少了非常多，稳稳通过。

平衡一下复杂度，考虑到做法二常数明显较大，开到 $T=2500$ 即可。
