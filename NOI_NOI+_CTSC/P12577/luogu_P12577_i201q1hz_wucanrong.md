# Solution

看到答案和路径有关想到树剖。

接下来考虑对于一个路径上的点 $i$ 要满足什么条件才能作为答案。

如果 $i$ 在 $u$ 到 $\operatorname{lca}(u, v)$ 的路径上，那么它需要满足：$a_i \neq b$ 且 $dis_u-dis_i+T\ge t_i$。

如果 $i$ 在 $v$ 到 $\operatorname{lca}(u, v)$ 的路径上，那么它需要满足：$a_i \neq b$ 且 $dis_u + dis_v - 2 \times dis_{\operatorname{lca}(u, v)} + T \ge t_i$。

然后我们可以把 $a_i \neq b$ 转化为 $a_i < b$ 或者  $a_i > b$，以及 $dis_i + t_i \le dis_u + T$。

接着就可以用类似离线二维数点的方法，离线 $a_i < b$ 和 $a_i > b$，然后用线段树维护 $dis_i + t_i$ 的最小值，用线段树二分 $\log n$ 求出答案。

第二种情况也是如此（具体细节见代码）。

每一个询问分成的区间是 $\log n$ 级别的，总的时间复杂度为 $O(n\log^2n)$（常数巨大）。

# Code

```cpp
#include <bits/stdc++.h>
using namespace std;
#define ll long long
#define pb push_back
#define For(i, l, r) for (int i = l; i <= r; i++)
#define Rep(i, r, l) for (int i = r; i >= l; i--)
#define ls u << 1
#define rs u << 1 | 1
const int N = 1e5 + 10;
const ll INF = 1e18;

int n, m;
int a[N], dep[N], sz[N], dfn[N], idx, top[N], fa[N], son[N], to[N];
ll dis[N], t[N];
vector<pair<int,int>> e[N];

// 查询片段：id-原询问编号, o=0向上段/1向下段, l,r-区间dfn, val-时间限制
struct Q {
	int id, o, l, r;
	ll val;
};
vector<Q> que[2][N];   // que[0]: 颜色a_i < b, que[1]: 颜色a_i > b
vector<int> col[N];     // col[c] 存储颜色c的所有节点

// 线段树维护区间最小值：min1 = t[u]+dis[u]（用于向上段）, min2 = t[u]-dis[u]（用于向下段）
struct Node {
	int l, r;
	ll min1, min2;
} tr[N << 2];

void pushup(int u) {
	tr[u].min1 = min(tr[ls].min1, tr[rs].min1);
	tr[u].min2 = min(tr[ls].min2, tr[rs].min2);
}
void build(int u, int l, int r) {
	tr[u].l = l, tr[u].r = r;
	tr[u].min1 = tr[u].min2 = INF;
	if (l == r) return;
	int mid = (l + r) >> 1;
	build(ls, l, mid);
	build(rs, mid + 1, r);
}
void update1(int u, int pos, ll val) { // 更新min1
	if (tr[u].l == tr[u].r) {tr[u].min1 = val; return;}
	int mid = (tr[u].l + tr[u].r) >> 1;
	if (pos <= mid) update1(ls, pos, val);
	else update1(rs, pos, val);
	pushup(u);
}
void update2(int u, int pos, ll val) { // 更新min2
	if (tr[u].l == tr[u].r) {tr[u].min2 = val; return;}
	int mid = (tr[u].l + tr[u].r) >> 1;
	if (pos <= mid) update2(ls, pos, val);
	else update2(rs, pos, val);
	pushup(u);
}

// 线段树上二分
// query1: 在区间[l,r]内找最左（dfn最小）满足 min1 <= val 的点
int query1(int u, int l, int r, ll val) {
	if (tr[u].r < l || tr[u].l > r || tr[u].min1 > val) return -1;
	if (tr[u].l == tr[u].r) return tr[u].l;
	int mid = (tr[u].l + tr[u].r) >> 1;
	if (l <= mid) {
		int res = query1(ls, l, r, val);
		if (res != -1) return res;
	}
	if (r > mid) return query1(rs, l, r, val);
	return -1;
}
// query3: 在区间[l,r]内找最右（dfn最大）满足 min1 <= val 的点
int query3(int u, int l, int r, ll val) {
	if (tr[u].r < l || tr[u].l > r || tr[u].min1 > val) return -1;
	if (tr[u].l == tr[u].r) return tr[u].l;
	int mid = (tr[u].l + tr[u].r) >> 1;
	if (r > mid) {
		int res = query3(rs, l, r, val);
		if (res != -1) return res;
	}
	if (l <= mid) return query3(ls, l, r, val);
	return -1;
}
// query2: 区间内最左满足 min2 <= val
int query2(int u, int l, int r, ll val) {
	if (tr[u].r < l || tr[u].l > r || tr[u].min2 > val) return -1;
	if (tr[u].l == tr[u].r) return tr[u].l;
	int mid = (tr[u].l + tr[u].r) >> 1;
	if (l <= mid) {
		int res = query2(ls, l, r, val);
		if (res != -1) return res;
	}
	if (r > mid) return query2(rs, l, r, val);
	return -1;
}
// query4: 区间内最右满足 min2 <= val
int query4(int u, int l, int r, ll val) {
	if (tr[u].r < l || tr[u].l > r || tr[u].min2 > val) return -1;
	if (tr[u].l == tr[u].r) return tr[u].l;
	int mid = (tr[u].l + tr[u].r) >> 1;
	if (r > mid) {
		int res = query4(rs, l, r, val);
		if (res != -1) return res;
	}
	if (l <= mid) return query4(ls, l, r, val);
	return -1;
}

// 树链剖分预处理
void dfs1(int u) {
	sz[u] = 1, son[u] = 0;
	for (auto [v, w] : e[u]) {
		fa[v] = u; dep[v] = dep[u] + 1; dis[v] = dis[u] + w;
		dfs1(v);
		if (!son[u] || sz[son[u]] < sz[v]) son[u] = v;
		sz[u] += sz[v];
	}
}
void dfs2(int u, int topu) {
	top[u] = topu, dfn[u] = ++idx, to[idx] = u;
	if (!son[u]) return;
	dfs2(son[u], topu);
	for (auto [v, w] : e[u])
		if (v != son[u]) dfs2(v, v);
}

// 将原询问的路径拆成 O(log n) 个区间，按方向存入que
void init(int id, int u, int v, int b, ll T) {
	// 先求lca
	int x = u, y = v;
	while (top[x] != top[y]) {
		if (dep[top[x]] < dep[top[y]]) swap(x, y);
		x = fa[top[x]];
	}
	if (dep[x] > dep[y]) swap(x, y);
	int lca = x;
	
	// 向上段：u -> lca（包含lca），此时要求 min1 = t[node]+dis[node] <= T+dis[u]
	ll t1 = T + dis[u];
	int cur = u;
	while (top[cur] != top[lca]) {
		if (b > 1) que[0][b - 1].pb({id, 0, dfn[top[cur]], dfn[cur], t1});
		if (b < n) que[1][b + 1].pb({id, 0, dfn[top[cur]], dfn[cur], t1});
		cur = fa[top[cur]];
	}
	if (b > 1) que[0][b - 1].pb({id, 0, dfn[lca], dfn[cur], t1});
	if (b < n) que[1][b + 1].pb({id, 0, dfn[lca], dfn[cur], t1});
	
	// 向下段：lca -> v（包含lca），要求 min2 = t[node]-dis[node] <= T+dis[u]-2*dis[lca]
	ll t2 = T + dis[u] - 2ll * dis[lca];
	cur = v;
	while (top[cur] != top[lca]) {
		if (b > 1) que[0][b - 1].pb({id, 1, dfn[top[cur]], dfn[cur], t2});
		if (b < n) que[1][b + 1].pb({id, 1, dfn[top[cur]], dfn[cur], t2});
		cur = fa[top[cur]];
	}
	if (b > 1) que[0][b - 1].pb({id, 1, dfn[lca], dfn[cur], t2});
	if (b < n) que[1][b + 1].pb({id, 1, dfn[lca], dfn[cur], t2});
}

int ans[2][N]; // ans[0]存向上段答案的dfs序，ans[1]存向下段答案的dfs序

int main() {
	cin.tie(0)->sync_with_stdio(0);
	cin >> n;
	For(i, 2, n) {
		int p, d; cin >> p >> d;
		e[p].push_back({i, d});
	}
	For(i, 1, n) cin >> a[i], col[a[i]].push_back(i);
	For(i, 1, n) cin >> t[i];
	
	dfs1(1), dfs2(1, 1);
	
	cin >> m;
	for (int i = 1; i <= m; ++i) {
		int u, v, b, T; cin >> u >> v >> b >> T;
		init(i, u, v, b, T);
	}
	
	// 第一遍：处理 a_i < b 的情况（即颜色在 [1, b-1] 内）
	build(1, 1, n);
	For(i, 1, n) { // 按颜色从小到大加入节点
		for (int node : col[i]) {
			update1(1, dfn[node], t[node] + dis[node]);
			update2(1, dfn[node], t[node] - dis[node]);
		}
		// 处理所有询问中 b 为 i+1 的片段（即颜色< b）
		for (auto [id, o, l, r, val] : que[0][i]) {
			if (o == 1) { // 向下段：找区间内最左（深度最小）满足条件的点，更新ans[1]
				int ret = query2(1, l, r, val);
				if (ret != -1)
					if (ans[1][id] == 0 || dep[to[ret]] < dep[to[ans[1][id]]]) ans[1][id] = ret;
			} else { // 向上段：找区间内最右（深度最大）满足条件的点，更新ans[0]
				int ret = query3(1, l, r, val);
				if (ret != -1)
					if (ans[0][id] == 0 || dep[to[ret]] > dep[to[ans[0][id]]]) ans[0][id] = ret;
			}
		}
	}
	
	// 第二遍：处理 a_i > b 的情况（颜色在 [b+1, n] 内）
	build(1, 1, n);
	Rep(i, n, 1) { // 从大到小加入节点
		for (int node : col[i]) {
			update1(1, dfn[node], t[node] + dis[node]);
			update2(1, dfn[node], t[node] - dis[node]);
		}
		for (auto [id, o, l, r, val] : que[1][i]) {
			if (o == 1) { // 向下段
				int ret = query2(1, l, r, val);
				if (ret != -1)
					if (ans[1][id] == 0 || dep[to[ret]] < dep[to[ans[1][id]]]) ans[1][id] = ret;
			} else { // 向上段
				int ret = query3(1, l, r, val);
				if (ret != -1)
					if (ans[0][id] == 0 || dep[to[ret]] > dep[to[ans[0][id]]]) ans[0][id] = ret;
			}
		}
	}
	
	// 输出：优先输出向上段的答案（更靠近起点），否则向下段，不然就输出-1
	For(i, 1, m) {
		if (ans[0][i]) cout << to[ans[0][i]] << "\n";
		else if (ans[1][i]) cout << to[ans[1][i]] << "\n";
		else cout << -1 << "\n";
	}
	return 0;
}
```
