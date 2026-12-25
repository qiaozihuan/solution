注意到同种颜色钥匙数 $\le 5$ 是一个非常强的性质。

对每个钥匙，求出其配对到的所有宝箱，这显然可以直接建虚树然后维护一个括号序列求。

那么，只要 $(s_i,\,t_i)$ 覆盖了一对配对的钥匙和箱子，就会产生 $1$ 的贡献。

分类讨论，设 $(u,\,v)$ 是一对配对的钥匙和箱子，考虑在满足什么条件时会被 $(s,\,t)$ 覆盖。设 $d_u$ 为 $u$ 在 dfs 序上排的编号，$r$ 为 $u$ 在 $v$ 方向子树上的儿子。

$\text{lca}(u,\,v) = u$，显然 $s$ 不能在 $r$ 子树内，且 $t$ 必须在 $v$ 的子树内。于是当且仅当 $1\le d_s < d_r \wedge d_v \le d_t < d_v + \text{siz}(v)$ 或者 $d_r + \text{siz}(r) \le d_s \le n \wedge d_v \le d_t < d_v + \text{siz}(v)$。（$s$ 可以为 $u$）

$\text{lca}(u,\,v) = v$，显然 $s$ 必须在 $u$ 的子树内，且 $t$ 不能在 $v$ 的 $u$ 子树内。与上一个讨论同理。

$\text{lca}(u,\,v) \ne u,\,\text{lca}(u,\,v) \ne v$，显然 $s$ 必须在 $u$ 子树内，$v$ 必须在 $t$ 子树内，同理。

经过上述转化后就变成了经典矩阵加，单点查的二维数点问题，离线下来树状数组即可。

时间复杂度 $\Theta(k n \log n + m \log n)$，其中 $k = 5$。

```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long int ll;
const int maxn = 1e6 + 10;
const ll mod = 1000000007LL;
const ll inf = 1145141919810LL;
struct edge {
	int to, nxt;
}node[maxn << 1], vn[maxn << 1]; int head[maxn], vh[maxn], ty[maxn], vc = 0, cnt = 0, n;
inline void addE(int u, int v) {
	node[cnt].nxt = head[u];
	node[cnt].to = v;
	head[u] = cnt++;
}
inline void con(int u, int v) {
	vn[vc].nxt = vh[u];
	vn[vc].to = v;
	vh[u] = vc++;
}
int fa[maxn][21], dfn[maxn], siz[maxn], dep[maxn], dct = 0;
namespace LCA {
	void dfs(int u, int f) {
		fa[u][0] = f; dfn[u] = ++dct; siz[u] = 1; dep[u] = dep[f] + 1;
		for (int i = 1; i <= 20; i++) fa[u][i] = fa[fa[u][i - 1]][i - 1];
		for (int i = head[u]; ~i; i = node[i].nxt) {
			int v = node[i].to;
			if (v != f) dfs(v, u), siz[u] += siz[v];
		}
	}
	inline int lca(int u, int v) {
		if (dep[u] < dep[v]) swap(u, v);
		int d = dep[u] - dep[v];
		for (int i = 0; i <= 20; i++) if ((1 << i) & d) u = fa[u][i];
		if (u == v) return u;
		for (int i = 20; i >= 0; i--) {
			if (fa[u][i] != fa[v][i]) u = fa[u][i], v = fa[v][i];
		}
		return fa[u][0];
	}
}
using LCA::lca;
vector<int>vec[maxn]; int col[maxn];
vector<int>cv[maxn], ck[maxn];
//颜色为 i 的所有点集合
//颜色为 i 的钥匙点集合
namespace vtree {
	int key[maxn], num[7]; int S = 0, nc = 0, p = 0;
	void build() {
		vc = 0;
		auto cmp = [=](int x, int y) { return dfn[x] < dfn[y]; };
		sort(key + 1, key + p + 1, cmp); int now = p;
		for (int i = 1; i < now; i++) key[++p] = lca(key[i], key[i + 1]);
		sort(key + 1, key + p + 1);
		int len = unique(key + 1, key + p + 1) - key - 1;
		sort(key + 1, key + len + 1, cmp);
		for (int i = 1; i <= len; i++) vh[key[i]] = -1;
		for (int i = 1, lc; i < len; i++) {
			lc = lca(key[i], key[i + 1]); 
			con(lc, key[i + 1]); con(key[i + 1], lc);
		}
	}
	void getp(int u, int f, int now) {
		if (now < 0) return;
		for (int i = vh[u]; ~i; i = vn[i].nxt) {
			int v = vn[i].to;
			if (v == f) continue;
			if (!now && col[v] == nc && ty[v] == 2) { vec[S].push_back(v); continue; }
			int ct = 0;
			if (col[v] == nc) {
				if (ty[v] == 2) --ct;
				else ++ct;
			}
			getp(v, u, now + ct);
		}
	}
}
using vtree::key;
using vtree::p;
ll c[maxn];
inline int found(int x, int y) {
	if (dep[x] > dep[y]) swap(x, y);
	for (int i = 20; i >= 0; i--) {
		if (dep[fa[y][i]] > dep[x]) y = fa[y][i];
	}
	return y;
}
inline void add(int x, ll d) {
	while (x <= n) c[x] += d, x += x & (-x);
}
inline ll query(int x) {
	ll sum = 0;
	while (x) sum += c[x], x -= x & (-x);
	return sum;
}
vector<pair<int, int>> cz[maxn], a[maxn];
inline void ins(int x1, int x2, int y1, int y2) {
	if (x1 > x2 || y1 > y2) return;
	cz[x1].push_back({ y1, 1 });
	cz[x1].push_back({ y2 + 1, -1 });
	cz[x2 + 1].push_back({ y1, -1 });
	cz[x2 + 1].push_back({ y2 + 1, 1 });
}
inline void road(int u, int v) {
	if (lca(u, v) == u) {
		int w = found(u, v);
		ins(1, dfn[w] - 1, dfn[v], dfn[v] + siz[v] - 1);
		ins(dfn[w] + siz[w], n, dfn[v], dfn[v] + siz[v] - 1);
	}
	else if (lca(u, v) == v) {
		int w = found(u, v);
		ins(dfn[u], dfn[u] + siz[u] - 1, 1, dfn[w] - 1);
		ins(dfn[u], dfn[u] + siz[u] - 1, dfn[w] + siz[w], n);
	}
	else {
		ins(dfn[u], dfn[u] + siz[u] - 1, dfn[v], dfn[v] + siz[v] - 1);
	}
}
ll ans[maxn]; int m;
int main() {
	//freopen("keys4.in", "r", stdin);
	//freopen("keys4.out", "w", stdout);
	memset(head, -1, sizeof(head));
	scanf("%d%d", &n, &m);
	for (int i = 1; i <= n; i++) {
		scanf("%d%d", &ty[i], &col[i]), cv[col[i]].push_back(i);
		if (ty[i] == 1) ck[col[i]].push_back(i);
	}
	for (int i = 1; i < n; i++) {
		int x, y;
		scanf("%d%d", &x, &y);
		addE(x, y); addE(y, x);
	}
	LCA::dfs(1, 0);
	for (int i = 1; i <= m; i++) {
		int x, y;
		scanf("%d%d", &x, &y);
		a[dfn[x]].push_back({ dfn[y], i });
	}
	for (int i = 1; i <= n; i++) {
		key[++p] = 1;
		for (int j = 0; j < cv[i].size(); j++) key[++p] = cv[i][j];
		sort(key + 1, key + p + 1);
		p = unique(key + 1, key + p + 1) - key - 1;
		vtree::build(); vtree::nc = i;
		for (int j = 0; j < ck[i].size(); j++)
			vtree::S = ck[i][j], vtree::getp(ck[i][j], 0, 0);
		p = 0;
	}
	for (int i = 1; i <= n; i++) {
		for (int j = 0; j < vec[i].size(); j++) road(i, vec[i][j]);//, cout << "(" << i << ", " << vec[i][j] << ")\n";
	}
	for (int i = 1; i <= n; i++) {
		for (pair<int, int>o : cz[i]) add(o.first, o.second);
		for (pair<int, int>o : a[i]) ans[o.second] = query(o.first);
	}
	for (int i = 1; i <= m; i++) printf("%lld\n", ans[i]);
	return 0;
}
```
