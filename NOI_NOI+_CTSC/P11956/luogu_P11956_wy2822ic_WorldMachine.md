![](https://cdn.luogu.com.cn/upload/image_hosting/56aego0v.png)

首先考虑 $T$ 的生成图的最大生成树的边权和是啥。对于一个点 $u$，其距离最远的点一定是直径的两个端点之一，那么任选一条直径 $p\rightarrow q$，将除 $p,q$ 外的每个点 $u$ 向 $p,q$ 中距离其较远的点连边，最后连接 $(p,q)$ 即可。设 $D_u$ 表示 $u$ 与其最远点的距离，那么 $f(T)=\sum\limits_{i=1}^nD_i-D_p$。

有性质：如果边权全为正，那么所有直径的中点在同一点（或者同一条边的同一个位置），并且每个点 $u$ 到最远点的路径都经过该中点，容易通过反证法证明。因此设中点为 $v$，有 $f(T)=\sum\limits_{i=1}^n\left(\text{dis}(i,v)+\dfrac{D_p}{2}\right)-D_p$。由于中点可能在边上，我们在每条边中间安一个虚点，输出的时候把答案除以 $2$ 即可。

考虑在加叶子的过程中维护直径及中点的位置。增加一个点 $x$ 后，直径至多增加 $1$，并且如果发生改变的话 $x$ 一定是其中一个端点，另一个端点一定是原直径的端点 $p,q$ 之一，这样当直径发生改变时就能直接检查 $\text{dis}(x,p)$ 和 $\text{dis}(x,q)$ 中较大值来维护。

当直径变化时，显然中点 $v$ 也至多移动一条边，当 $v$ 移向儿子时对应子树内 $u$ 的 $\text{dis}(u,v)$ 减去 $1$，子树外的 $\text{dis}(u,v)$ 加 $1$；移向父亲时相反。拍到 dfs 序上，用树状数组记录子树内有多少个点即可。

```cpp
// 確かな愛が視たいなら、音に成って今逃げ出して！
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N = 1e6 + 5;
int n, Q, m, a[N], fa[N], dep[N], siz[N], son[N], tot, dfn[N], nfd[N], top[N], p, q, len = -1, x, t[N];
basic_string<int> G[N]; ll ans;
void link(int u, int v) { G[++m] += u, G[m] += v, G[u] += m, G[v] += m; }
void dfs(int u) {
	siz[u] = 1, dep[u] = dep[fa[u]] + 1;
	for (int v : G[u]) if (v != fa[u]) fa[v] = u, dfs(v), siz[u] += siz[v], son[u] = siz[v] > siz[son[u]] ? v : son[u];
}
void dfs(int u, int t) {
	nfd[dfn[u] = ++tot] = u, top[u] = t;
	if (son[u]) dfs(son[u], t);
	for (int v : G[u]) if (v != fa[u] && v != son[u]) dfs(v, v);
}
void Dfs(int u, int f, int d) {
	if (u <= n && d > len) q = u, len = d;
	for (int v : G[u]) if (v != f) Dfs(v, u, d + 1);
}
int lca(int u, int v) {
	while (top[u] != top[v]) dep[top[u]] < dep[top[v]] ? (v = fa[top[v]]) : (u = fa[top[u]]);
	return dep[u] < dep[v] ? u : v;
}
int kth(int u, int k) {
	while (k >= dep[u] - dep[top[u]] + 1) k -= dep[u] - dep[top[u]] + 1, u = fa[top[u]];
	return nfd[dfn[u] - k];
}
int dis(int u, int v) { return dep[u] + dep[v] - (dep[lca(u, v)] << 1); }
int mid(int u, int v) { if (dep[u] < dep[v]) swap(u, v); return kth(u, dis(u, v) >> 1); }
void upd(int x) { while (x <= m) t[x]++, x += x & -x; }
int qry(int x) { int y = 0; while (x) y += t[x], x -= x & -x; return y; }
int qry(int l, int r) { return qry(r) - qry(l - 1); }
int main() {
	ios::sync_with_stdio(0), cin.tie(0), cout.tie(0);
	cin >> n >> Q, m = n + Q;
	for (int i = 1, u, v; i < n; i++) cin >> u >> v, link(u, v);
	for (int i = 1; i <= Q; i++) cin >> a[i], link(a[i], n + i);
	dfs(1), dfs(1, 1), Dfs(1, 0, 0), p = q, len = -1, Dfs(p, 0, 0), x = mid(p, q);
	for (int i = 1; i <= n; i++) ans += dis(i, x), upd(dfn[i]);
	cout << (ans + ll(len >> 1) * n - len >> 1) << '\n';
	for (int i = 1; i <= Q; i++) {
		int u = n + i; ans += dis(u, x), upd(dfn[u]);
		int dp = dis(u, p), dq = dis(u, q), y = x;
		if (dp < dq) swap(p, q), swap(dp, dq);
		if (dp > len) len = dp, q = u, y = mid(p, u);
		if (x != y) {
			if (fa[x] == y) ans += (qry(dfn[x], dfn[x] + siz[x] - 1) << 1) - u;
			else ans += u - (qry(dfn[y], dfn[y] + siz[y] - 1) << 1);
			x = y;
		}
		cout << (ans + ll(len >> 1) * u - len >> 1) << '\n';
	}
}
```
