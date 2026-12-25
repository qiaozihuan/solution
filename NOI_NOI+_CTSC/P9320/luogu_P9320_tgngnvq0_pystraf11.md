# Description
给定一棵 $n$ 个点的树 $T$，和序列 $a=(a_1,a_2,\cdots,a_m)$。

同时有一个长 $m$ 的序列 $w$，初始为全 $0$。

记 $d(u,v)$ 为树上 $u\to v$ 的边数，$q$ 次操作分三种：

- `t l r u`：对每个 $l\le i\le r$，先 $w_i\gets w_i-d(a_i,u)$，再 $a_i\gets u$。
- `e u d`：对每个 $1\le i\le n$ 执行 $w_i\gets w_i+[a_i=u]\times d$。
- `q k`：查询 $w_k$。

# Limitations
$2\le n\le 2\times 10^5$

$1\le m,q\le 2\times 10^5$

$1\le a_i,u\le n$

$1\le l\le r\le m$

$1\le k\le m,1\le d\le 10^9$

$4\text{s},256\text{MB}$

# Solution
怎么全是一些套路。

由于对 $a$ 的操作只有区间推平，单点查询，考虑用 `ODT` 维护，`t` 操作直接做即可。

考虑 `e` 操作，暴力做一遍显然不对，考虑维护一个 $f_u$ 表示每个顶点的标记，每次 $f_u\gets f_u+d$，并用 `BIT` 维护 $w$（不包括当前顶点的贡献）。

每次 `assign` 后，对原先的每个连续段 $[l^\prime,r^\prime,u^\prime]$，给 `BIT` 的 $[l^\prime,r^\prime]$ 区间加上 $f_{u^\prime}-f_u-d(u^\prime,u)$，原因显然。

`q` 操作很简单，直接输出 `BIT` 上 $x$ 位置的值与 $f_{a_x}$ 的和即可。

然后做完了，均摊下来复杂度为 $O(q\log n)$，代码很好写。

::::info[code]{open}
`ODT` 和 `BIT` 板子去了，`tmp` 表示每次收集到的旧连续段。
```cpp
signed main() {
	ios::sync_with_stdio(0);
	cin.tie(0), cout.tie(0);
	
	int n, m, q;
	cin >> n >> m >> q;
	
	vector<int> a(m);
	for (int i = 0; i < m; i++) cin >> a[i], a[i]--;
	
	vector<vector<int>> g(n);
	for (int i = 0, u, v; i < n - 1; i++) {
		cin >> u >> v, u--, v--;
		g[u].push_back(v);
		g[v].push_back(u);
	}
	
	vector<int> dep(n), par(n), siz(n), son(n, -1);
    
	auto dfs = [&](auto&& self, int u, int fa) -> void {
		siz[u] = 1, par[u] = fa;
		for (auto v : g[u]) {
			if (v == fa) continue;
			dep[v] = dep[u] + 1;
			self(self, v, u);
			siz[u] += siz[v];
			if (son[u] == -1 || siz[v] > siz[son[u]]) son[u] = v;
		}
	};
	
	int clock = 0;
	vector<int> dfn(n), top(n);
	
	auto dfs2 = [&](auto&& self, int u, int topf) -> void {
	    dfn[u] = clock++, top[u] = topf;
		if (~son[u]) self(self, son[u], topf);
		for (auto v : g[u]) {
			if (v == par[u] || v == son[u]) continue;
			self(self, v, v);
		}
	};
	
	auto lca = [&](int u, int v) {
		while (top[u] != top[v]) {
			if (dep[top[u]] < dep[top[v]]) swap(u, v);
			u = par[top[u]];
		}
		if (dep[u] > dep[v]) swap(u, v);
		return u;
	};
	
	auto dist = [&](int u, int v) {
		return dep[u] + dep[v] - 2 * dep[lca(u, v)];
	};
	
	dfs(dfs, 0, 0);
	dfs2(dfs2, 0, 0);
	
	ODT odt;
	for (int i = 0; i < m; i++) odt.s.emplace(i, i, a[i]);
	
	fenwick<i64> bit(m);
	vector<i64> tag(n);
	vector<Node> tmp;
	
	auto assign = [&](int l, int r, int v) {
		odt.assign(l, r, v, tmp);
		for (auto [ql, qr, qv] : tmp) {
			i64 d = tag[qv] - tag[v] - dist(qv, v);
			bit.add(ql, d), bit.add(qr + 1, -d);
		}
	};
	
	auto city = [&](int x) {
		return (--odt.s.upper_bound(Node(x)))->v;
	};
	
	for (int i = 0; i < q; i++) {
		char op; cin >> op;
		if (op == 't') {
			int l, r, v;
			cin >> l >> r >> v;
			l--, r--, v--;
			assign(l, r, v);
		}
		
		if (op == 'e') {
			int u, d;
			cin >> u >> d, u--;
			tag[u] += d;
		}
		
		if (op == 'q') {
			int u; cin >> u, u--;
			cout << bit.ask(u) + tag[city(u)] << '\n';
		}
	}
	
	return 0;
}
```
::::
