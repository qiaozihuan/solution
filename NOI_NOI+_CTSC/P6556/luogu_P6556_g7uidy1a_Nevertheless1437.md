## Out of problem

写这个题一半是为了表达敬仰吧。

再高没有______

怎么没有人写 $O(\log^2 n)$，明显好写很多好不好/kk

## Solution

考虑 dsu on tree。

我们利用 $V -E = 1$ 来数连通块吗，并联想到线段树维护最小值来维护之。

我们称 $B$ 树为主树，$A$ 树为副树。

考虑每条副树的边都挂在主树上，然后 dsu on tree 的时候不清空所有的「祖先-后代链」边。

然后不是这样的边我们在 dfs 序大的那一端统计就好了。

换根做法确实强。

```cpp
#include <bits/stdc++.h>
#define rep(i, l, r) for (int i = l; i <= r; i ++)
#define per(i, r, l) for (int i = r; i >= l; i --)
#define lc x << 1
#define rc x << 1 | 1

using namespace std;

const int _ = 1e5 + 5, mod = 1e9 + 7;

int read () {
    int ans = 0; char c = getchar(), last = ' ';
    while(c < '0' || c > '9') last = c,c = getchar();
    while(c >= '0' && c <= '9') ans = (ans << 1) + (ans << 3) + c - '0',c = getchar();
    return last == '-' ? - ans : ans;
}
int power (int x, int y) {
	int ret = 1;
	for ( ; y; y >>= 1, x = 1ll * x * x % mod)
		if (y & 1) ret = 1ll * ret * x % mod;
	return ret;
}

int T;
int n, m;

int tr[_ << 2], tag[_ << 2], cnt[_ << 2];
void apply (int x, int k) { tr[x] += k, tag[x] += k; }
void pushdown (int x) {
	if (tag[x]) 
		apply(lc, tag[x]), apply(rc, tag[x]), tag[x] = 0;
}
void pushup (int x) {
	tr[x] = min(tr[lc], tr[rc]);
	cnt[x] = (tr[x] == tr[lc]) * cnt[lc] + (tr[x] == tr[rc]) * cnt[rc];
}
void modify (int x, int l, int r, int ql, int qr, int k) {
	if (ql <= l && r <= qr) return apply(x, k);
	int mid = (l + r) >> 1; pushdown(x);
	if (ql <= mid) modify(lc, l, mid, ql, qr, k);
	if (qr > mid) modify(rc, mid + 1, r, ql, qr, k);
	return pushup(x);
}
int query (int x, int l, int r, int ql, int qr) {
	if (tr[x] > 1) return 0;
	if (ql <= l && r <= qr) return cnt[x];
	int mid = (l + r) >> 1, ret = 0; pushdown(x);
	if (ql <= mid) ret += query(lc, l, mid, ql, qr);
	if (qr > mid) ret += query(rc, mid + 1, r, ql, qr);
	return ret;
}
void build (int x, int l, int r) {
	tag[x] = tr[x] = 0, cnt[x] = r - l + 1;
	if (l == r) return ;
	int mid = (l + r) >> 1;
	build(lc, l, mid), build(rc, mid + 1, r);
}

int dfc;
int dep[_], sz[_], son[_], dfn[_], ed[_], pa[_], top[_];
int Px[_], Py[_];

vector <int> e[_];
void dfs1 (int x, int fa) {
	pa[x] = fa, sz[x] = 1, dep[x] = dep[fa] + 1, son[x] = 0;
	for (int y : e[x]) {
		if (y == fa) continue ; 
		dfs1(y, x), sz[x] += sz[y];
		if (sz[y] > sz[son[x]]) son[x] = y;
	}
}
void dfs2 (int x, int tp) {
	top[x] = tp, dfn[x] = ++ dfc;
	if (son[x]) dfs2(son[x], tp);
	for (int y : e[x]) if (!dfn[y]) dfs2(y, y);
	ed[x] = dfc;
}
int LCA (int x, int y) {
	while (top[x] != top[y]) {
		if (dep[top[x]] < dep[top[y]])
			swap(x, y);
		x = pa[top[x]];
	}
	return dep[x] < dep[y] ? x : y;
}
vector <pair<int, int> > vc[_];
long long ret = 0;

int vL, vR;
void ins (int x, int rt) {
	for (auto [y, lca] : vc[x]) 
		if (y == rt) modify(1, 1, n, dfn[x], ed[x], -1);
	for (int y : e[x]) if (y ^ pa[x]) ins(y, rt);
}
void qry (int x, int rt, long long &S) {
	modify(1, 1, n, 1, n, 1);
	for (auto [y, lca] : vc[x]) {
		if (y == lca && dep[lca] >= dep[rt]) modify(1, 1, n, 1, n, -1);
		else if (lca == rt && dfn[y] < dfn[x]) modify(1, 1, n, dfn[y], ed[y], -1);
	}
	S += query(1, 1, n, vL, vR);
	for (int y : e[x]) if (y ^ pa[x]) qry(y, rt, S);
	modify(1, 1, n, 1, n, -1);
	for (auto [y, lca] : vc[x]) 
		if (y == lca && dep[lca] >= dep[rt]) modify(1, 1, n, 1, n, 1);
		else if (lca == rt && dfn[y] < dfn[x]) modify(1, 1, n, dfn[y], ed[y], 1);
}

void solve (int x) {
	for (int y : e[x]) if (y ^ pa[x] && y ^ son[x]) solve(y);
	modify(1, 1, n, dfn[x], dfn[x], 1);
	if (son[x]) {
		solve(son[x]);
		modify(1, 1, n, dfn[son[x]], ed[son[x]], 1);
		for (auto [y, lca] : vc[x]) 
			if (dfn[son[x]] <= dfn[y] && ed[y] <= ed[son[x]]) {
				modify(1, 1, n, dfn[y], ed[y], -1);
			}
		long long S = query(1, 1, n, dfn[son[x]], ed[son[x]]);
		ret += S;
	}
	vL = dfn[x], vR = ed[son[x]];
	for (int y : e[x]) 
		if (y ^ son[x] && y ^ pa[x]) {
			long long S = 0;
			qry(y, x, S), ret += S;
			modify(1, 1, n, dfn[y], ed[y], 1);
			ins(y, x), vR = ed[y];
		}
}
int main () {
	// freopen("gen.in", "r", stdin);
	// freopen("sol.out", "w", stdout);
	T = read();
	while (T --) {
		n = read(), ret = dfc = 0;
		rep(i, 1, n) e[i].clear(), vc[i].clear(), dfn[i] = 0;
		rep(i, 1, n - 1) Px[i] = read(), Py[i] = read();
		rep(i, 1, n - 1) {
			int x = read(), y = read();
			e[x].push_back(y), e[y].push_back(x);
		}
		build(1, 1, n), dfs1(1, 0), dfs2(1, 1);
		rep(i, 1, n - 1) {
			int x = Px[i], y = Py[i], lca = LCA(x, y);
			vc[x].push_back({y, lca}), vc[y].push_back({x, lca});
		}
		solve(1);
		printf("%lld\n", (ret + n));
	}
	return 0;
}
```
