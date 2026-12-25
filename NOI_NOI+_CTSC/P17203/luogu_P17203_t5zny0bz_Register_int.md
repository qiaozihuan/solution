额我不知道出题人该写谁。bz02 提出的原版本是，只需要求 $1$ 的答案并且 $n\le 500$。我认为我在后半部分做的工作和前面没有任何关系。大家觉得呢，不妥的话改回去吧。

显然地，我们只需要考虑限制最紧的地方，即直线的交点。当然还会有平行的情况，此时每条直线上随便再选一个代表点即可。交点个数为 $\mathcal{O}(n^2)$，枚举之后可以判定每个条件是否合法，再做 $\mathcal{O}(n)$ 暴力统计即可做到 $\mathcal{O}(n^3)$。

考虑优化。直接枚举每个交点过于菜了，我们将同一条直线上的交点从左到右依次处理。因为每个限制是一个半平面，那么能让一个限制合法的交点形如一个前缀或者后缀。对其进行扫描线，设合法为白点，不合法为黑点，等价于每次做单点反转，要求每个点所在连通块大小的历史最大值。因为是单点修改，我们只需要在一个点从黑变白时更新其所在连通块即可。我们只需要解决：

- 单点 flip。
- 极大白色连通块 chkmax。

对于每个点赋权值 $w_i$，表示 $i$ 到根的黑点个数，设答案为 $x_i$。可以发现一个性质：一个以 $u$ 为根的极大白色连通块，就是由 $u$ 子树内所有 $w_i$ 取到最小值的点构成的连通块。拍到 dfn 上后即可转化为：

- 区间对 $w_i$ 加。
- 区间对 $w_i$ 最小值位置的 $x_i$ chkmax。

可以直接用线段树 $\mathcal{O}(\log n)$ 解决。还需要找到连通块的根，也即找到往上最浅的黑点。考虑重剖，每条重链用 set 维护黑点位置。此时我们只需要暴力跳到最浅黑点所在重链，然后在重链上做 lower bound。由于中间的所有重链只需要查询 set 内最小值，是 $\mathcal{O}(1)$ 的，因此时间复杂度也是 $\mathcal{O}(\log n)$。

枚举 $n$ 条直线各做一遍即可，时间复杂度 $\mathcal{O}(n^2\log n)$。当然如果不小心写成 2log 了，可能因为常数很小也能通过。

```cpp
#include <bits/stdc++.h>

using namespace std;

typedef long long ll;
typedef __int128 lll;

const int MAXN = 2e3 + 10;

inline void chkmax(int &x, int y) { x < y && (x = y); }

vector<int> g[MAXN];

int d[MAXN], fa[MAXN], sz[MAXN], son[MAXN];

void hld_init(int u, int f = 0) {
	d[u] = d[f] + 1, fa[u] = f, sz[u] = 1;
	for (int v : g[u]) {
		if (v == f) continue; hld_init(v, u), sz[u] += sz[v];
		if (sz[son[u]] < sz[v]) son[u] = v; 
	}
}

int top[MAXN], dfn[MAXN], rev[MAXN], id;

void hld_build(int u, int t) {
	top[u] = t, rev[dfn[u] = ++id] = u; if (son[u]) hld_build(son[u], t);
	for (int v : g[u]) if (v != fa[u] && v != son[u]) hld_build(v, v);
}

set<int> pos[MAXN];

inline 
int find(int u) {
	for (int pre = 0; u; ) {
		if (!pos[top[u]].empty() && *pos[top[u]].begin() <= dfn[u]) {
			int v = *--pos[top[u]].upper_bound(dfn[u]);
			return v == dfn[u] ? pre : rev[v + 1];
		}
		pre = top[u], u = fa[pre];
	}
	return 1;
}

int n, w[MAXN << 2], c[MAXN << 2], tag[MAXN << 2], val[MAXN << 2];

inline void upd_add(int p, int x) { w[p] += x, tag[p] += x; }
inline void upd_max(int p, int x) { chkmax(val[p], x); }

inline 
void pushup(int p) {
	w[p] = min(w[p << 1], w[p << 1 | 1]), c[p] = 0;
	if (w[p] == w[p << 1]) c[p] += c[p << 1];
	if (w[p] == w[p << 1 | 1]) c[p] += c[p << 1 | 1];
}

inline 
void pushdown(int p) {
	if (tag[p]) {
		upd_add(p << 1, tag[p]);
		upd_add(p << 1 | 1, tag[p]);
		tag[p] = 0;
	}
	if (val[p]) {
		if (w[p] == w[p << 1]) upd_max(p << 1, val[p]);
		if (w[p] == w[p << 1 | 1]) upd_max(p << 1 | 1, val[p]);
		val[p] = 0;
	}
}

void add(int ql, int qr, int x, int l = 1, int r = n, int p = 1) {
	if (ql <= l && r <= qr) return upd_add(p, x);
	int mid = l + r >> 1; pushdown(p);
	if (ql <= mid) add(ql, qr, x, l, mid, p << 1);
	if (qr > mid) add(ql, qr, x, mid + 1, r, p << 1 | 1); pushup(p);
}

void modify(int ql, int qr, int x, int y, int l = 1, int r = n, int p = 1) {
	if (ql <= l && r <= qr) return upd_max(p, y);
	int mid = l + r >> 1; pushdown(p);
	if (ql <= mid && w[p << 1] <= x) modify(ql, qr, x, y, l, mid, p << 1);
	if (qr > mid && w[p << 1 | 1] <= x) modify(ql, qr, x, y, mid + 1, r, p << 1 | 1);
}

pair<int, int> ask(int ql, int qr, int l = 1, int r = n, int p = 1) {
	if (ql <= l && r <= qr) return make_pair(w[p], c[p]);
	int mid = l + r >> 1; pushdown(p);
	if (qr <= mid) return ask(ql, qr, l, mid, p << 1);
	if (ql > mid) return ask(ql, qr, mid + 1, r, p << 1 | 1);
	auto [w1, c1] = ask(ql, qr, l, mid, p << 1);
	auto [w2, c2] = ask(ql, qr, mid + 1, r, p << 1 | 1);
	int w = min(w1, w2), c = 0; w == w1 && (c += c1), w == w2 && (c += c2);
	return make_pair(w, c);
}

inline 
void update(int u) {
	if (!u) return ;
	auto [w, c] = ask(dfn[u], dfn[u] + sz[u] - 1);
	modify(dfn[u], dfn[u] + sz[u] - 1, w, c);
}

int sum[MAXN], col[MAXN];

inline 
void insert(int u) {
	pos[top[u]].insert(dfn[u]), col[u] = 1;
	add(dfn[u], dfn[u] + sz[u] - 1, 1); 
}

inline 
void erase(int u) {
	pos[top[u]].erase(dfn[u]), col[u] = 0;
	add(dfn[u], dfn[u] + sz[u] - 1, -1);
	update(find(u));
}

void build(int l = 1, int r = n, int p = 1) {
	if (l == r) {
		w[p] = sum[rev[l]], c[p] = 1, tag[p] = 0;
		return ;
	}
	int mid = l + r >> 1; pushdown(p);
	build(l, mid, p << 1), build(mid + 1, r, p << 1 | 1), pushup(p);
}

inline 
void init() {
	for (int i = 1; i <= n; i++) pos[i].clear();
	for (int i = 1; i <= n; i++) if (col[i]) pos[top[i]].emplace(dfn[i]);
	for (int i = 1; i <= n; i++) sum[rev[i]] = col[rev[i]] + sum[fa[rev[i]]]; build();
	for (int i = 1; i <= n; i++) if (!col[i] && (!fa[i] || col[fa[i]])) update(i);
}

struct node {
	ll x, y; int u; bool fl;
	node(ll x = 0, ll y = 0, int u = 0, bool fl = 0) : x(x), y(y), u(u), fl(fl) {}
	bool operator < (const node &rhs) const {
		lll w1 = (lll)y * rhs.x, w2 = (lll)x * rhs.y;
		return w1 == w2 ? fl > rhs.fl : w1 < w2;
	}
};

inline int sgn(ll x) { return (x > 0) - (x < 0); }

int ans[MAXN];

void collect(int l = 1, int r = n, int p = 1) {
	if (l == r) return ans[rev[l]] = val[p], void();
	int mid = l + r >> 1; pushdown(p);
	collect(l, mid, p << 1), collect(mid + 1, r, p << 1 | 1);
}

int A[MAXN], B[MAXN], C[MAXN];

int main() {
	scanf("%d", &n);
	for (int i = 1, u, v; i < n; i++) {
		scanf("%d%d", &u, &v);
		g[u].emplace_back(v), g[v].emplace_back(u);
	}
	for (int i = 1; i <= n; i++) scanf("%d%d%d", &A[i], &B[i], &C[i]);
	hld_init(1), hld_build(1, 1);
	bool exist = 0; 
	for (int j = 1; j <= n; j++) {
		if (!A[j] && !B[j]) continue; exist = 1;
		vector<node> tmp; tmp.reserve(n);
		for (int i = 1; i <= n; i++) {
			if (!A[i] && !B[i]) { col[i] = C[i] < 0; continue; }
			ll x, y, k, v;
			if (B[j]) {
				x = (ll)A[i] * B[j] - (ll)B[i] * A[j];
				y = (ll)B[i] * C[j] - (ll)C[i] * B[j];
				k = x * sgn(B[j]);
				v = ((ll)C[i] * B[j] - (ll)B[i] * C[j]) * sgn(B[j]);
			} else {
				x = (ll)B[i] * A[j] - (ll)A[i] * B[j];
				y = (ll)A[i] * C[j] - (ll)C[i] * A[j];
				k = x * sgn(A[j]);
				v = ((ll)C[i] * A[j] - (ll)A[i] * C[j]) * sgn(A[j]);
			}
			if (!x) col[i] = v < 0;
			else {
				if (x < 0) x = -x, y = -y;
				tmp.emplace_back(x, y, i, col[i] = k > 0);
			}
		}
		init(), sort(tmp.begin(), tmp.end());
		for (auto [x, y, u, fl] : tmp) (fl ? erase : insert)(u);
	}
	if (!exist) { for (int i = 1; i <= n; i++) col[i] = C[i] < 0; init(); }
	collect();
	for (int i = 1; i <= n; i++) printf("%d\n", ans[i]);
}
```
