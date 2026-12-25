### 思路

设 $dis_i$ 表示从根到 $i$ 的距离。

对于每一次的添加 $s, t, a, b$，设 $d = lca(s, t)$，则：

- 在 $s$ 到 $d$ 之间的点 $x$ 添加的数为

$$(dis_s - dis_x)\times a + b = -a\times dis_x + (a\times dis_s + b)$$

- 在 $t$ 到 $d$ 之间的点 $x$ 添加的数为

$$(dis_x + dis_s - 2dis_d)\times a + b = a\times dis_x + a\times (dis_s - 2dis_d) + b$$

对于每一条重链，$dis$ 的值一定递增，所以可以以 $dis$ 作为横坐标，建一颗李超线段树，每次添加相当于加入 $O(\log n)$ 条线段，询问的是区间中的最小值，最小值一定是在线段的左右端点上。

总时间复杂度 $O(n\log^3 n)$ 。

### code

```cpp
#include <bits/stdc++.h>
#define int long long
#define ll long long
#define fi first
#define se second
#define pb push_back
#define lb lower_bound
#define re register
#define sz(x) (int(x.size()))
#define all(x) x.begin(), x.end()
#define mst(x, bit) memset(x, bit, sizeof(x))

using namespace std;

const int N = 1e5 + 10, M = 2e6 + 10;
int n, cnt, tot;
int h[N], e[N * 2], w[N * 2], ne[N * 2], idx;
int p[N][25], dep[N], dis[N], siz[N], son[N];
int top[N], g[N], pos[N];

ll rd() {
	ll w = 0, f = 1;
	char ch = getchar();
	while (ch < '0' || ch > '9') {if (ch == '-') f = -1; ch = getchar();}
	while (ch >= '0' && ch <= '9') {w = (w << 3) + (w << 1) + ch - 48; ch = getchar();}
	return f * w;
}

int cmp(ll x, ll y) {
	if (x == y) return 0;
	return x > y ? 1 : -1;
}

void chkmin(ll &x, ll y) {x = min(x, y);}

struct Segment {
	int l, r;
	ll b, slope;
} seg[M];

void add(int a, int b, int c) {
	e[idx] = b, w[idx] = c, ne[idx] = h[a], h[a] = idx ++ ;
}

ll calc(int x, int k) {
	if (!k) return 2e18;
	if (seg[k].l <= x && x <= seg[k].r)
		return seg[k].b + x * seg[k].slope;
	return 2e18;
}

bool cmp2(int k, int x, int y) {
	int g = cmp(calc(k, x), calc(k, y));
	if (g == -1 || (g == 0 && x < y)) return true;
	return false;
}

ll Min(int l, int r, int k) {
	return min(calc(max(seg[k].l, dis[g[l]]), k), calc(min(seg[k].r, dis[g[r]]), k));
}

struct Node{
	int mvp;
	ll mn;
} tr[N << 2];

void upd(int u, int l, int r, int k) {
	int mid = l + r >> 1;
	if (tr[u].mvp == k) return;
	if (cmp2(dis[g[mid]], k, tr[u].mvp)) swap(tr[u].mvp, k);
	if (cmp2(dis[g[l]], tr[u].mvp, k) && cmp2(dis[g[r]], tr[u].mvp, k)) return;
	if (cmp2(dis[g[l]], k, tr[u].mvp)) upd(u << 1, l, mid, k);
	else upd(u << 1 | 1, mid + 1, r, k);
}

void insert(int u, int L, int R, int l, int r, int d) {
    if (l <= L && R <= r) {
		upd(u, L, R, d);
		chkmin(tr[u].mn, min(calc(dis[g[L]], d), calc(dis[g[R]], d)));
		return;
    }
    int mid = L + R >> 1;
    if (l <= mid) insert(u << 1, L, mid, l, r, d);
    if (r > mid) insert(u << 1 | 1, mid + 1, R, l, r, d);
    tr[u].mn = min(Min(L, R, tr[u].mvp), min(tr[u << 1].mn, tr[u << 1 | 1].mn));
}

ll query(int u, int l, int r, int s, int t) {
    if (s <= l && r <= t) return tr[u].mn;
    int mid = l + r >> 1;
    if (s > mid) return min(Min(s, t, tr[u].mvp), query(u << 1 | 1, mid + 1, r, s, t));
    if (t <= mid) return min(Min(s, t, tr[u].mvp), query(u << 1, l, mid, s, t));
    return min(Min(s, t, tr[u].mvp), min(query(u << 1, l, mid, s, t), query(u << 1 | 1, mid + 1, r, s, t)));
}

void dfs1(int u, int fa) {
	siz[u] = 1, p[u][0] = fa, dep[u] = dep[fa] + 1;
	for (int i = 1; i < 20; i ++ ) p[u][i] = p[p[u][i - 1]][i - 1];
	for (int i = h[u]; ~i; i = ne[i]) {
		int ver = e[i];
		if (ver == fa) continue;
		dis[ver] = dis[u] + w[i];
		dfs1(ver, u);
		siz[u] += siz[ver];
		if (siz[ver] > siz[son[u]]) son[u] = ver;
	}
}

void dfs2(int u, int topf) {
	top[u] = topf, pos[u] = ++ tot, g[tot] = u;
	if (son[u]) dfs2(son[u], topf);
	for (int i = h[u]; ~i; i = ne[i]) {
		int ver = e[i];
		if (ver == p[u][0] || ver == son[u]) continue;
		dfs2(ver, ver);
	}
}

int lca(int a, int b) {
	if (dep[a] < dep[b]) swap(a, b);
	for (int i = 19; i >= 0; i -- )
		if (dep[p[a][i]] >= dep[b])
			a = p[a][i];
	if (a == b) return a;
	for (int i = 19; i >= 0; i -- )
		if (p[a][i] != p[b][i])
			a = p[a][i], b = p[b][i];
	return p[a][0];
}

signed main() {
	int n = rd(), m = rd();
	memset(h, -1, sizeof h);
	for (int i = 1; i < n; i ++ ) {
		int u = rd(), v = rd(), w = rd();
		add(u, v, w), add(v, u, w);
	}
	dfs1(1, 0);
	dfs2(1, 1);
	for (int i = 1; i <= n << 4; i ++ ) tr[i].mn = 2e18;
	while (m -- ) {
		int op = rd();
		if (op == 1) {
			int t = rd(), s = rd(), a = rd(), b = rd();
			int d = lca(s, t);
			int x = s, y = t;
			while (dep[top[x]] >= dep[d]) {
				seg[++ cnt] = {dis[g[pos[top[x]]]], dis[g[pos[x]]], (dis[t] - 2 * dis[d]) * a + b, a};
				insert(1, 1, tot, pos[top[x]], pos[x], cnt);
				x = p[top[x]][0];
			}
			if (dep[x] >= dep[d]) {
				seg[++ cnt] = {dis[g[pos[d]]], dis[g[pos[x]]], (dis[t] - 2 * dis[d]) * a + b, a};
				insert(1, 1, tot, pos[d], pos[x], cnt);
			}
			while (dep[top[y]] >= dep[d]) {
				seg[++ cnt] = {dis[g[pos[top[y]]]], dis[g[pos[y]]], dis[t] * a + b, -a};
				insert(1, 1, tot, pos[top[y]], pos[y], cnt);
				y = p[top[y]][0];
			}
			if (dep[y] >= dep[d]) {
				seg[++ cnt] = {dis[g[pos[d]]], dis[g[pos[y]]], dis[t] * a + b, -a};
				insert(1, 1, tot, pos[d], pos[y], cnt);
			}
		} else {
			int s = rd(), t = rd();
			ll ans = 123456789123456789;
			while (top[s] != top[t]) {
				if (dep[top[s]] < dep[top[t]]) swap(s, t);
				ans = min(ans, query(1, 1, tot, pos[top[s]], pos[s]));
				s = p[top[s]][0];
			}
			if (dep[s] > dep[t]) swap(s, t);
			ans = min(ans, query(1, 1, tot, pos[s], pos[t]));
			printf("%lld\n", ans);
		}
	}
	return 0;
}
```
