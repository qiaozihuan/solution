我觉得有必要普及一下 st 表求 LCA 的技术啊，三老哥的点分树是不是有点夸张了。

简要说明本题做法：实际上由于这题是静态不带修，所以可以把震波板子的线段树换成普通的数组（动态开空间，或者手写内存池）。

然后二分答案，时间复杂度理应是俩老哥的。

下面介绍通过 st 表和 dfs 序来做到 $O(n\lg n)\sim O(1)$ 地查询任意两点 LCA 的技术。预处理操作如下：

1. 任选根节点，然后进行 dfs，预处理出 `fa[], dep[], dfn[]` 三个数组。

2. 初始化数组 `a[dfn[i]] = fa[i]`。

3. 给数组 `a[]` 建 st 表，其中：

$$
{\rm st}(t+1,i)={\rm mindep}\big({\rm st}(t,i),{\rm st}(t,i+2^t)\big)
$$

其中 $\rm mindep(u,v)$ 返回 $u,v$ 当中 `dep` 较小者。

查询 $(u,v)$ 时，操作如下：

1. 特判 $u=v$ 的情况。

2. 令 `l = dfn[u], r = dfn[v]`，如果 `l > r` 则再将二者对调。

3. 区间 $[l+1,r]$ 上的 $\rm mindep$ 者即为 LCA，使用 st 表即可做到 $O(1)$ 查询。

正确性比较显然，自己手玩一下就好了，懒得证明。

贴一下 st 表的代码：

```c++
int fa[MAXN], dep[MAXN], st[14][MAXN], dfn[MAXN], dis[MAXN], _tk;

inline int mnd(int u, int v) { return dep[u] < dep[v] ? u : v; }
inline int LCA(int u, int v) {
	if (u == v) return u; u = dfn[u], v = dfn[v];
	if (u > v) swap(u, v); int t = __lg(v - u ++);
	return mnd(st[t][u], st[t][v - (1 << t) + 1]);
} void dfs0(int u) {
	dfn[u] = ++ _tk;
	for (auto [v, w] : g[u]) {
		if (v == fa[u]) continue;
		dep[v] = dep[u] + 1;
		dis[v] = dis[u] + w;
		fa[v] = u; dfs0(v);
	}
} inline int DIST(int u, int v) { return dis[u] + dis[v] - 2 * dis[LCA(u, v)]; }

dfs0(1); for (int i = 1; i <= n; i ++) st[0][dfn[i]] = fa[i];
for (int t = 0; t < 13; t ++) for (int i = 1; i + (1 << t) <= n; i ++)
  st[t + 1][i] = mnd(st[t][i], st[t][i + (1 << t)]);
```

使用这个技术你便可以获得优解第二，并且其实优解第一写的也是这个。
