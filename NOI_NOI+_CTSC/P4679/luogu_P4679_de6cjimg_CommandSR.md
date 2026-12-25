## 题意

[link](https://www.luogu.com.cn/problem/P4679)

## 题解

将 $A$，$B$ 房间表示为 $0$ 和 $1$。

树剖，线段树维护：

1. $lmx_{i,0/1}$ 表示从 $i$ 号节点的 $l$ 的 $0/1$ 房间向 $r$ 移动最多经过的冰块数，不一定要到达 $r$。
2. $rmx_{i,0/1}$ 表示从 $i$ 号节点的 $r$ 的 $0/1$ 房间向 $l$ 移动最多经过的冰块数，不一定要到达 $l$。
3. $dis_{i,0/1,0/1}$ 表示从 $i$ 号节点的 $l$ 的 $0/1$ 房间出发到 $r$ 的 $0/1$ 房间最多经过的冰块数，一定要到达 $r$。到达不了就是负无穷。

合并信息：

```
friend Node operator + (Node u, Node v) {
  if (u.empty()) return v;
  if (v.empty()) return u;
  Node w;
  F(i, 0, 1) F(j, 0, 1) {
    w.lmx[i] = max(w.lmx[i], max(u.lmx[i], u.dis[i][j] + v.lmx[j]));
    w.rmx[i] = max(w.rmx[i], max(v.rmx[i], v.dis[j][i] + u.rmx[j]));
    w.dis[i][j] = -inf;
    F(k, 0, 1) w.dis[i][j] = max(w.dis[i][j], u.dis[i][k] + v.dis[k][j]);
  }
  return w;
}
```

需要单点修改，区间信息合并。

在树链上合并的时候要注意合并的方向，并且注意因为是从下往上跳的，最后的左链需要反转一下信息，即 $l$ 的和 $r$ 的信息交换。

剩下的都是板子。

## Code

```cpp
#include <bits/stdc++.h>
#define db double
#define ll long long
#define pc putchar
#define gc getchar
#define sz(x) ((int)x.size())
#define F(i, a, b) for (int i = (a); i <= (b); ++i)
#define D(i, a, b) for (int i = (a); i >= (b); --i)
#define TM cerr<<fabs(&Med-&Mbe)/1048576.0<<"MB "<<1.0*clock()/CLOCKS_PER_SEC*1000<<"ms\n"
using namespace std;
inline ll rd() {
	ll x = 0; bool f = 1; char ch = gc();
	while (ch < '0' || ch > '9') { if (ch == '-') f = 0; ch = gc(); }
	while (ch >= '0' && ch <= '9') x = (x << 1) + (x << 3) + (ch ^ 48), ch = gc();
	return (f ? x : (-x));
}
inline void wr(ll x) {
	if (x < 0) pc('-'), x = -x;
	if (x > 9) wr(x / 10);
	pc(x % 10 + '0');
}
const int N = 5e4 + 5, inf = 1e9;
int n, m;
vector<int> G[N];
int siz[N], dep[N], fa[N], top[N], wc[N], dfn[N], dfc;
void DFS1(int u, int p) {
	siz[u] = 1, fa[u] = p, dep[u] = dep[p] + 1;
	for (int v : G[u]) {
		if (v == p) continue;
		DFS1(v, u);
		siz[u] += siz[v];
		if (siz[v] > siz[wc[u]]) wc[u] = v;
	}
}
void DFS2(int u, int tp) {
	dfn[u] = ++dfc, top[u] = tp;
	if (!wc[u]) return;
	DFS2(wc[u], tp);
	for (int v : G[u]) {
		if (v == fa[u] || v == wc[u]) continue;
		DFS2(v, v);
	}
}
#define lc(x) (x<<1)
#define rc(x) (x<<1|1)
struct Node {
	int lmx[3], rmx[3], dis[3][3];
	Node() {
		lmx[0] = lmx[1] = rmx[0] = rmx[1] = dis[0][0] = dis[0][1] = dis[1][0] = dis[1][1] = 0;
	}
	bool empty() {
		return (!lmx[0] && !lmx[1] && !rmx[0] && !rmx[1] && !dis[0][0] && !dis[0][1] && !dis[1][0] && !dis[1][1]);
	}
	friend Node operator + (Node u, Node v) {
		if (u.empty()) return v;
		if (v.empty()) return u;
		Node w;
		F(i, 0, 1) F(j, 0, 1) {
			w.lmx[i] = max(w.lmx[i], max(u.lmx[i], u.dis[i][j] + v.lmx[j]));
			w.rmx[i] = max(w.rmx[i], max(v.rmx[i], v.dis[j][i] + u.rmx[j]));
			w.dis[i][j] = -inf;
			F(k, 0, 1) w.dis[i][j] = max(w.dis[i][j], u.dis[i][k] + v.dis[k][j]);
		}
		return w;
	}
} seg[N<<2];
void Pushup(int rt) {
	seg[rt] = seg[lc(rt)] + seg[rc(rt)];
}
void Update(int rt, int l, int r, int pos, int v1, int v2) {
	if (l == r) {
		if (v1 && v2) seg[rt].lmx[0] = seg[rt].lmx[1] = seg[rt].rmx[0] = seg[rt].rmx[1] = seg[rt].dis[0][1] = seg[rt].dis[1][0] = 2, seg[rt].dis[1][1] = seg[rt].dis[0][0] = 1;
		else if (v1 && !v2) seg[rt].lmx[0] = seg[rt].rmx[0] = seg[rt].dis[0][0] = 1, seg[rt].lmx[1] = seg[rt].rmx[1] = 0, seg[rt].dis[1][0] = seg[rt].dis[0][1] = seg[rt].dis[1][1] = -inf;
		else if (!v1 && v2) seg[rt].lmx[1] = seg[rt].rmx[1] = seg[rt].dis[1][1] = 1, seg[rt].lmx[0] = seg[rt].rmx[0] = 0, seg[rt].dis[1][0] = seg[rt].dis[0][1] = seg[rt].dis[0][0] = -inf;
		else seg[rt].lmx[0] = seg[rt].rmx[0] = seg[rt].lmx[1] = seg[rt].rmx[1] = 0, seg[rt].dis[0][0] = seg[rt].dis[1][0] = seg[rt].dis[0][1] = seg[rt].dis[1][1] = -inf;
		return;
	}
	int mid = (l + r) >> 1;
	if (pos <= mid) Update(lc(rt), l, mid, pos, v1, v2);
	else Update(rc(rt), mid + 1, r, pos, v1, v2);
	Pushup(rt);
}
Node Query(int rt, int l, int r, int L, int R) {
	if (l >= L && r <= R) return seg[rt];
	int mid = (l + r) >> 1;
	Node res;
	if (L <= mid) res = res + Query(lc(rt), l, mid, L, R);
	if (R > mid) res = res + Query(rc(rt), mid + 1, r, L, R);
	return res;
}
int Solve(int x, int y) {
	Node ra, rb; // x->y, y->x
	while (top[x] != top[y]) {
		if (dep[top[x]] > dep[top[y]]) {
			ra = Query(1, 1, n, dfn[top[x]], dfn[x]) + ra;
			x = fa[top[x]];
		} else {
			rb = Query(1, 1, n, dfn[top[y]], dfn[y]) + rb;
			y = fa[top[y]];
		}
	}
	if (dfn[x] > dfn[y]) ra = Query(1, 1, n, dfn[y], dfn[x]) + ra;
	else rb = Query(1, 1, n, dfn[x], dfn[y]) + rb;
	swap(ra.lmx[0], ra.rmx[0]), swap(ra.lmx[1], ra.rmx[1]), swap(ra.dis[0][1], ra.dis[1][0]);
	ra = ra + rb;
	return max(ra.lmx[0], ra.lmx[1]);
}
int main() {
	ios::sync_with_stdio(0); cin.tie(0); cout.tie(0);
	cin >> n >> m;
	F(i, 1, n-1) {
		int u, v; cin >> u >> v;
		G[u].push_back(v), G[v].push_back(u);
	}
	DFS1(1, 0), DFS2(1, 1);
	F(i, 1, n) {
		char ch[2]; cin >> ch[0] >> ch[1];
		Update(1, 1, n, dfn[i], (ch[0] == '.'), (ch[1] == '.'));
	}
	F(_, 1, m) {
		char op; cin >> op;
		if (op == 'C') {
			int p; char ch[2]; cin >> p >> ch[0] >> ch[1];
			Update(1, 1, n, dfn[p], (ch[0] == '.'), (ch[1] == '.'));
		} else {
			int x, y; cin >> x >> y;
			cout << Solve(x, y) << '\n';
		}
	}
	return 0;
}
```
