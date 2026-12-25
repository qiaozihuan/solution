[题目传送门](https://www.luogu.com.cn/problem/P12562)
## 思路
首先令 $d = \operatorname{lca}(u, v)$。实际上，对于 $u, v$，我们需要求出离 $u \to v$ 这条链最近的黑点。令 $d_u$ 表示从 $u$ 向下最近的黑点的距离。那么答案就是 $dis(u, v) + 2 \cdot mn$，这里 $mn$ 就是离 $u \to v$ 这条链最近的黑点的距离。我们可以把这个黑点分为两种情况：

- 当这个黑点的祖先 $x$ 在 $d \to u$ 或 $d \to v$ 的链上时，距离就为 $d_x$；
- 否则，可以考虑从根到 $d$ 的这条路径上的一个点 $x$，从 $x$ 到那个黑点需要 $d_x$ 步，而从 $x$ 到 $d$ 需要 $dep_d - dep_x$ 步，一共需要 $(d_x - dep_x) + dep_d$ 步。

这样也就得出 $mn$ 的值：
$$
mn = \min\{\min_{x \in d \to u} d_x, \min_{x \in d \to v} d_x, \min_{x \in 1 \to d}((d_x - dep_x) + dep_d)\}
$$
我们发现，第三项中的 $dep_d$ 为定值。所以只需要维护 $d_x$ 和 $d_x - dep_x$ 即可。由于这是链上查询最小值，考虑使用重链剖分。我们稍微改一下定义，令 $d_u$ 表示从 $u$ 向下进入它的一个轻儿子时，最近黑点的距离。由重链剖分可得，我们可以将这些查询区间分为 $\mathcal{O}(\log n)$ 个 dfs 序连续的段。假设当前的一段中最深的点为 $x$，最浅的点为 $y$，我们发现，$d_x$ 只能覆盖 $y \to x$ 中的点中所有轻子树内的黑点。那如果 $x, y$ 所在重链下还有点，也就是在 $x$ 下方还有点 $p$ 满足 $x, p$ 在同一个重链上，那么 $p$ 能够贡献的答案就无法计算了。

实际上 $p$ 也是一段 dfs 序连续的区间，而 $p$ 对 $x$ 的贡献为 $dis(p, x) + d_p$，其中 $dis(p, x) = dep_p - dep_x$，所以总贡献实际上是 $(dep_p + d_p) - dep_x$。所以还需要额外维护 $dep_u + d_u$ 的最小值。

接着考虑修改操作。对于一个叶子节点 $v$，考虑在重链上跳，一直跳到根。那么对于一条重链的链顶 $u$，以及 $u$ 的父亲 $fa_u$，由重链的定义，$fa_u \to u$ 一定是一条轻边，所以 $d_{fa_u}$ 就会被修改，因为这就是 $d_u$ 的定义。所以实际上，每次修改只会使得 $\mathcal{O}(\log n)$ 个点的 $d$ 值被修改。怎么维护这些 $d$ 呢？使用可删堆维护即可。具体的，对于所有这些会被改变的点 $u$，用 $d_u \leftarrow dep_v - dep_u$。对每一个点维护一个可删堆，如果当前是启用一个点，直接放入第一个 ```priority_queue``` 中，代表当前有这个点能够贡献。而如果是禁用一个点，先不进行删除，而是放到另一个 ```priority_queue``` 中，并采用延迟删除的思想，在访问到这个已经被删除掉的点时，将其弹出。我们发现，由于一共只会修改最多 $q$ 个叶子，所以只会修改 $\mathcal{O}(q \log n)$ 个点。而一个点需要被放入第一个优先队列后，才能被删除，所以一共只会删除 $\mathcal{O}(q \log n)$ 个点，所以加上 ```priority_queue``` 本身的 $\mathcal{O}(\log n)$ 后，修改的时间复杂度就是 $\mathcal{O}(q \log^2 n)$。这样，进行延迟删除后的堆顶就是当前的 $d_u$。如果当前堆中没有元素，则说明 $d_u$ 不能给答案贡献。

这样，重链剖分时，每次修改或查询一条链的复杂度为 $\mathcal{O}(q \log^2 n)$。所以总时间复杂度 $\mathcal{O}(q \log^2 n)$。

同时，这也体现了修改 $d_u$ 定义的好处，因为这样保证了修改节点的数量。
## 代码
```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;

const int N = 2e5 + 5;

int n, q, ti;
int dep[N], fa[N], sz[N], hson[N], top[N], ed[N], dfn[N], st[N], f[N][21], bel[N];
vector<int> tr[N];

struct del_heap
{
	priority_queue<int, vector<int>, greater<int> > q1, q2;
	void add(int x)
	{
		q1.push(x);
	}
	void del(int x)
	{
		q2.push(x);
	}
	int top()
	{
		while (q1.size() && q2.size() && q1.top() == q2.top()) q1.pop(), q2.pop();
		if (q1.size()) return q1.top();
		return 1e18;
	}
} d[N];

struct seg_tree
{
	struct node
	{
		int l, r, minn1, minn2, minn3;
	} tr[4 * N];
	void push_up(int p)
	{
		tr[p].minn1 = min(tr[p * 2].minn1, tr[p * 2 + 1].minn1);
		tr[p].minn2 = min(tr[p * 2].minn2, tr[p * 2 + 1].minn2);
		tr[p].minn3 = min(tr[p * 2].minn3, tr[p * 2 + 1].minn3);
	}
	void build(int p, int l, int r)
	{
		tr[p] = {l, r, (int)1e18, (int)1e18, (int)1e18};
		if (l == r)
		{
			tr[p].minn1 = d[bel[l]].top();
			tr[p].minn2 = d[bel[l]].top() - dep[bel[l]];
			tr[p].minn3 = d[bel[l]].top() + dep[bel[l]];
			return;
		}
		int mid = (l + r) >> 1;
		build(p * 2, l, mid);
		build(p * 2 + 1, mid + 1, r);
		push_up(p);
	}
	void modify(int p, int l, int r, int k)
	{
		if (l == r)
		{
			tr[p].minn1 = d[bel[l]].top();
			tr[p].minn2 = d[bel[l]].top() - dep[bel[l]];
			tr[p].minn3 = d[bel[l]].top() + dep[bel[l]];
			return;
		}
		int mid = (l + r) >> 1;
		if (k <= mid) modify(p * 2, l, mid, k);
		else modify(p * 2 + 1, mid + 1, r, k);
		push_up(p);
	}
	int query(int p, int l, int r, int id)
	{
		if (l <= tr[p].l && tr[p].r <= r)
		{
			if (id == 1) return tr[p].minn1;
			if (id == 2) return tr[p].minn2;
			return tr[p].minn3;
		}
		int mid = (tr[p].l + tr[p].r) >> 1, res = 1e18;
		if (l <= mid) res = min(res, query(p * 2, l, r, id));
		if (r > mid) res = min(res, query(p * 2 + 1, l, r, id));
		return res;
	}
} ST;

void dfs(int u, int fa_)
{
	dep[u] = dep[fa_] + 1, fa[u] = fa_, sz[u] = 1;
	f[u][0] = fa_;
	for (int v : tr[u])
	{
		if (v == fa_) continue;
		dfs(v, u);
		sz[u] += sz[v];
		if (sz[v] > sz[hson[u]]) hson[u] = v;
	}
}

void dfs2(int u, int lson)
{
	dfn[u] = ++ti, top[u] = lson, bel[ti] = u;
	if (hson[u]) dfs2(hson[u], lson);
	else ed[top[u]] = ti;
	for (int v : tr[u])
	{
		if (v == fa[u] || v == hson[u]) continue;
		dfs2(v, v);
	}
}

void modify_rng(int u, int op)
{
	int tmp = 0;
	while (u > 0)
	{
		if (!op) d[u].del(tmp);
		else d[u].add(tmp);
		ST.modify(1, 1, n, dfn[u]);
		tmp += dep[u] - dep[fa[top[u]]];
		u = fa[top[u]];
	}
}

int lca(int u, int v)
{
	if (dep[u] < dep[v]) swap(u, v);
	for (int i = 20; i >= 0; i--)
		if (dep[f[u][i]] >= dep[v])
			u = f[u][i];
	if (u == v) return u;
	for (int i = 20; i >= 0; i--)
		if (f[u][i] != f[v][i])
			u = f[u][i], v = f[v][i];
	u = f[u][0];
	return u;
}

int calc(int u, int v)
{
	int dd = lca(u, v);
	return dep[u] + dep[v] - 2 * dep[dd];
}

int query_rng(int u, int v)
{
	int minn = 1e18;
	while (top[u] != top[v])
	{
		if (dep[top[u]] < dep[top[v]]) swap(u, v);
		minn = min(minn, ST.query(1, dfn[top[u]], dfn[u], 1));
		minn = min(minn, ST.query(1, dfn[u], ed[top[u]], 3) - dep[u]);
		u = fa[top[u]];
	}
	if (dep[u] > dep[v]) swap(u, v);
	minn = min(minn, ST.query(1, dfn[u], dfn[v], 1));
	minn = min(minn, ST.query(1, dfn[v], ed[top[u]], 3) - dep[v]);
	int tmp = 0;
	while (u != 0)
	{
		minn = min(minn, ST.query(1, dfn[top[u]], dfn[u], 2) + dep[u] + tmp);
		minn = min(minn, ST.query(1, dfn[u], ed[top[u]], 3) - dep[u] + tmp);
		tmp += dep[u] - dep[fa[top[u]]];
		u = fa[top[u]];
	}
	return minn * 2;
}

signed main()
{
	scanf("%lld%lld", &n, &q);
	for (int i = 1, u, v; i < n; i++)
	{
		scanf("%lld%lld", &u, &v);
		tr[u].push_back(v);
		tr[v].push_back(u);
	}
	dfs(1, 0);
	dfs2(1, 1);
	for (int j = 1; j <= 20; j++)
		for (int i = 1; i <= n; i++)
			f[i][j] = f[f[i][j - 1]][j - 1];
	ST.build(1, 1, n);
	while (q--)
	{
		int op, u, v;
		scanf("%lld%lld", &op, &u);
		if (op == 1)
		{
			st[u] ^= 1;
			modify_rng(u, st[u]);
		}
		else
		{
			scanf("%lld", &v);
			int ans = query_rng(u, v) + calc(u, v);
			if (ans >= 1e18) printf("-1\n");
			else printf("%lld\n", ans);
		}
	}
	return 0;
}
```
