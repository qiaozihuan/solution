# Description
给定一棵树 $T$，设 $d(u,v)$ 表示 $u\to v$ 的边数。

$q$ 次查询 $(u,v)$，求对所有 $u\to v$ 路径上的点 $x$，$(a_x+d(u,x))$ 的 XOR 和。

# Limitations
$1\le n,q\le 2\times 10^5$

$1\le u,v\le n$

$0\le a_i\le n$

$5\text{s},512\text{MB}$

# Solution
视 $n,q$ 同阶。套路地考虑拆链，设 $l$ 为 LCA。

考虑 $u\to l$ 的贡献，就是求 $(a_x+\text{dep}_u-\text{dep}_x)$ 的 XOR 和，减去的不是常数，我们让 $a_x\gets a_x+(n-\text{dep}_x)$ 就变成 $a_x$ 减去 $k=(n-\text{dep}_u)$ 后的 XOR 和，对于 $l\to v$ 也类似。

直接拆位，考虑第 $j$ 位，显然对该位有贡献的 $((a_x+k)\bmod 2^j)$ 是 $O(1)$ 个区间，那么相当于在直链上做数点，把链查差分成根链查，然后 DFS 并对每位用 BIT 维护即可。

注意 $l$ 会算重，要抵消掉，时间复杂度 $O(n\log^2 n)$。

::::info[code]
```cpp
#include <bits/stdc++.h>
using namespace std;

using i64 = long long;
using ui64 = unsigned long long;
using i128 = __int128;
using ui128 = unsigned __int128;
using f4 = float;
using f8 = double;
using f16 = long double;

template<class T>
bool chmax(T &a, const T &b){
	if(a < b){ a = b; return true; }
	return false;
}

template<class T>
bool chmin(T &a, const T &b){
	if(a > b){ a = b; return true; }
	return false;
}

constexpr int K = 20;

inline int lowbit(int x) {
	return x & -x;
}

template<class T>
struct fenwick {
	int n;
	vector<T> c;
	
	inline fenwick() {}
	inline fenwick(int _n): n(_n) { c.resize(n + 1); }
	
	inline fenwick(const vector<T> &a): n(a.size()) {
		c.resize(n + 1);
		for (int i = 1; i <= n; i++) {
			c[i] = c[i] + a[i - 1];
			int j = i + lowbit(i);
			if (j <= n) c[j] = c[j] + c[i];
		}
	}
	
	inline void add(int x, const T& v) {
		for (int i = x + 1; i <= n; i += lowbit(i)) c[i] = c[i] + v;
	}
	
	inline T ask(int x) {
		T ans{};
		for (int i = x + 1; i; i -= lowbit(i)) ans = ans + c[i];
		return ans;
	}
	
	inline T ask(int l, int r) { return ask(r) - ask(l - 1); }
};

signed main() {
	ios::sync_with_stdio(0);
	cin.tie(0), cout.tie(0);
	
	int n, q;
	cin >> n >> q;
	
	vector<int> a(n);
	for (int i = 0; i < n; i++) cin >> a[i];
	
	vector<vector<int>> g(n);
	for (int i = 0, u, v; i < n - 1; i++) {
		cin >> u >> v, u--, v--;
		g[u].push_back(v);
		g[v].push_back(u);
	}
	
	int clock = 0;
	vector<int> dep(n), dfn(n), par(n);
	vector st(__lg(n) + 1, vector<int>(n));
	auto argmin = [&](int x, int y) {
		return dep[x] < dep[y] ? x : y;
	};
	
	function<void(int, int)> dfs = [&](int u, int fa) {
		st[0][dfn[u] = clock++] = u, par[u] = fa;
		for (auto v : g[u]) {
			if (v == fa) continue;
			dep[v] = dep[u] + 1;
			dfs(v, u);
		}
	};
	dfs(0, -1);
	
	for (int i = 1; i <= __lg(n); i++)
		for (int j = 0; j + (1 << i) <= n; j++) {
			st[i][j] = argmin(st[i - 1][j], st[i - 1][j + (1 << (i - 1))]);
		}
	
	auto lca = [&](int u, int v) {
		u = dfn[u], v = dfn[v];
		if (u == v) return st[0][u];
		if (u > v) swap(u, v);
		int d = __lg(v - u);
		return par[argmin(st[d][u + 1], st[d][v - (1 << d) + 1])];
	};
	
	vector<vector<pair<int, int>>> add(n), del(n);
	vector<int> ans(q);
	for (int i = 0, u, v; i < q; i++) {
		cin >> u >> v, u--, v--;
		int lc = lca(u, v);
		ans[i] ^= (a[lc] + dep[u] - dep[lc]);
		
		add[u].emplace_back(n - dep[u], i);
		del[v].emplace_back(2 * dep[lc] - dep[u], i);
		if (lc != 0) {
			add[par[lc]].emplace_back(n - dep[u], i);
			del[par[lc]].emplace_back(2 * dep[lc] - dep[u], i);
		}
	}
	
	vector<fenwick<int>> t1(K), t2(K);
	for (int i = 1; i < K; i++) {
		t1[i] = t2[i] = fenwick<int>(1 << i);
	}
	
	function<void(int, int)> solve = [&](int u, int fa) {
		for (int i = 1; i < K; i++)
			t1[i].add((a[u] + n - dep[u]) & ((1 << i) - 1), 1);
		for (int i = 1; i < K; i++)
			t2[i].add((a[u] + dep[u]) & ((1 << i) - 1), 1);
		
		for (auto [x, id] : add[u]) {
			for (int i = 1; i < K; i++) {
				int t = x & ((1 << i) - 1);
				if (t < (1 << (i - 1))) {
					int l = (1 << (i - 1)) + t, r = (1 << i) - 1;
					ans[id] ^= (t1[i].ask(l, r) & 1) << (i - 1);
					if (t) {
						l = 0, r = t - 1;
						ans[id] ^= (t1[i].ask(l, r) & 1) << (i - 1);
					}
				}
				else {
					int l = t - (1 << (i - 1)), r = t - 1;
					ans[id] ^= (t1[i].ask(l, r) & 1) << (i - 1);
				}
			}
		}
		
		for (auto [x, id] : del[u]) {
			for (int i = 1; i < K; i++) {
				int t = (x & ((1 << i) - 1) + (1 << i)) & ((1 << i) - 1);
				if (t < (1 << (i - 1))) {
					int l = (1 << (i - 1)) + t, r = (1 << i) - 1;
					ans[id] ^= (t2[i].ask(l, r) & 1) << (i - 1);
					if (t) {
						l = 0, r = t - 1;
						ans[id] ^= (t2[i].ask(l, r) & 1) << (i - 1);
					}
				}
				else {
					int l = t - (1 << (i - 1)), r = t - 1;
					ans[id] ^= (t2[i].ask(l, r) & 1) << (i - 1);
				}
			}
		}
		
		for (auto v : g[u]) {
			if (v == fa) continue;
			solve(v, u);
		}
		for (int i = 1; i < K; i++)
			t1[i].add((a[u] + n - dep[u]) & ((1 << i) - 1), -1);
		for (int i = 1; i < K; i++)
			t2[i].add((a[u] + dep[u]) & ((1 << i) - 1), -1);
	};
	
	solve(0, -1);
	for (int i = 0; i < q; i++) cout << ans[i] << '\n';

	return 0;
}
```
::::
