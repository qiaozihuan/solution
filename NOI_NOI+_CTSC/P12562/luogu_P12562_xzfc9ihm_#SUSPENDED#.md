不会任何树上题。

题意转化成：维护点集 $S$，操作为插入/删除，或者查询所有点集中的点到某两点的最小距离和。

那么这个东西其实之和点集的点到这个链的距离有关系，我们对于这个点的位置分讨：

- 这个点 $w$ 在 $\operatorname{LCA}(u,v)$ 的子树里。我们维护 $f_u$ 为：$u$ 子树内最近的在点集里的点的距离，那么找到 $Path(u,v)$ 上一点 $a$，那么答案就为 $\operatorname{dis}(u,v)+2\times f_a$，于是需要维护 $f_a$。
- $w$ 不在 $\operatorname{LCA}(u,w)$ 的子树里，那么在 $Path(\operatorname{LCA}(u,w),1)$ 中选出一点 $a$，答案为 $\operatorname{dis}(u,v)+2\times( f_a+dep_{\operatorname{LCA}(u,v)}-dep_a)$，需要维护 $f_a-dep_a$。

考虑树剖。维护 $val_i$ 为 $i$ 所有轻儿子 $j$ 中 $f_j+1$ 的最小值。我们发现：对于重链中的节点某个轻儿子 $p$，对于链头 $f_x$ 的影响为：$f_x=\min(f_x, f_p+dep_p-dep_x)$，$f_x-dep_x$ 的影响为：$f_x-dep_x=\min(f_x,f_p+dep_p-2\times dep_x)$。于是我们顺手再维护一个 $f_x+dep_x$ 来更新。

对于链头的所有 $f_x$，我们可以用 multiset 维护。

时间复杂度 $O(n\log^2 n)$。

:::success[AC code]
```cpp
const int N = 2e5 + 8;
int n, q;
vector<int> G[N];
int fat[N], dep[N], sz[N];
int tot, seq[N], dfn[N];
int hson[N], top[N], ed[N];
void dfs(int u, int fa) {
	fat[u] = fa;
	dep[u] = dep[fa] + 1;
	sz[u] = 1;
	for(auto v: G[u]) {
		if(v == fa) continue;
		dfs(v, u);
		sz[u] += sz[v];
		if(sz[hson[u]] < sz[v])
			hson[u] = v;
	}
}
void redfs(int u, int tp) {
	dfn[u] = ++tot;
	seq[tot] = u;
	top[u] = tp;
	ed[tp] = u;
	if(hson[u]) redfs(hson[u], tp);
	for(auto v: G[u]) {
		if(v == fat[u] || v == hson[u]) continue;
		redfs(v, v);
	}
}
multiset<int> S[N];
int get(int pos) {
	if(S[pos].empty()) return INF;
	return *S[pos].begin();
} 
struct SGT {
#define ls (o << 1)
#define rs (o << 1 | 1)
#define mid ((l + r) >> 1)
	struct node {
		int a, b, c;
		node() { a = b = c = 1e9; }
	}tr[N << 2], tmp;
	node pd(node x, node y) {
		node res;
		res.a = min(x.a, y.a);
		res.b = min(x.b, y.b);
		res.c = min(x.c, y.c);
		return res;
	}
	void build(int o, int l, int r) {
		if(l == r) {
			tr[o].a = get(seq[l]);
			tr[o].b = get(seq[l]) + dep[seq[l]];
			tr[o].c = get(seq[l]) - dep[seq[l]];
			return ;
		}
		build(ls, l, mid);
		build(rs, mid + 1, r);
		tr[o] = pd(tr[ls], tr[rs]);
	}
	void upd(int o, int l, int r, int pos) {
		if(l == r) {
			tr[o].a = get(seq[l]);
			tr[o].b = get(seq[l]) + dep[seq[l]];
			tr[o].c = get(seq[l]) - dep[seq[l]];
			return ;
		}
		if(pos <= mid) upd(ls, l, mid, pos);
		else upd(rs, mid + 1, r, pos);
		tr[o] = pd(tr[ls], tr[rs]);
	}
	node qry(int o, int l, int r, int L, int R) {
		if(L > R) return tmp;
		if(L <= l && r <= R) return tr[o];
		if(R <= mid) return qry(ls, l, mid, L, R);
		if(mid < L) return qry(rs, mid+1, r, L, R);
		return pd(qry(ls, l, mid, L, R), qry(rs, mid + 1, r, L, R));
	}
}T;
int c[N];
void add(int u) {
	int len = 0;
	while(u) {
		S[u].insert(len);
		T.upd(1, 1, n, dfn[u]);
		len += dep[u] - dep[top[u]] + 1;
		u = fat[top[u]];
	}
}
void del(int u) {
	int len = 0;
	while(u) {
		S[u].erase(S[u].lower_bound(len));
		T.upd(1, 1, n, dfn[u]);
		len += dep[u] - dep[top[u]] + 1;
		u = fat[top[u]];
	}
}
int qry(int u, int v) {
	int res = INF, len = 0;
	while(top[u] != top[v]) {
		if(dep[top[u]] < dep[top[v]]) swap(u, v);
		res = min(res, T.qry(1, 1, n, dfn[top[u]], dfn[u]).a);
		res = min(res, T.qry(1, 1, n, dfn[u], dfn[ed[top[u]]]).b - dep[u]);
		len += dep[u] - dep[top[u]] + 1;
		u = fat[top[u]];
	}
	if(dep[u] > dep[v]) swap(u, v); 
	len += dep[v] - dep[u];
	res = min(res, T.qry(1, 1, n, dfn[u], dfn[v]).a);
	res = min(res, T.qry(1, 1, n, dfn[v], dfn[ed[top[u]]]).b - dep[v]);
	if(u != 0) {
		int le = 0;
		while(u) {
			res = min(res, T.qry(1, 1, n, dfn[top[u]], dfn[u]).c + dep[u] + le);
			res = min(res, T.qry(1, 1, n, dfn[u], dfn[ed[top[u]]]).b - dep[u] + le);
			le += dep[u] - dep[top[u]] + 1;
			u = fat[top[u]];
		}
	}
	return res * 2 + len;
}
int main()
{
//  freopen("bridge.in", "r", stdin);
//  freopen("bridge.out", "w", stdout);	
	read(n); read(q);
	rep(i, 1, n - 1) {
		int u, v;
		read(u), read(v);
		G[u].pb(v);
		G[v].pb(u);
	} 
	dfs(1, 0);
	redfs(1, 1);
	while(q--) {
		int op, x, y;
		read(op);
		if(op == 1) {
			read(x);
			c[x] ^= 1;
			if(c[x]) add(x);
			else del(x);
		}
		else {
			read(x), read(y);
			int res = qry(x, y);
			if(res >= INF) puts("-1");
			else print(res), print('\n');
		}
	}
	return 0;
}
```
:::
