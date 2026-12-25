### Description

给你一棵树，初始每个数都是 `123456789123456789`。每次有如下两种操作/询问：

- `1 s t a b` ：将 $s$ 到 $t$ 路径上的每个点权值都与 $dis(s,u)\times a+b$ 取一个 $\min$。
- `2 s t `：求 $s$ 到 $t$ 路径上的所有点的权值的最小值。

### Solution

先进行一次树链剖分，这样，我们就把链上的操作询问转移到了序列上。

因为 $dis(s,u)$ 可以用 $dep_s-dep_u$ 来表示，所以我们把 $s$ 到 $t$ 的链分成两部分，分成 $s$ 到 $lca$ 和 $lca$ 到 $t$。

所以对于第一段的一个点 $u$，我们设它对应的修改权值为 $w$，则：
$$
w=(dep_s-dep_u)\times a+b=-a\times dep_u+(a\times dep_s+b)
$$
这个很像一个直线斜截式，且斜率和截距都是定值，自变量是 $dep_u$。同理我们来看第二段：
$$
w=(dep_s-dep_{lca}+dep_u-dep_{lca})\times a+b=a\times dep{u}+(-2a\times dep_{lca}+dep_{s}\times a+b)
$$
这也是一个斜截式，自变量还是 $dep_u$。

所以我们相当于是 $s$ 到 $lca$ 和 $lca$ 到 $t$ 整体分别添加了两条直线，然后每个点把自己的 $dep_u$ 带进去算，算出来的就是这一次修改对它的贡献。

由于一条重链它的 $dep$ 是**单调递增**的，所以我们可以用**李超线段树**来维护。每次我们添加**线段**，查询某个区间内的最低的纵坐标。所以我们除了维护区间最优先段外还要再维护一个区间最低纵坐标，每次要注意 `update` 一下。

### Code

一定要注意及时 `update`。

```cpp
#include <bits/stdc++.h>
using namespace std;
const int MAXN = 100000;
const long long INF = 123456789123456789;
int n, m;
struct edge {int v, w; };
vector<edge> G[MAXN + 5];
int cnt, L[MAXN + 5], R[MAXN + 5], son[MAXN + 5], father[MAXN + 5], head[MAXN + 5], siz[MAXN + 5], FF[MAXN + 5];
long long dep[MAXN + 5];
void dfs1(int u, int fa) {
	siz[u] = 1;
	for (auto E : G[u]) {
		int v = E.v, w = E.w;
		if (v == fa) continue;
		dep[v] = dep[u] + w; 
		father[v] = u;
		dfs1(v, u);
		if (siz[v] > siz[son[u]]) son[u] = v;
		siz[u] += siz[v];
	}
	return;
}
void dfs2(int u, int fa, int tp) {
    L[u] = ++ cnt; head[u] = tp; FF[cnt] = u;
    if (son[u]) dfs2(son[u], u, tp);
    for (auto E : G[u]) {
    	int v = E.v, w = E.w;
        if (v == fa || v == son[u]) continue;
        dfs2(v, u, v);
    }
    R[u] = cnt;
    return;
}
struct line {
    long long k, b;
};
long long get(line l, int x) {return l.k * dep[FF[x]] + l.b;}
struct node {
	int L, R;
	long long val;
	line li;
} seg[4 * MAXN + 5];
void build(int id, int l, int r) {
    line t = {0, INF};
    seg[id] = {l, r, INF, t};
    if (l == r) return;
    int mid = (l + r) / 2;
    build(id << 1, l, mid);
    build(id << 1 | 1, mid + 1, r);
    return ;
}
void update(int id) {
	seg[id].val = min(seg[id].val, min(seg[id << 1].val, seg[id << 1 | 1].val));
	seg[id].val = min(seg[id].val, min(get(seg[id].li, seg[id].L), get(seg[id].li, seg[id].R)));
	return ;
}
void cover(int id, line q) {
    int mid = (seg[id].L + seg[id].R) / 2;
    if (get(q, mid) < get(seg[id].li, mid)) swap(q, seg[id].li);
    if (seg[id].L == seg[id].R) {
    	seg[id].val = min(seg[id].val, min(get(seg[id].li, seg[id].L), get(seg[id].li, seg[id].R)));
    	return;
	}
    if (get(q, seg[id].L) < get(seg[id].li, seg[id].L))
        cover(id << 1, q);
    if (get(q, seg[id].R) < get(seg[id].li, seg[id].R))
        cover(id << 1 | 1, q);
    update(id);
    return;
}
void modify(int id, int linel, int liner, line q) {
    if (seg[id].R < linel || liner < seg[id].L) return ;
    if (linel <= seg[id].L && seg[id].R <= liner) {
        cover(id, q);
        return;
    }
    modify(id << 1, linel, liner, q);
	modify(id << 1 | 1, linel, liner, q);
	update(id);
    return ;	
}
long long query(int id, int ql, int qr) {
	if (ql <= seg[id].L && seg[id].R <= qr) {
		return seg[id].val;
	}
	if (seg[id].L > qr || seg[id].R < ql) return INF;
	long long ans = min(get(seg[id].li, max(ql, seg[id].L)), get(seg[id].li, min(qr, seg[id].R)));
	return min(ans, min(query(id << 1, ql, qr), query(id << 1 | 1, ql, qr)));
}
void add(int x, int y, line q) {
    while (head[x] != head[y]) {
        if (dep[head[x]] < dep[head[y]]) swap(x, y);
        modify(1, L[head[x]], L[x], q);
        x = father[head[x]];
    }
    if (dep[x] > dep[y]) swap(x, y);
    modify(1, L[x], L[y], q);
    return ;
}
long long ask(int x, int y) {
    long long ans = INF;
    while (head[x] != head[y]) {
        if (dep[head[x]] < dep[head[y]]) swap(x, y);
        ans = min(ans, query(1, L[head[x]], L[x]));
        x = father[head[x]];
    }
    if (dep[x] > dep[y]) swap(x, y);
    ans = min(ans, query(1, L[x], L[y]));
    return ans;
}
int getlca(int x, int y) {
    while (head[x] != head[y]) {
        if (dep[head[x]] < dep[head[y]]) swap(x, y);
        x = father[head[x]];
    }
    if (dep[x] > dep[y]) swap(x, y);
    return x;
}
signed main() {
	scanf("%d%d", &n, &m);
	for (int i = 1; i < n; i ++) {
		int u, v, w;
		scanf("%d%d%d", &u, &v, &w);
		G[u].push_back({v, w});
		G[v].push_back({u, w});
	}
    dfs1(1, 0); dfs2(1, 0, 1);
    build(1, 1, cnt);
    for (int i = 1; i <= m; i ++) {
    	int op; scanf("%d", &op);
    	if (op == 1) {
    		int s, t, a, b;
    		scanf("%d%d%d%d", &s, &t, &a, &b);
    		int lc = getlca(s, t);
    		line tmp = {-a, a * dep[s] + b};
    		add(s, lc, tmp);
    		tmp = {a, dep[s] * a - 2 * dep[lc] * a + b};
    		add(lc, t, tmp);
		} else {
			int s, t;
			scanf("%d%d", &s, &t);
			printf("%lld\n", ask(s, t));
		}
	}
    return 0;
}
```
