实则如果是树只需要树剖后就变成链的问题了。

考虑一个一个点加入，然后维护 $f_i$ 表示目前一个点想到达点 $i$ 并且下一步就能往后面走所需要的花费的代价减去其与点 $1$ 的距离，那么添加一个点的时候，由于需要排队，所以在这个点与 $1$ 的路径上的点除了添加的点都需要 $f_i=\max(f_i,f_{i+1})$，由于 $f_i\le f_{i+1}$，所以操作就是 $f_i=f_{i+1}$，然后由于一开始进入的时候需要排队，所以需要这条链加一，然后加入的点 $f_u=f_u+t_i$，之后每个位置贡献要变成 $f_i=\max_{j=1}^if_j$，发现这个东西没法维护，考虑设计 $g_i$ 使得 $f_i=\max_{j=1}^ig_j$，发现可以省去求前缀最大值的操作，链加不耽误，$f_i=f_{i+1}$ 只需要让 $f_1=\max(f_1,f_2)$，$f_2$ 到 $f_{u-1}$ 变成 $f_3$ 到 $f_{u}$，$f_u$ 不变，FHQ-Treap 即可，复杂度 $O(n\log n)$，如果是树则是 $O(n\log^2n)$。

```cpp
#include <bits/stdc++.h>

#define int long long

using namespace std;

const int N = 2e5 + 5;

int n, r, a[N], fa[N], d[N], f[N], id[N], dfn[N], son[N], top[N], ID[N], siz[N], idx, rt;

vector <int> g[N]; 

void dfs1 (int u, int f) {
	fa[u] = f;
	siz[u] = 1;
	for (int v : g[u]) {
		if (v == f) continue;
		d[v] = d[u] + 1;
		dfs1(v, u);
		siz[u] += siz[v];
		if (siz[v] > siz[son[u]]) son[u] = v;
	}
	return;
}

void dfs2 (int u, int f) {
	dfn[u] = ++ idx;
	top[u] = f;
	if (son[u]) dfs2(son[u], f);
	for (int v : g[u]) {
		if (v == fa[u] || v == son[u]) continue;
		dfs2(v, v);
	}
	return;
}

bool cmp (int a, int b) {
	return d[a] < d[b];
}

struct node {
	int ls, rs, siz, v, maxn, add, rd;
};

node t[N];

inline void push_up (const int p) {
	t[p].siz = t[t[p].ls].siz + t[t[p].rs].siz + 1;
	t[p].maxn = max({t[t[p].ls].maxn, t[t[p].rs].maxn, t[p].v});
	return;
}

inline void lazy_tag (const int p, const int d) {
	if (!p) return;
	t[p].v += d;
	t[p].maxn += d;
	t[p].add += d;
	return;
}

inline void push_down (const int p) {
	if (t[p].add) {
		lazy_tag(t[p].ls, t[p].add);
		lazy_tag(t[p].rs, t[p].add);
		t[p].add = 0;
	}
	return;
}

void split (const int rt, const int k, int &x, int &y) {
	if (!rt) {
		x = y = 0;
		return;
	}
	push_down(rt);
	if (t[t[rt].ls].siz < k) {
		x = rt;
		split(t[rt].rs, k - t[t[rt].ls].siz - 1, t[x].rs, y);
		push_up(x);
	} else {
		y = rt;
		split(t[rt].ls, k, x, t[y].ls);
		push_up(y);
	}
	return;
}

int merge (const int x, const int y) { 
	if (!x) return y;
	if (!y) return x;
	push_down(x), push_down(y);
	if (t[x].rd < t[y].rd) {
		t[x].rs = merge(t[x].rs, y);
		push_up(x);
		return x;
	} 
	t[y].ls = merge(x, t[y].ls);
	push_up(y);
	return y;
}

int upd (int x) {
    int res = 0;
	if (x == r) return 0;
	vector <int> len;
	vector <pair <int, int> > V;
	int now = 0;
	vector <int> at;
	while (x) {
		len.push_back(d[x] - d[top[x]] + 1);
		V.push_back({dfn[top[x]], dfn[x]});
		int X, Y, Z;
		split(rt, dfn[top[x]] - 1, X, Y);
		split(Y, d[x] - d[top[x]] + 1, Y, Z);
		res = max(res, t[Y].maxn + 1);
		lazy_tag(Y, 1);
		at.push_back(Z);
		rt = X;
		now = merge(Y, now);
		x = fa[top[x]];
	}
	reverse(len.begin(), len.end());
	reverse(V.begin(), V.end());
	reverse(at.begin(), at.end());
	int X, Y;
	split(now, 2, X, Y);
	now = Y;
	int v = t[X].maxn;
	split(X, 1, X, Y);
	t[X].v = t[X].maxn = v;
	int tx, ty;
	split(now, t[now].siz - 1, tx, ty);
	t[Y].v = t[Y].maxn = t[ty].v;
	now = merge(tx, ty);
	now = merge(merge(X, now), Y);
	for (int i = 0; i < (int)len.size(); ++ i ) {
		split(now, len[i], X, now);
		rt = merge(rt, merge(X, at[i]));
	}
	return res;
}

void modify (int x) {
	while (x) {
		int X, Y, Z;
		split(rt, dfn[top[x]] - 1, X, Y);
		split(Y, d[x] - d[top[x]] + 1, Y, Z);
		lazy_tag(Y, 1);
		rt = merge(merge(X, Y), Z);
		x = fa[top[x]];
	}
	return;
}

int que (int x) {
	int res = 0;
	while (x) {
		int X, Y, Z;
		split(rt, dfn[top[x]] - 1, X, Y);
		split(Y, d[x] - d[top[x]] + 1, Y, Z);
		res = max(res, t[Y].maxn);
		rt = merge(merge(X, Y), Z);
		x = fa[top[x]];
	}
	
	return res;
}

int s[N];

signed main() {
	ios :: sync_with_stdio(0), cin.tie(0), cout.tie(0);
	
	cin >> n;
	r = 1;
	for (int i = 1; i <= n; ++ i ) cin >> s[i] >> a[i];
	for (int i = 1; i < n; ++ i ) {
		g[i].push_back(i + 1);
		g[i + 1].push_back(i);
	}
	dfs1(r, 0);
	dfs2(r, r);
    for (int i = 1; i <= n; ++ i ) {
    	t[i].rd = rand();
    	t[i].siz = 1;
    	rt = merge(rt, i);
	}
	int res = 0;
	for (int T = n; T >= 1; -- T ) {
		int i = s[T];
		int mx = 0;
		if (i == r) {
			modify(i);
			mx = que(i);
		} else {
			mx = upd(i);
		}
        int X, Y, Z;
        split(rt, dfn[i] - 1, X, Y);
        split(Y, 1, Y, Z);
        t[Y].v = t[Y].maxn = mx + a[T];
        rt = merge(merge(X, Y), Z);
		res = max(res, mx + a[T] + d[i]);
	}
	cout << res << '\n';
	
	return 0;
} 
```
