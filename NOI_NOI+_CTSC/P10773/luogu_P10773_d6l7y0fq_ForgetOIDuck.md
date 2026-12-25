### 题意

给定一个常数 $G$ 和一棵大小为 $n$ 的树，每个边有两种边权 $d_i,t_i$。

定义一条路径的价值：有一个变量 $x$ 初始为 $G$，从起点开始往终点走，每遇到一条边价值加上 $x\times d$，$x$ 加上 $t$。现有两种操作：询问一条路径；更改一条边的 $t$。

### 思路

考虑树剖，思考如何合并线段树上区间。

左半边区间使右半边产生了什么影响？将右半边 $x$ 的初始值增加了左半边的 $\sum t$；这对价值又有何影响？右半边每条边带来的贡献都增加了 $d~\times$ 左半边的 $\sum t$。

综合起来，我们称左右两半区间分别称为 $ls,rs$，总区间称为 $x$；$t$ 的和、$d$ 的和、答案分别称为 $sumt,sumd,ans$，那么我们有：
$$$
sumt_x=sumt_{ls}+sumt_{rs}\\

sumd_x=sumd_{ls}+sumd_{rs}\\

ans_x=ans_{ls}+ans_{rs}+sumt_{ls}\times sumd_{rs}
$$$

线段树维护即可，修改也是简单的。时间复杂度 $O(n\log^2n)$。

一些细节：

- 要取模。

- 注意到这是边权而树剖维护的是点权，于是我们把每个边权挂到较深的点上，注意查询的时候不要查到两个点的 $\operatorname{lca}$，因为对应的边权不在路径上。

- 注意到这个合并是有先后顺序的。所以对于每个区间我们需要预处理一正一反两种顺序的 $ans$，查询合并的时候也要注意先后和正反。

### 代码

```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
const ll mod = 1e9 + 7;
ll n, G, m, de[200002], te[200002], d[100002], t[100002], h[100002], e[200002], ne[200002], idx;
ll sz[100002], dep[100002], fa[100002], gen[100002], dfn[100002], nfd[100002];
struct node {
	ll sumt, sumd, sl, sr;
} tr[4000002];
inline void add(ll x, ll y, ll dd, ll tt) {
	e[++ idx] = y, de[idx] = dd, te[idx] = tt, ne[idx] = h[x], h[x] = idx;
}
void dfs_sz(ll x) {
	sz[x] = 1;
	dep[x] = dep[fa[x]] + 1;
	for (ll i = h[x]; i; i = ne[i]) {
		ll y = e[i];
		if (y == fa[x]) continue;
		d[y] = de[i], t[y] = te[i], fa[y] = x, dfs_sz(y), sz[x] += sz[y];
	}
}
void dfs_gen(ll x) {
	ll res = 0;
	nfd[dfn[x] = ++ idx] = x;
	for (ll i = h[x]; i; i = ne[i]) {
		ll y = e[i];
		if (y == fa[x]) continue;
		if (sz[y] > sz[res]) res = y;
	}
	if (res) gen[res] = gen[x], dfs_gen(res);
	for (ll i = h[x]; i; i = ne[i]) {
		ll y = e[i];
		if (y == fa[x] || y == res) continue;
		gen[y] = y, dfs_gen(y);
	}
}
inline node merge(node ls, node rs) {
	return {
		(ls.sumt + rs.sumt) % mod, 
		(ls.sumd + rs.sumd) % mod,
		(ls.sl + rs.sl + ls.sumt * rs.sumd % mod) % mod, 
		(rs.sr + ls.sr + rs.sumt * ls.sumd % mod) % mod
	};
}
void build(ll x, ll l, ll r) {
	if (l == r) return tr[x] = {t[nfd[l]], d[nfd[l]], G * d[nfd[l]], G * d[nfd[l]]}, void();
	ll mid = l + r >> 1, ls = x << 1, rs = x << 1 | 1;
	build(ls, l, mid);
	build(rs,mid+1,r);
	tr[x] = merge(tr[ls], tr[rs]);
}
node query(ll x, ll l, ll r, ll ansl, ll ansr) {
	if (ansl > ansr) return {0, 0, 0, 0};
	if (ansl <= l && ansr >= r) return tr[x];
	ll mid = l + r >> 1, ls = x << 1, rs = x << 1 | 1;
	if (mid >= ansr) return query(ls, l, mid, ansl, ansr);
	if (mid <  ansl) return query(rs,mid+1,r, ansl, ansr);
	return merge(query(ls, l, mid, ansl, ansr), query(rs, mid + 1, r, ansl, ansr));
}
void update(ll x, ll l, ll r, ll p, ll v) {
	if (l == p && r == p) return tr[x].sumt = v, void();
	ll mid = l + r >> 1, ls = x << 1, rs = x << 1 | 1;
	if (mid >= p) update(ls, l, mid, p, v);
	if (mid <  p) update(rs,mid+1,r, p, v);
	tr[x] = merge(tr[ls], tr[rs]);
}
int main() {
	ios::sync_with_stdio(0);
	cin.tie(0), cout.tie(0);
	cin >> n >> G;
	for (ll x, y, dd, tt, i = 1; i < n; i ++ ) cin >> x >> y >> dd >> tt, add(x, y, dd, tt), add(y, x, dd, tt);
	dfs_sz(1);
	gen[1] = 1; idx = 0;
	dfs_gen(1);
	build(1, 1, n);
	cin >> m;
	for (ll op, x, y, tt; m --; ) {
		cin >> op;
		if (op == 1) {
			cin >> x >> y;
			node resx = {0, 0, 0, 0}, resy = {0, 0, 0, 0};
			while (gen[x] != gen[y]) {
				if (dep[gen[x]] > dep[gen[y]]) resx = merge(query(1, 1, n, dfn[gen[x]], dfn[x]), resx), x = fa[gen[x]];
				else resy = merge(query(1, 1, n, dfn[gen[y]], dfn[y]), resy), y = fa[gen[y]];
			}
			if (dep[x] > dep[y]) resx = merge(query(1, 1, n, dfn[y] + 1, dfn[x]), resx);
			else resy = merge(query(1, 1, n, dfn[x] + 1, dfn[y]), resy);
			swap(resx.sl, resx.sr);
			cout << merge(resx, resy).sr << "\n";
		}
		if (op == 0) cin >> x >> y >> tt, update(1, 1, n, (dep[x] > dep[y] ? dfn[x] : dfn[y]), tt);
	}
}
```
