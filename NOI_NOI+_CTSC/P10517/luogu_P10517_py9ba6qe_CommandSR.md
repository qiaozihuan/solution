## Solution

无向图求必经点，考虑建圆方树。

考虑所有 $1$ 点构成的极大连通子树，其内部的所有 $0$ 点都是不合法的（即删掉它们会让若干 $1$ 点对互相无法到达），剩下的都是合法的。

考虑计不合法的，这里的不合法的包括所有 $a_u=1$ 点和部分 $a_u=0$ 点。设方点点权为 $0$，圆点为 $1$，相当于求 $a_u=1$ 点构成的虚树的点权和。

有一个经典 trick：

- 树的 dfs 序求出后，假设按 dfn 排序后关键点序列为 $\{a_1,a_2,\dots,a_k\}$。所有关键点形成的极小连通子树边权和的两倍为 $\operatorname{dist}(a_1,a_2)+\operatorname{dist}(a_2,a_3)+\dots+\operatorname{dist}(a_{k-1},a_k)+\operatorname{dist}(a_k,a_1)$。

一个经典的应用是 P3320，画图即可理解。

点权转边权，将边权视为儿子点权，所以少了一个总的 lca 的点权，需要特判。

那么我们类似 P3320 那样处理，用按照 $dfn_i$ 排序的 `set` 动态维护 $a_u=1$ 的点，每次更新时找 $u$ 的前驱 $pre$ 和后继 $nxt$，减去旧贡献，加上新贡献，总贡献为 $op\times(\operatorname{dis}(u,pre)+\operatorname{dis}(u,nxt)-\operatorname{dis}(pre,nxt))$。$op\in\{-1,1\}$ 取决于当前 $a_u$ 是 $0\rightarrow 1$ 还是 $1\rightarrow 0$。

$\operatorname{dis}(u,v)$ 表示 $u$ 到 $v$ 路径上的点权和，借助圆方树上 lca 即可求出。

## Code

```cpp
// Code By CommandSR (uid 844860)
const int N = 2e5 + 5;
int n, m, q, low[N], dfn[N], stk[N], tp, dfc, nn, a[N], d[N];
vector<int> g[N], h[N];
void tj(int u) {
	low[u] = dfn[u] = ++dfc;
	stk[++tp] = u;
	for (int v : g[u]) {
		if (!dfn[v]) {
			tj(v);
			low[u] = min(low[u], low[v]);
			if (low[v] == dfn[u]) {
				int tmp; ++nn;
				do {
					tmp = stk[tp--];
					h[nn].pb(tmp), h[tmp].pb(nn);
				} while (tmp != v);
				h[nn].pb(u), h[u].pb(nn);
			}
		} else low[u] = min(low[u], dfn[v]);
	}
}
int dep[N], fa[N], siz[N], top[N], wc[N], ans;
void dfs1(int u, int p) {
	dep[u] = dep[p] + 1, fa[u] = p, siz[u] = 1;
	dfn[u] = ++dfc, d[u] = d[p] + (u <= n);
	for (int v : h[u]) {
		if (v == p) continue;
		dfs1(v, u);
		siz[u] += siz[v];
		if (siz[v] > siz[wc[u]]) wc[u] = v;
	}
}
void dfs2(int u, int o) {
	top[u] = o;
	if (!wc[u]) return;
	dfs2(wc[u], o);
	for (int v : h[u]) if (v != fa[u] && v != wc[u]) dfs2(v, v);
}
int lca(int u, int v) {
	while (top[u] != top[v]) (dep[top[u]] >= dep[top[v]] ? u = fa[top[u]] : v = fa[top[v]]);
	return (dep[u] < dep[v] ? u : v);
}
int dis(int u, int v) {
	return (d[u] + d[v] - 2 * d[lca(u, v)]);
}
struct V {
	int x;
	bool operator < (const V &u) const {
		return dfn[x] > dfn[u.x];
	}
};
set<V> st;
#define IT set<V>::iterator
int calc(int x, int op) { // 边权 -> 点权，特判 lca
	if (op == 1) st.insert({x});
	IT it = st.lower_bound({x});
	IT pre = it, nxt = it;
	if (pre == st.begin()) pre = (--st.end());
	else --pre;
	if (nxt == (--st.end())) nxt = st.begin();
	else ++nxt;
	ans += op * (dis(pre->x,it->x)+dis(it->x,nxt->x)-dis(pre->x,nxt->x));
	if (op == -1) st.erase({x});
	if (!sz(st)) return 0;
	return ans / 2 + (lca(st.begin()->x,st.rbegin()->x) <= n);
}
void sol() {
	cin >> n >> m >> q;
	nn = n;
	F(i, 1, m) {
		int u, v; cin >> u >> v;
		g[u].pb(v), g[v].pb(u);
	}
	tj(1), dfc = 0;
	dfs1(1, 0);
	dfs2(1, 1);
	F(_, 1, q) {
		int x; cin >> x;
		a[x] ^= 1;
		cout << n - calc(x, a[x] ? 1 : -1) << '\n';
	}
}
```
