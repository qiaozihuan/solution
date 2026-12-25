首先被 $u,\,v$ 捆绑在一起形成联通块的，一定只能选一个数做为答案，自然要选择众数。

问题就转化为删掉第 $i$ 条边之后，各自联通块的众数出现次数之和。

先考虑如何加边维护联通块的众数出现次数和。

好做，每个联通块维护一个 Hash 表，合并就是启发式合并，时间复杂度 $\Theta(n \log n)$。

删掉第 $i$ 个位置的贡献，这种问题是经典分治，先将右半部分纳入修改并递归左半部分。回溯到当前，再撤销右半部分的修改，进行左半部分的修改，递归右半部分。撤销直接用个操作栈维护即可。

好了你得到一个 $\Theta(Tn \log^2 n)$ 的垃圾做法，它的两只 log 甚至还要再乘一个 Hash 表，常数炸完了。

```cpp
#include <bits/stdc++.h>
#include <ext/pb_ds/hash_policy.hpp>
#include <ext/pb_ds/assoc_container.hpp>
#define X first
#define Y second
#define rep(i, a, b) for (int i = a; i <= b; i++)
#define per(i, a, b) for (int i = a; i >= b; i--)
#define pb push_back
#define mp make_pair
#define mid (l + r >> 1)
using namespace std;
typedef long long int ll;
using ull = unsigned long long int;
using pii = pair<int, int>;
using pli = pair<ll, int>;
#define tb __gnu_pbds::gp_hash_table<int, int>
constexpr int maxn = 2e5 + 10, mod = 1e9 + 7;
int T, n, m, fa[maxn], sz[maxn], top, a[maxn], ans = 0, mx[maxn]; tb t[maxn]; vector<pii> st[maxn];
int fd(int x) { return fa[x] == x ? x : fd(fa[fa[x]]); }
inline void mg(int x, int y) {
	x = fd(x), y = fd(y);
	if (x == y) return;
	if (sz[y] < sz[x]) swap(x, y);
	fa[x] = y; sz[y] += sz[x];
	vector<pii> o(t[x].size() + 2); o[0] = { x, -1 }; int p = 1, W = mx[y];
	for (pii u : t[x]) {
		t[y][u.X] += u.Y, o[p] = u, ++p;
		if (t[y][u.X] > W) W = t[y][u.X];
	}
	o[p] = { mx[y], -2 }; ans += W - mx[x] - mx[y]; mx[y] = W; 
	st[++top] = o;
}
inline void rvk() {
	int x = st[top].front().X, W = st[top].back().X;
	sz[fa[x]] -= sz[x]; ans += W + mx[x] - mx[fa[x]]; mx[fa[x]] = W;
	for (pii u : st[top]) {
		if (u.Y != -1 && u.Y != -2) {
			t[fa[x]][u.X] -= u.Y;
			if (!t[fa[x]][u.X]) t[fa[x]].erase(u.X);
		}
	}
	fa[x] = x; st[top].clear(); --top;
}
int U[maxn], V[maxn];
void solve(int l, int r) {
	if (l == r) return void(printf("%d ", ans)); int pre = top;
	rep(i, mid + 1, r) mg(U[i], V[i]); solve(l, mid);
	while (top > pre) rvk();
	rep(i, l, mid) mg(U[i], V[i]); solve(mid + 1, r);
}
int main() {
	scanf("%d", &T);
	while (T--) {
		scanf("%d%d", &n, &m);
		rep(i, 1, n) scanf("%d", &a[i]), t[i][a[i]] = 1, fa[i] = i, sz[i] = mx[i] = 1; ans = n;
		rep(i, 1, m) scanf("%d%d", &U[i], &V[i]);
		solve(1, m); ans = top = 0; puts("");
		rep(i, 1, n) t[i].clear(), mx[i] = fa[i] = sz[i] = 0;
	}
	return 0;
}
```

因为两只 log 甚至要乘一个哈希表，目前应该很难有希望卡过去。

所以考虑 $\Theta(n \log n)$ 的做法。

首先图是不好做的，但是我们显然可以先缩边双，它变成了一棵树，然后我们一定是删树边才会对答案有影响。

注意众数出现次数是**可以支持减**的，维护桶的权值桶即可。

先把不删树边的答案求出来塞到非树边上。

然后考虑删树边，相当于求子树内和子树外的众数。

前者简单，DSU on tree 板子。

后者也是 DSU on tree 板子，你考虑先让桶为整棵树，然后将子树时候的 `ins` 改为 `del`，`del` 改为 `ins`。

时间复杂度 $\Theta(Tn \log n)$，可以通过。

```cpp
#include <bits/stdc++.h>
#define X first
#define Y second
#define rep(i, a, b) for (int i = a; i <= b; i++)
#define per(i, a, b) for (int i = a; i >= b; i--)
#define pb push_back
#define mp make_pair
#define mid (l + r >> 1)
using namespace std;
typedef long long int ll;
using ull = unsigned long long int;
using pii = pair<int, int>;
using pli = pair<ll, int>;
#define tb unordered_map<int, int>
constexpr int maxn = 2e5 + 10, mod = 1e9 + 7;
struct edge { int to, nxt; } nd[maxn << 1]; int h[maxn], cnt, n, m, a[maxn], T, id[maxn];
inline void add(int u, int v, int p) { id[cnt] = p, nd[cnt].nxt = h[u], nd[cnt].to = v, h[u] = cnt++; }
int dfn[maxn], low[maxn], ecc[maxn], tot, dct, vis[maxn], st[maxn], top = 0, dw[maxn]; vector<int> g[maxn];
void tj(int u, int f) {
	dfn[u] = low[u] = ++dct; st[++top] = u; 
	for (int i = h[u]; ~i; i = nd[i].nxt) {
		int v = nd[i].to;
		if (!dfn[v]) tj(v, i), low[u] = min(low[u], low[v]);
		else if ((i ^ 1) != f) low[u] = min(low[u], dfn[v]);
	}
	if (dfn[u] == low[u]) {
		++tot; ecc[u] = tot; 
		while (st[top] != u) ecc[st[top]] = tot, --top; --top;
	}
}
int s[maxn], c[maxn], sz[maxn], son[maxn], fa[maxn], ans, U[maxn], V[maxn], S[maxn], mx[maxn], rmx[maxn], ALL, ANS[maxn];
inline void ins(int x) { for (int u : g[x]) { --s[c[a[u]]], ++c[a[u]], ++s[c[a[u]]]; if (c[a[u]] > ans) ans = c[a[u]]; } }
inline void del(int x) { for (int u : g[x]) { --s[c[a[u]]]; if (!s[ans]) --ans; --c[a[u]]; ++s[c[a[u]]]; } }
void all(int u, int f, int o) { o == 1 ? (ins(u), dw[u] = 1) : (del(u), 1); for (int i = h[u]; ~i; i = nd[i].nxt) { int v = nd[i].to; if (v != f) all(v, u, o); } }
void pre(int u, int f) {
	sz[u] = g[u].size();
	for (int i = h[u]; ~i; i = nd[i].nxt) {
		int v = nd[i].to;
		if (v != f) pre(v, u), sz[u] += sz[v], sz[son[u]] < sz[v] && (son[u] = v);
	}
}
void dfs(int u, int f, int o, int t) {
	for (int i = h[u]; ~i; i = nd[i].nxt) { int v = nd[i].to; if (v != f && v != son[u]) dfs(v, u, 0, t); }
	if (son[u]) dfs(son[u], u, 1, t);
	for (int i = h[u]; ~i; i = nd[i].nxt) { int v = nd[i].to; if (v != f && v != son[u]) all(v, u, t); }
	t ? ins(u) : del(u); (t == 1 ? mx[u] : rmx[u]) = ans; if (o == 0) all(u, f, t ^ 1);
}
void dfs2(int u, int f) {
	for (int i = h[u]; ~i; i = nd[i].nxt) {
		int v = nd[i].to; 
		if (v != f) ANS[id[i]] = ALL + rmx[v] + mx[v], dfs2(v, u);
	}
}
int rt[maxn], p = 0;
int main() {
	scanf("%d", &T);
	while (T--) {
		memset(h, -1, sizeof(h)); cnt = tot = 0; 
		scanf("%d%d", &n, &m);
		rep(i, 1, n) scanf("%d", &a[i]);
		for (int i = 1, u, v; i <= m; i++) scanf("%d%d", &u, &v), add(u, v, i), add(v, u, i), U[i] = u, V[i] = v;
		rep(i, 1, n) if (!dfn[i]) tj(i, 0);
		rep(i, 1, n) g[ecc[i]].pb(i);
		memset(h, -1, sizeof(h)); cnt = 0;
		rep(i, 1, m) {
			int u = ecc[U[i]], v = ecc[V[i]];
			if (u != v) add(u, v, i), add(v, u, i);
		}
		int SUM = 0;
		rep(i, 1, tot) if (!dw[i]) all(i, 0, 1), rt[++p] = i, S[p] = ans, SUM += S[p], all(i, 0, 0);
		rep(i, 1, m) ANS[i] = SUM;
		rep(i, 1, p) {
			int u = rt[i]; ALL = SUM - S[i];
			pre(u, 0); dfs(u, 0, 0, 1); all(u, 0, 1); 
			dfs(u, 0, 0, 0); dfs2(u, 0); all(u, 0, 0);
		}
		rep(i, 1, m) printf("%d ", ANS[i]); puts("");
		ALL = p = 0; 
		rep(i, 1, n) g[i].clear(), s[i] = c[i] = sz[i] = son[i] = fa[i] = S[i] = mx[i] = rmx[i] = ANS[i] = dw[i] = ecc[i] = dfn[i] = low[i] = vis[i] = dw[i] = 0; top = dct = ans = 0;
		rep(i, 1, m) id[i] = 0;
	}
	return 0;
}
```
