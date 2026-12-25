数据范围看错导致写的 gen 也是错了和 sol 拍 inf 组拍不出来，虚空调试 4h。

更明确一下此处中位数的定义，一个可重集 $S$ 的中位数，是满足小于 $x$ 的数的个数不超过集合大小的一半的最大的 $x$，形式化地，$x$ 是满足 $\sum_{a\in S} [a\ge x] - \sum_{a\in S}[a < x] \ge 0$ 的最大的 $x$，换句话说，把集合内 $\ge x$ 的数标为 $1$，否则标为 $-1$，那么 $x$ 大于等于中位数当且仅当此时集合内标记的总和非负。

考虑静态。询问即为给定 $(u,v)$，求出把路径 $(u,v)$ 完全包含的所有路径的中位数的 $\max$。观察中位数的定义发现是满足某个条件的最大值，于是二分中位数。存在一条合法路径中位数大于等于当前二分中点 $m$ 的充要条件是其 $\ge m$ 的个数减去 $< m$ 的个数非负，故考虑最大化把路径 $(u,v)$ 完全包含的路径中 $\ge m$ 的数的个数减去 $< m$ 的数的个数。考虑用主席树维护，在编号为 $r$ 的树中把权值大于等于 $r$ 的点标记为 $1$，其余标为 $-1$。由于题目保证 $u,v$ 不是祖先后代关系，所以完全包含路径 $(u,v)$ 的路径 $(a,b)$ 两端点恰好一侧在 $u$ 子树内一侧在 $v$ 子树内，最大化路径 $(a,b)$ 权值之和，由于路径 $(u,v)$ 权值已经确定，相当于最大化 $a,b$ 到根路径长度，于是用主席树维护每个点到根路径长度，支持区间 $\max$，一个点权值变化相当于树上区间加法，标记永久化即可。单次查询时间复杂度 $O(\log^2 n)$。

动态的方式很 trivial，发现点权只会 $\operatorname{xor} 1$，对于一个权值为 $u$ 的点，会发现他对编号不等于 $u$ 或 $u \operatorname{xor} 1$ 的点毫无贡献，所以每次在这两棵树上区间加法即可。时间复杂度 $O(\log n)$。

然后做完了。 

```cpp
#include <bits/stdc++.h>
#define uint unsigned int
#define ull unsigned long long
#define LL long long
using namespace std;
const int N = 2e5 + 10;
int n, Q, A[N], m; 
vector<int> vec[N], G[N];

int dfn[N], R[N], depth[N], inv[N], dfncnt, fa[20][N], lg2[N];

void DFS(int u, int f) {
	inv[dfn[u] = R[u] = ++ dfncnt] = u; depth[u] = depth[f] + 1; fa[0][u] = f;
	for (int v : G[u]) if (v != f) DFS(v, u), R[u] = R[v];
}

int ptot, tr[N * 60], ls[N * 60], rs[N * 60], tag[N * 60], rt[N];
void build(int& p, int l, int r) {
	p = ++ ptot;
	if (l == r) { tr[p] = depth[inv[l]]; return ; }
	int mid = (l + r) >> 1; build(ls[p], l, mid); build(rs[p], mid + 1, r);
	tr[p] = max(tr[ls[p]], tr[rs[p]]); return ;
}
int update(int p, int l, int r, int x, int y, int k) {
	if (x > r || y < l) return p;
	++ ptot; tr[ptot] = tr[p], tag[ptot] = tag[p], ls[ptot] = ls[p], rs[ptot] = rs[p]; p = ptot;
	if (x <= l && y >= r) { tr[p] += k, tag[p] += k; return p; }
	int mid = (l + r) >> 1; 
	ls[p] = update(ls[p], l, mid, x, y, k), rs[p] = update(rs[p], mid + 1, r, x, y, k);
	tr[p] = max(tr[ls[p]], tr[rs[p]]) + tag[p]; return p;
}
int query(int p, int l, int r, int x, int y) {
	if (x > r || y < l) return -1e9;
	if (x <= l && y >= r) return tr[p];
	int mid = (l + r) >> 1;
	return max(query(ls[p], l, mid, x, y), query(rs[p], mid + 1, r, x, y)) + tag[p];
}

int LCA(int u, int v) {
	if (depth[u] < depth[v]) swap(u, v);
	while (depth[u] > depth[v]) u = fa[lg2[depth[u] - depth[v]]][u];
	if (u == v) return u;
	for (int i = lg2[depth[u]]; i >= 0; i --) 
		if (fa[i][u] != fa[i][v]) u = fa[i][u], v = fa[i][v];
	return fa[0][u];
}

bool check(int u, int v, int p, int k) {
	int sp = query(rt[k], 1, n, dfn[p], dfn[p]), 
		sf = (p == 1 ? 0 : query(rt[k], 1, n, dfn[fa[0][p]], dfn[fa[0][p]]));
	return query(rt[k], 1, n, dfn[u], R[u]) + query(rt[k], 1, n, dfn[v], R[v]) - sp - sf >= 0;
}

int main() {
	freopen(".in", "r", stdin); freopen(".out", "w", stdout);
	ios :: sync_with_stdio(0); cin.tie(0); cout.tie(0);
	cin >> n >> Q; m = 1e5 + 5;
	for (int i = 1; i <= n; i ++) cin >> A[i], vec[A[i]].push_back(i);
	for (int i = 1, u, v; i < n; i ++) {
		cin >> u >> v, G[u].push_back(v), G[v].push_back(u);
	} DFS(1, 0);
	for (int i = 2; i <= n; i ++) lg2[i] = lg2[i >> 1] + 1;
	for (int k = 1; k < 19; k ++) for (int i = 1; i <= n; i ++) fa[k][i] = fa[k - 1][fa[k - 1][i]];
	build(rt[0], 1, n);
	for (int i = 1; i <= m; i ++) {	
		rt[i] = rt[i - 1]; 
		for (int u : vec[i - 1]) rt[i] = update(rt[i], 1, n, dfn[u], R[u], -2);
	}
	int opt, u, v;
	while (Q --) {
		cin >> opt >> u;
		if (opt == 1) {
			if (A[u] & 1) {
				rt[A[u]] = update(rt[A[u]], 1, n, dfn[u], R[u], -2);
			} else {
				rt[A[u] ^ 1] = update(rt[A[u] ^ 1], 1, n, dfn[u], R[u], 2);
			} A[u] ^= 1;
		} else {
			cin >> v; int p = LCA(u, v);
			int l = 0, r = m;
			while (l + 1 < r) {
				int mid = (l + r) >> 1;
				if (check(u, v, p, mid)) l = mid;
				else r = mid; 
			} 
			cout << (check(u, v, p, r) ? r : l) << "\n";
		}
	}
	return 0;
}
```
