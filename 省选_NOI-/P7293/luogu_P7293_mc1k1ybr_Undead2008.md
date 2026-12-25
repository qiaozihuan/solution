[题目传送门](https://www.luogu.com.cn/problem/P7293)

提供一个和现有题解均不同的做法。

首先从 $(1,1,\dots,1)$ 走到 $(a_1,a_2,\dots,a_K)$ 的最短距离为 $D$ 等价于在 $G_1$ 中存在一条长度为 $D$ 的从 $1$ 到 $a_1$ 的路径，在 $G_2$ 中存在一条长度为 $D$ 的从 $1$ 到 $a_2$ 的路径，依此类推，且不存在满足上述条件的 $D'\le D$。

设对于 $G_i$ 的 $j$ 号节点，由 $G_i$ 的 $1$ 号节点到它的经过奇数条边的最短路为 $a_{i,j}$，经过偶数条边的最短路为 $b_{i,j}$。则答案为

$$\sum_{i_1\in G_1}\sum_{i_2\in G_2}\dots\sum_{i_K\in G_K}\min(\max_{1\le j\le K}a_{j,i_j},\max_{1\le j\le K}b_{j,i_j})$$

发现外面的 $\min$ 和里面的 $\max$ 结合起来不好直接维护，考虑到 $\min(a,b)=a+b-\max(a,b)$，可以把 $\min$ 拆掉变成这个样子：

$$\sum_{i_1\in G_1}\dots\sum_{i_K\in G_K}\max_{1\le j\le K}a_{j,i_j}+\sum_{i_1\in G_1}\dots\sum_{i_K\in G_K}\max_{1\le j\le K}b_{j,i_j}-\sum_{i_1\in G_1}\dots\sum_{i_K\in G_K}\max(\max_{1\le j\le K}a_{j,i_j},\max_{1\le j\le K}b_{j,i_j})$$

发现整个问题被拆成了三个一模一样的子问题，这些子问题看起来像多重背包的形式，考虑使用 dp 求解其中的一个：

设 $f_{i,j}$ 为考虑了 $i$ 张图，$a$ 的最大值为 $j$ 的方案数，则对于第 $i$ 张图的 $k$ 号节点有转移方程：

$$f_{i,\max(a_{i,k},j)} \leftarrow f_{i,\max(a_{i,k},j)}+f_{i-1,j}$$

虽然这个状态数是 $O(mK)$ 的，但是可以用一个数组 $f$ 从 $G_1$ 一直扫描线到 $G_K$，这样就可以做到线性。

时间复杂度线性对数，因为有最短路。把最短路换成 bfs 就可以线性了。为了保证时间复杂度，在扫描之前必须按照图的大小从小到大排序，~~但是因为数据非常垃圾即使不排序也能过~~。

[代码](https://www.luogu.com.cn/paste/llear5lc)
