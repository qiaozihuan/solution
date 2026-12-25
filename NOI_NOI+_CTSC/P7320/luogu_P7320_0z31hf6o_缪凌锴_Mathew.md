和别的题解基本一样，树上构造方法有所不同。

先提 dfs 树，设有 $k$ 个叶子（根度数为 $1$ 不算叶子）。

显然 $k$ 个叶子内部没有连边，因为无向图 dfs 树没有横叉边。

所以叶子集是独立集，$k\ge\left\lfloor\dfrac{n}{3}\right\rfloor$ 就做完了。

有一个很经典的结论：**有 $k$ 个叶子节点的树最少需要 $\left\lceil\dfrac{k}{2}\right\rceil$ 条路径才能覆盖树上每个点。**

**注意这个结论根度数为 $1$ 也算叶子。**

设叶子大小为 $1$，其余点大小为 $0$，找到带权重心 $w$。令 $w$ 为根，$w$ 每棵子树最多 $\left\lfloor\dfrac{k}{2}\right\rfloor$ 个叶子。

于是每次找到 $w$ 剩余未匹配叶子数量最多的两个子树，各取一个叶子匹配（取它们之间的路径）。

特别地，只剩一个叶子时，取它和 $w$ 的路径。

每棵子树叶子数不超过 $\left\lfloor\dfrac{k}{2}\right\rfloor$，显然可以匹配完。

每个叶子到根的路径都被覆盖了，所以每个节点都被覆盖了。

$\left\lceil\dfrac{k+1}{2}\right\rceil>\left\lfloor\dfrac{n}{3}\right\rfloor$ 时跑这个匹配即可。

发现 $k\ge\left\lfloor\dfrac{n}{3}\right\rfloor$ 与 $\left\lceil\dfrac{k+1}{2}\right\rceil>\left\lfloor\dfrac{n}{3}\right\rfloor$ 已经包含所有情况了，必定有解。

时间复杂度 $O(n^2+m)$。

[评测记录](https://www.luogu.com.cn/record/225942356)
