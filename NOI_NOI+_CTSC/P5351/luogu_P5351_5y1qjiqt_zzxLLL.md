
点分治 + 树套树，$n \log^3 n$ 过 $10^5$。

---

树上路径问题，考虑点分治。

假设现在分治中心为 $u$，求经过 $u$ 的所有路径的贡献。

对于在 $u$ 的不同子树的两个点 $x, y$，设其与 $u$ 间的距离为 $dep_x, dep_y$，如果 $L \leq dep_x + dep_y \leq R$ 那么点对 $(x, y)$ 将造成 $\max(mx_x, mx_y)$，其中 $mx_x, mx_y$ 代表 $x, y$ 到 $u$ 的路径上的最大值。

考虑枚举点 $x$，统计所有的 $y$ 的贡献。对于这些 $y$ 又分成两类：$mx_y > mx_x$ 和 $mx_y \leq mx_x$。对于第一类，贡献是 $\sum mx_y$。对于第二类，设这样的 $y$ 共有 $t$ 个，那么答案就是 $t \cdot mx_x$。

于是就变成了一个二维数点问题，即 $L - dep_x \leq dep_y \leq R - dep_x$ 与 $mx_y, mx_x$ 的大小关系。

这个时候当然可以用容斥 + 树状数组，但是也可以无脑树套树。

直接开两颗树状数组套权值线段树，一棵维护权值和，另一颗维护数量（其实可以合并成一棵）。对于所有节点 $x$，先在树套树上查询所有点 $y$ 的贡献，然后将 $(mx_x, dep_x)$ 插入树套树中即可。

时间复杂度 $O(n \log^3 n)$，喜提 $20pts$ 的高分。

考虑怎么优化这个东西。

首先是数组大小，内层线段树的大小只需要开到 $10^6$ 即可，可以 $20pts \to 40pts$。

其次注意到每层分治完都要清空树套树，非常的耗时间。其实只需要将内层线段树的节点个数直接置 $0$，这样清空一次就是一只 $\log$ 的，可以 $40pts \to 85pts$。

再注意到深度 $> R$ 的点不会造成贡献，直接不统计这类点即可。

内层线段树也不必要开太大。对于每层的分治，开到下最深的深度即可。这样就可以得到 $100pts$。

还有一个比较玄学的，就是树状数组的写法。

```cpp
// 1
inline void add(int x, int y, int v) {
    for (; x <= V; x += l(x)) T.add(c[x], 0, n - 1, y, v);
}
inline long long qry(int l1, int r1, int l2, int r2) {
    long long ret = 0;
    for (int i = r1; i; i -= l(i)) ret += T.qry(c[i], 0, n - 1, l2, r2);
    for (int i = l1 - 1; i; i -= l(i)) ret -= T.qry(c[i], 0, n - 1, l2, r2);
    return ret;
}

// 2
inline void add(int x, int y, int v) {
    for (; x; x -= l(x)) T.add(c[x], 0, mxdep, y, v);
}
inline long long qry(int l1, int r1, int l2, int r2) {
    long long ret = 0;
    for (int i = l1; i <= V; i += l(i)) ret += T.qry(c[i], 0, mxdep, l2, r2);
    for (int i = r1 + 1; i <= V; i += l(i)) ret -= T.qry(c[i], 0, mxdep, l2, r2);
    return ret;
}
```

一种是前缀和式的，一种是后缀和式的。前者跑了 $12.48s$，后者跑了 $6.96s$，差距非常大。不知道什么原因。

写丑了的代码：

```cpp
const int M = 1e5 + 10, V = 100000;

int n, L, R;
std::vector<std::pair<int, int> >g[M];

bool vis[M];
int totsiz, minsiz, center, siz[M];
inline void getcenter(int u, int fa) {
	siz[u] = 1;
	int tmp = 0;
	for (auto E : g[u]) {
		int v = E.first;
		if (v == fa || vis[v]) continue;
		getcenter(v, u);
		siz[u] += siz[v];
		tmp = std::max(tmp, siz[v]);
	}
	tmp = std::max(tmp, totsiz - siz[u]);
	if (tmp < minsiz) minsiz = tmp, center = u;
}

int mxdep;
inline void getsize(int u, int fa, int dep) {
	siz[u] = 1, mxdep = std::max(mxdep, dep);
	for (auto E : g[u]) {
		int v = E.first;
		if (v == fa || vis[v]) continue;
		getsize(v, u, dep + 1), siz[u] += siz[v];
	}
}

struct Tree_In_Tree {
    
} t0, t1;

long long ans;
int dep[M], mxw[M];
std::vector<int>pt;
inline void dfs(int u, int mx, int fa) {
	dep[u] = dep[fa] + 1, mxw[u] = mx;
	if (dep[u] > R) return;
	pt.push_back(u);
	for (auto E : g[u]) {
		int v = E.first;
		if (v == fa || vis[v]) continue;
		dfs(v, std::max(mx, E.second), u);
	}
}

std::vector<std::pair<int, int> >rec;
inline void solve(int u) {
	mxdep = 0;
	getsize(u, 0, 0);
	if (siz[u] == 1) return;
	dep[u] = mxw[u] = 0, vis[u] = true;
	std::vector<std::pair<int, int> >().swap(rec);

	long long dlt = 0;
	for (auto E : g[u]) {
		int v = E.first;
		if (vis[v]) continue;
		std::vector<int>().swap(pt);
		dfs(v, E.second, u);

		for (int x : pt) {
			if (dep[x] > R) continue;
			long long con = 0;
			if (dep[x] >= L) con += mxw[x];
			con += t1.qry(1, mxw[x], std::max(L - dep[x], 0), R - dep[x]) * mxw[x];
			con += t0.qry(mxw[x] + 1, V, std::max(L - dep[x], 0), R - dep[x]);
			dlt += con;
		}
		for (int x : pt) {
			if (dep[x] > R) continue;
			t0.add(mxw[x], dep[x], mxw[x]);
			t1.add(mxw[x], dep[x], 1);
			rec.push_back({mxw[x], dep[x]});
		}
	}
	t0.T.tot = t1.T.tot = 0;
	for (auto p : rec)
		for (int i = p.first; i <= V; i += (i & -i)) t0.c[i] = t1.c[i] = 0;
	ans += dlt;

	for (auto E : g[u]) {
		int v = E.first;
		if (vis[v]) continue;
		totsiz = siz[v], minsiz = 233333333;
		getcenter(v, u), solve(center);
	}
}
```
