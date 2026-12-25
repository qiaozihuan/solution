要对每个点 $x$ 求出所有 $\text{lca}(u,v)=x$ 且 $a_u\perp a_v$ 的点对的 $a_ua_v$ 之和，首先把 $\text{lca}$ 的条件转成子树内的条件——最后再减去儿子的答案即可。

然后使用 dsu on tree，维护子树集合 $S$，加入一个数 $x$ 的时候，对答案的贡献是 $x\cdot\sum\limits_{y\in S}[x\perp y]y$。

[套路地](https://www.luogu.com.cn/problem/P12522)，将互素条件使用 Möbius 反演拆开：
$$
\sum_{y\in S}[x\perp y]y=\sum_{y\in S}y\sum_{\substack{d\mid x\\d\mid y}}\mu(d)=\sum_{d\mid x}\mu(d)\sum_{d\mid y}y
$$
记 $\text{sum}_d=\sum\limits_{x\in S}[d\mid x]x$，插入和查询时枚举 $x$ 的所有 Square-free 因子即可，这样的因子不超过 $64$ 个，时间复杂度为 $\mathcal O(n\log n2^{\omega(V)})$，可以通过。

:::success[Code]
```cpp
#include <bits/stdc++.h>
using namespace std;
#define il inline
typedef long long ll;
const int N = 2e5 + 5, M = 5e5 + 5, p = 998244353;
int n, m, a[N], tot, pri[N], mu[M], fa[N], dfn[N], nfd[N], mxd[N], siz[N], son[N], ans[N]; ll tsum, sum[M]; bool vis[M];
basic_string<int> G[N], D[M];
il void sieve(int n) {
	mu[1] = 1;
	for (int i = 2; i <= n; i++) {
		if (!vis[i]) pri[++tot] = i, mu[i] = -1;
		for (int j = 1, k; j <= tot && (k = i * pri[j]) <= n; j++) {
			vis[k] = 1; if (!(i % pri[j])) { mu[k] = 0; break; } mu[k] = -mu[i];
		}
	} tot = 0;
}
il void upd(int x) { tsum += x; for (int d : D[x]) sum[d] += x; }
il ll qry(int x) { ll s = 0; for (int d : D[x]) s += mu[d] * sum[d]; return tsum - s; }
il void clr(int l, int r) { for (int i = l; i <= r; i++) { int x = a[nfd[i]]; tsum -= x; for (int d : D[x]) sum[d] -= x; } }
void dfs(int u) {
	siz[u] = 1, nfd[dfn[u] = ++tot] = u;
	for (int v : G[u]) if (v ^ fa[u]) fa[v] = u, dfs(v), siz[u] += siz[v], son[u] = siz[v] > siz[son[u]] ? v : son[u];
	mxd[u] = tot;
}
void join(int u, int t) {
	ans[t] = (ans[t] + qry(a[u]) % p * a[u]) % p, upd(a[u]);
	for (int v : G[u]) if (v != fa[u]) join(v, t);
}
void dsu(int u) {
	if (u != 1 && G[u].size() == 1) return upd(a[u]);
	for (int v : G[u]) if (v != fa[u] && v != son[u]) dsu(v), clr(dfn[v], mxd[v]);
	dsu(son[u]), ans[u] = ans[son[u]];
	for (int v : G[u]) if (v != fa[u] && v != son[u]) join(v, u);
	ans[u] = (ans[u] + qry(a[u]) % p * a[u]) % p, upd(a[u]);
}
int main() {
	ios::sync_with_stdio(0), cin.tie(0), cout.tie(0);
	cin >> n;
	for (int i = 1; i <= n; i++) cin >> a[i], m = max(m, a[i]); sieve(m);
	for (int i = 1; i <= m; i++) if (mu[i]) for (int j = i; j <= m; j += i) D[j] += i;
	for (int i = 1, u, v; i < n; i++) cin >> u >> v, G[u] += v, G[v] += u;
	dfs(1), dsu(1);
	for (int i = 1; i <= n; i++) {
		ll res = ans[i];
		for (int v : G[i]) if (v ^ fa[i]) res -= ans[v];
		cout << (res % p + p) % p << '\n';
	}
}
```
:::
