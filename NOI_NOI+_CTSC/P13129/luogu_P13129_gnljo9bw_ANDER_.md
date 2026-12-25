题面意思就是求某点的颜色，以及最后更改为该颜色的操作，带修。

先考虑链的情况。首先，每次操作至多增加 $1$ 个段。所以同二元组 $(a,b)$ 的连续段为 $\Theta(n)$ 级别，即可暴力维护。修改时相当于改前缀，可以使用栈维护。时间复杂度做到 $\Theta(n\log n)$。具体地，开两棵线段树维护二元组的两维，支持区间赋值，单点查询。修改时分讨即可。

现在上树，简单套树剖即可做到 $\Theta(n\log^2n)$。因为树剖常数小，可以直接通过。

空间线性。

```
int n, m, q;
int fa[N], sz[N], hs[N], top[N], dfn[N];
vector<int> g[N];
struct INFO {int l, r, x;};
vector<INFO> st[N];
void upd(int u, int c, int d) {
	while(u) {
		int tp = top[u], R = dfn[u];
		while(!st[tp].empty() && st[tp].back().l <= dfn[u]) {
			int l = st[tp].back().l, r = st[tp].back().r, x = st[tp].back().x;
			st[tp].pop_back();
			if(r <= dfn[u]) {
				if(x != c) T1.upd(1, 1, n, l, r, c), T2.upd(1, 1, n, l, r, d);
			} else {
				if(x == c) R = r;
				else {T1.upd(1, 1, n, l, dfn[u], c), T2.upd(1, 1, n, l, dfn[u], d), st[tp].push_back({dfn[u] + 1, r, x});}
			}
		}
		st[tp].push_back({dfn[tp], R, c}), u = fa[tp];
	}
	return;
}
pair<int, int> qry(int u) {return {T1.qry(1, 1, n, dfn[u]), T2.qry(1, 1, n, dfn[u])};} 
```
