神秘的唐诗做法。

显然答案是路径长度加上两倍的路径上的点到离其最近的可通行的点距离。

首先对操作序列分块。

然后操作序列里经受过修改状态的点只有 $\sqrt n$ 个，先把其他的跑个树形 dp，然后建线段树树剖求，复杂度 $O(q\sqrt n+q\log^2n)$。

然后枚举这 $\sqrt n$ 个点，看看他们对于操作的贡献，显然是这个点到两个端点的距离之和，直接求复杂度是 $\log$ 的，使用 $O(1)$ 欧拉序 lca 即可做到 $O(1)$，从而使得这一部分复杂度是 $O(n\sqrt n)$。

你以为做完了，不，这个做法常数非常大，会被卡常。

首先树形 dp 按照 dfs 序枚举，不要递归。

该用常量的用常量，建线段树的时候不用重新赋值左右端点。

展开计算公式进行优化。

然后你就过了。

代码：

```cpp
#include <bits/stdc++.h>

#define ls(x) ((x) << 1)
#define rs(x) ((x) << 1 | 1) 

using namespace std;

const int N = 4e5 + 5;

const int B = 925;

int n, q, dfn[N], top[N], siz[N], son[N], fa[N], dpt[N], num, F[N], G[N], st[N][21], id[N], idx, Log2[N], h[N], nxt[N], to[N], ID[N], ct, len[N];

void add (int u, int v) {
	to[ ++ ct] = v;
	nxt[ct] = h[u];
	h[u] = ct;
	return;
}

bool is[N], ok[N], now[N];

struct que {
	int o, u, v, ans;
};

que b[N];

void dfs1 (int u, int f) {
	dpt[u] = dpt[f] + 1;
	fa[u] = f;
	siz[u] = 1;
	for (int i = h[u]; i; i = nxt[i] ) {
		const int v = to[i];
		if (v == f) continue;
		dfs1(v, u);
		siz[u] += siz[v];
		if (siz[v] > siz[son[u]]) son[u] = v;
	}
	return;
}

void dfs2 (int u, int f) {
	dfn[u] = ++ num;
	ID[num] = u;
	top[u] = f;
	if (son[u]) dfs2(son[u], f);
	for (int i = h[u]; i; i = nxt[i] ) {
		const int v = to[i];
		if (v == fa[u] || v == son[u]) continue;
		dfs2(v, v);
	}
	return;
}

void dfs (int u, int fa) {
	id[u] = ++ idx;
	st[idx][0] = u;
	for (int i = h[u]; i; i = nxt[i] ) {
		const int v = to[i];
		if (v == fa) continue;
		dfs(v, u);
		st[ ++ idx][0] = u;
	}
	return;
}

inline int lca (int u, int v) {
	u = id[u], v = id[v];
	if (u > v) swap(u, v);
	const int s = Log2[v - u + 1];
	u = st[u][s], v = st[v - (1 << s) + 1][s];
	return dpt[u] < dpt[v] ? u : v;
}

inline int dis (const int u, const int v) {
	return dpt[u] + dpt[v] - (dpt[lca(u, v)] << 1);
}

struct node {
	int l, r, minn;
};

node t[4 * N];

void Build (const int l, const int r, const int p) {
	t[p].l = l, t[p].r = r;
	if (l == r) {
		return;
	}
	const int mid = (l + r) >> 1;
	Build (l, mid, ls(p));
	Build (mid + 1, r, rs(p));
	return;
}

void build (const int p) {
	if (t[p].l == t[p].r) {
		t[p].minn = G[t[p].l];
		return;
	}
	build(ls(p));
	build(rs(p));
	t[p].minn = min(t[ls(p)].minn, t[rs(p)].minn);
	return;
}

int query (const int l, const int r, const int p) {
	if (l <= t[p].l && t[p].r <= r) {
		return t[p].minn;
	}
	const int mid = (t[p].l + t[p].r) >> 1;
	if (l <= mid && r > mid) return min(query (l, r, ls(p)), query (l, r, rs(p)));
	if (l <= mid) return query (l, r, ls(p));
	return query (l, r, rs(p));
}

inline int Que (int u, int v) {
	int minn = 1e9;
	while (top[u] != top[v]) {
		if (dpt[top[u]] < dpt[top[v]]) swap(u, v);
		minn = min(minn, query(dfn[top[u]], dfn[u], 1));
		u = fa[top[u]];
	}
	if (dfn[u] > dfn[v]) swap(u, v);
	minn = min(minn, query(dfn[u], dfn[v], 1));
	return minn;
}

vector <int> g[N];

signed main() {
//	freopen("a.in","r",stdin);
//	freopen("a.out","w",stdout);
	ios :: sync_with_stdio(0), cin.tie(0), cout.tie(0);
	
	cin >> n >> q;
	
	for (int i = 1, u, v; i < n; ++ i ) {
		cin >> u >> v;
		add(u, v);
		add(v, u);
	}
	
	for (int i = 1, o, u, v; i <= q; ++ i ) {
		cin >> o >> u;
		if (o == 2) cin >> v;
		b[i] = {o, u, v};
	}
	
	dfs1(1, 0);
	dfs2(1, 1);
	dfs(1, 0);
	
	for (int i = 1; i <= n; ++ i )
	    for (int j = h[i]; j; j = nxt[j] )
	        if (to[j] != fa[i])
	            g[i].push_back(to[j]); 
	
	memset(h, 0, sizeof(h));
	memset(nxt, 0, sizeof(nxt));
	memset(to, 0, sizeof(to));
	ct = 0;
	
	for (int i = 1; i <= n; ++ i )
	    for (int j : g[i])
	        add(i, j);
	
	for (int j = 1; j <= 20; ++ j )
	    for (int i = 1; i + (1 << (j - 1)) - 1 <= idx; ++ i )
	        st[i][j] = dpt[st[i][j - 1]] < dpt[st[i + (1 << (j - 1))][j - 1]] ? st[i][j - 1] : st[i + (1 << (j - 1))][j - 1];
	        
	for (int i = 2; i <= 4e5; ++ i ) Log2[i] = Log2[i >> 1] + 1;
	
	for (int i = 1; i <= n; ++ i ) {
		int u = i;
		while (top[u]) {
			++ len[i];
			u = fa[top[u]];
		}
	}
	
	Build(1, n, 1);
	
	for (int l = 1, r; l <= q; l += B ) {
		r = min(q, l + B - 1);
		for (int i = l; i <= r; ++ i )
		    if (b[i].o == 1)
		        is[b[i].u] = true;
	    
		for (int i = 1; i <= n; ++ i ) ok[i] = now[i] && !is[i];
		
		G[0] = 1e9;
		for (int i = n; i >= 1; -- i ) {
			const int u = ID[i];
			F[u] = ok[u] ? 0 : 1e9; 
			for (int i = h[u]; i; i = nxt[i] ) {
				F[u] = min(F[u], F[to[i]] + 1);
			} 
		}
		for (int i = 1; i <= n; ++ i ) {
			const int u = ID[i];
			G[dfn[u]] = min(G[dfn[fa[u]]] + 1, F[u]);
		}
		
		build(1);
			        
		for (int i = l; i <= r; ++ i ) 
			if (b[i].o == 2)
			    b[i].ans = dis(b[i].u, b[i].v) + 2 * Que(b[i].u, b[i].v); 
		
		for (int u = 1; u <= n; ++ u )
		    if (is[u]) {
		    	for (int i = l; i <= r; ++ i ) {
		    		if (b[i].o == 2) {
		    			if (!now[u]) continue;
		    			b[i].ans = min(b[i].ans, (dpt[u] << 1) + dpt[b[i].u] + dpt[b[i].v] - ((dpt[lca(u, b[i].u)] + dpt[lca(u, b[i].v)]) << 1));
					} 
					if (b[i].o == 1 && b[i].u == u) now[u] ^= 1;
				}
			}
		        
		for (int i = l; i <= r; ++ i )
		    if (b[i].o == 1)
		        is[b[i].u] = false;
		 
	}
	
	for (int i = 1; i <= q; ++ i )
	    if (b[i].o == 2) {
	    	if (b[i].ans > 1e8) cout << -1 << '\n';
	    	else cout << b[i].ans << '\n';
		}
			     
	 
	return 0;
}
```
