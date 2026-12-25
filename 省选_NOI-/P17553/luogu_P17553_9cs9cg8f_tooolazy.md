毛毛虫火箭来袭！！

A、B 两树独立分析。

对于 A，加 $(x_j,y_j)$ 可以确定删边必须为树链上的 $i$；反过来做一下树上差分和线段树合并，dfs 扫描 $i$ 就可以维护出对应可行的 $j$。

对于 B，加 $(u_i,v_i)$ 之后同样可以确定可删的 $j$ 必须为一条树链上的边，这一部分直接换重剖维护。

开桶维护集合交：第一部分的 $j$ 单点 $\pm 1$，第二部分的 $j$ 区间 $\pm 1$，计数 $=2$ 的地方就是交集，维护 `maxpos` 即可。

但是这样的话时空复杂度都是 $O(n\lg^2n)$ 的，而且常数还很巨大。经高人指点，第二部分实际上可以换成查询区间是否存在 $=1$ 的地方，这样就不需要区间修改了。

于是线段树合并得以保持 $O(n\lg n)$ 的时空复杂度，完全不再是问题；瓶颈实为重剖线段树，所以时间复杂度还是 $O(n\lg^2n)$。

写了 3.6k，犯了一堆糖，调了一整天。这是蓝啊？

```c++
#include <iostream>
#include <vector>
using namespace std;

const int MAXN = 2e5 + 5;
int n, ans[MAXN];

namespace {

int mx[MAXN << 8], mxp[MAXN << 8];
int ls[MAXN << 8], rs[MAXN << 8], _cnt;
#define ave(l, r) (((l) + (r)) >> 1)
void pu(int x) {
	mx[x] = max(mx[ls[x]], mx[rs[x]]);
	if (!ls[x]) mxp[x] = mxp[rs[x]];
	else if (!rs[x]) mxp[x] = mxp[ls[x]];
	else if (mx[x] == mx[ls[x]]) mxp[x] = mxp[ls[x]];
	else mxp[x] = mxp[rs[x]];
} int add(int p, int v, int nl, int nr, int x) {
	if (nr < p || p < nl) return x;
	if (x == 0) x = ++ _cnt, mxp[x] = nl;
	if (nl == nr) return mx[x] += v, x;
	int mid = ave(nl, nr);
	ls[x] = add(p, v, nl, mid, ls[x]);
	rs[x] = add(p, v, mid + 1, nr, rs[x]);
	return pu(x), x;
} int merge(int A, int B, int nl = 2, int nr = n) {
	if (!A || !B) return A + B;
	if (nl == nr) return mx[A] += mx[B], A;
	int mid = ave(nl, nr);
	ls[A] = merge(ls[A], ls[B], nl, mid);
	rs[A] = merge(rs[A], rs[B], mid + 1, nr);
	return pu(A), A;
} int query(int l, int r, int nl, int nr, int x) {
	if (r < nl || nr < l) return 0;
	if (l <= nl && nr <= r) return mx[x] * mxp[x];
	int mid = ave(nl, nr);
	if (int la = query(l, r, nl, mid, ls[x])) return la;
	if (int ra = query(l, r, mid + 1, nr, rs[x])) return ra;
	return 0;
}

}

namespace {

vector<pair<int, int> > A[MAXN];
int afa[20][MAXN], dap[MAXN], sgt[MAXN];
vector<int> ins[MAXN], rmv[MAXN];

void dfsA(int u) {
	for (auto [v, i] : A[u]) {
		if (v == afa[0][u]) continue;
		dap[v] = dap[u] + 1;
		afa[0][v] = u; dfsA(v);
	}
} void prep() {
	for (int t = 0; t < 19; t ++)
	for (int i = 1; i <= n; i ++)
		afa[t + 1][i] = afa[t][afa[t][i]];
} int LCA(int u, int v) {
	if (dap[v] > dap[u]) swap(u, v);
	for (int h = dap[u] - dap[v], t = 0; h; h >>= 1, t ++)
		if (h & 1) u = afa[t][u];
	if (u == v) return u;
	for (int h = 19; ~h; h --)
		if (int uu = afa[h][u], vv = afa[h][v]; uu != vv)
			u = uu, v = vv;
	return afa[0][u];
}

void addA(int x, int y, int j) {
	int z = LCA(x, y);
	if (x != z) ins[x].push_back(j), rmv[z].push_back(j);
	if (y != z) ins[y].push_back(j), rmv[z].push_back(j);
}

}

namespace {

vector<pair<int, int> > B[MAXN];
int dfn[MAXN], Efd[MAXN], tk;
int fa[MAXN], sz[MAXN], tp[MAXN];
int dep[MAXN], sn[MAXN];

void dfsB(int x) {
	for (auto [y, j] : B[x]) {
		if (y == fa[x]) continue;
		dep[y] = dep[x] + 1;
		fa[y] = x; dfsB(y);
		sz[x] += sz[y];
		if (sz[y] > sz[sn[x]]) sn[x] = y;
	} sz[x] ++;
} void dfsB2(int x) {
	tp[x] = x == sn[fa[x]] ? tp[fa[x]] : x;
	dfn[x] = ++ tk;
	for (auto [y, j] : B[x]) {
		if (y != sn[x]) continue;
		dfsB2(y); Efd[dfn[y]] = j;
		addA(x, y, dfn[y]);
	} for (auto [y, j] : B[x]) {
		if (y == fa[x]) continue;
		if (y == sn[x]) continue;
		dfsB2(y); Efd[dfn[y]] = j;
		addA(x, y, dfn[y]);
	}
}

int check(int u, int v, int x) {
	while (tp[u] != tp[v]) {
		if (dep[tp[u]] < dep[tp[v]]) swap(u, v);
		int res = query(dfn[tp[u]], dfn[u], 2, n, x);
		if (res) return res; u = fa[tp[u]];
	} if (dep[u] > dep[v]) swap(u, v);
	return query(dfn[u] + 1, dfn[v], 2, n, x);
}

}

void solve(int u) {
	for (auto [v, i] : A[u]) if (v != afa[0][u]) {
		solve(v); ans[i] = check(u, v, sgt[v]);
		sgt[u] = merge(sgt[u], sgt[v]);
	} for (int is : ins[u]) sgt[u] = add(is, +1, 2, n, sgt[u]);
	for (int rm : rmv[u]) sgt[u] = add(rm, -1, 2, n, sgt[u]);
}

int main() {
	ios :: sync_with_stdio(0);
	cin.tie(0); cout.tie(0);
	cin >> n;
	for (int i = 1; i < n; i ++) {
		int u, v; cin >> u >> v;
		A[u].push_back({v, i});
		A[v].push_back({u, i});
	} dfsA(1), prep();
	for (int j = 1; j < n; j ++) {
		int x, y; cin >> x >> y;
		B[x].push_back({y, j});
		B[y].push_back({x, j});
	} dfsB(1), dfsB2(1);
	solve(1);
	for (int i = 1; i < n; i ++) cout << Efd[ans[i]] << '\n';
	return 0;
}
```
