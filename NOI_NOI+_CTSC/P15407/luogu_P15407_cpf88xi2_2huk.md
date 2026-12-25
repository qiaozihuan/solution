upd：现在代码能过了，麻烦管理大大重新审一下/kel

---

设 $S$ 为全局和。显然重心最多两个。如果有两个，就代表存在一个子树的和恰好等于 $S/2$。那么这个点和它的父亲就是答案。否则重心只有一个。

把 dfs 序拿出来。找到序列的带权中点（即第一个前缀和 $>S/2$ 的位置）$u$。那么 $u$ 一定在重心的子树内。倍增往上跳，找到最深的满足子树和 $\ge S/2$ 的点。如果恰好 $=S/2$ 答案就是它和它父亲，否则答案就是它。

原因？显然较浅重心的子树和 $> S/2$。而在 dfs 序上，$u$ 前面和 $u$ 后面的部分的和都 $\le S/2$，因此答案的子树对应的区间一定跨过 $u$，即答案一定是 $u$ 的祖先。

:::success[Code]
```cpp
#include <bits/stdc++.h>

using namespace std;

typedef long long ll;

const int N = 3e5 + 10;

int n, a[N], q, st[20][N];
vector<int> g[N];
int sz[N], fa[N], top[N], dep[N], id[N], dfn[N], ts, son[N];

void dfs1(int u, int F) {
	fa[u] = F, dep[u] = dep[F] + 1, sz[u] = 1, son[u] = 0;
	for (int v : g[u])
		if (v != F) {
			st[0][v] = u;
			for (int i = 1; i < 20; ++ i ) st[i][v] = st[i - 1][st[i - 1][v]];
			dfs1(v, u);
			sz[u] += sz[v];
			if (sz[v] > sz[son[u]]) son[u] = v;
		}
}

void dfs2(int u, int t) {
	top[u] = t, id[u] = ++ ts, dfn[ts] = u;
	if (son[u]) {
		dfs2(son[u], t);
		for (int v : g[u])
			if (v != fa[u] && v != son[u]) dfs2(v, v);
	}
}

struct Tree {
	struct Node {
		int l, r;
		ll v, tag;
	}tr[N << 2];
	
	void build(int u, int l, int r) {
		tr[u].l = l, tr[u].r = r, tr[u].tag = 0;
		if (l != r) {
			int mid = l + r >> 1;
			build(u << 1, l, mid), build(u << 1 | 1, mid + 1, r);
			pushup(u);
		} else tr[u].v = a[dfn[l]];
	}
	
	inline void pushup(const int u) { tr[u].v = tr[u << 1].v + tr[u << 1 | 1].v; }
	inline void calc(const int u, const ll d) { tr[u].tag += d, tr[u].v += d * (tr[u].r - tr[u].l + 1); }
	inline void pushdown(const int u) { calc(u << 1, tr[u].tag), calc(u << 1 | 1, tr[u].tag), tr[u].tag = 0; }
	
	void modify(int u, int l, int r, int d) {
		if (tr[u].l >= l && tr[u].r <= r) calc(u, d);
		else {
			int mid = tr[u].l + tr[u].r >> 1; pushdown(u);
			if (l <= mid) modify(u << 1, l, r, d);
			if (r > mid) modify(u << 1 | 1, l, r, d);
			pushup(u);
		}
	}
	
	ll sum(int u, int l, int r) {
		if (tr[u].l >= l && tr[u].r <= r) return tr[u].v;
		int mid = tr[u].l + tr[u].r >> 1; pushdown(u);
		return (l <= mid ? sum(u << 1, l, r) : 0) + (r > mid ? sum(u << 1 | 1, l, r) : 0);
	}
	
	int query(int u, ll S, ll p) {
		if (tr[u].l == tr[u].r) return tr[u].l;
		int mid = tr[u].l + tr[u].r >> 1; pushdown(u);
		if ((p + tr[u << 1].v) * 2 > S) return query(u << 1, S, p);
		return query(u << 1 | 1, S, p + tr[u << 1].v);
	}
}T;

ll sum(int x) {
	return T.sum(1, id[x], id[x] + sz[x] - 1);
}

signed main() {
	ios::sync_with_stdio(0);
	cin.tie(0), cout.tie(0);
	int t;
	cin >> t;
	while (t -- ) {
		for (int i = 1; i <= n; ++ i ) g[i].clear();
		cin >> n >> q;
		for (int i = 1; i <= n; ++ i ) cin >> a[i];
		
		for (int i = 1; i < n; ++ i ) {
			int a, b;
			cin >> a >> b;
			g[a].push_back(b);
			g[b].push_back(a);
		}
		
		ts = 0;
		dfs1(1, 0), dfs2(1, 0);
		T.build(1, 1, n);
		
		while (q -- ) {
			int op, w;
			cin >> op;
			if (op == 2) {
				int x;
				cin >> x >> w;
				T.modify(1, id[x], id[x] + sz[x] - 1, w);
			} else {
				int u, v;
				cin >> u >> v >> w;
				while (top[u] != top[v]) {
					if (dep[top[u]] < dep[top[v]]) swap(u, v);
					T.modify(1, id[top[u]], id[u], w);
					u = fa[top[u]];
				}
				if (dep[u] > dep[v]) swap(u, v);
				T.modify(1, id[u], id[v], w);
			}
			
			ll S = T.tr[1].v;
			int u = T.query(1, S, 0);
			
			auto calc = [&](int u) {
				if (sum(u) * 2 >= S) return u;
				for (int i = 19; ~i; -- i ) {
					int v = st[i][u];
					if (v && sum(v) * 2 < S) u = v;
				}
				return fa[u];
			};
			
			int y = calc(dfn[u]);
			
			if (sum(y) * 2 == S) cout << min(y, fa[y]) << ' ' << max(y, fa[y]) << '\n';
			else cout << y << '\n';
		}
	}
	
	return 0;
}

```
