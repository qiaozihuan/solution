一看到最小值最大，直接二分答案（二分最小速度），check 的时候看一下速度小于 $\text{mid}$ 的提升速度的代价是否不大于 $e$，和提升了速度后速度的最小值是否不小于 $\text{mid}$。对于第一个要求，用主席树维护所有点到根路径上每个速度提升的代价；对于第二个要求，在维护 lca 的 st 表的时候，顺便维护一个 $s_i$ 最小值的 st 表，每次二分的上界取路径上 $s_i$ 的最小值即可。

注意值域太大要离散化，离散化的时候要往里面手动加一个 $0$，不然就会获得 $0$ 分的好成绩。

```cpp
#include <bits/stdc++.h>
#define int long long
const int N = 1e5 + 3, V = 2e5 + 3, S = 2e6 + 3, L = 20, inf = 1e9;
struct Persistent_Segment_Tree {
	int rt[N];
	int siz, cnt, sum[S], ls[S], rs[S];
	Persistent_Segment_Tree(): siz(0), cnt(0) {}
	void rsz(int s) { siz = s; }
	int cpy(int u) { return sum[++cnt] = sum[u], ls[cnt] = ls[u], rs[cnt] = rs[u], cnt; }
	void mdf(int u, int f, int p, int v) {
		int cur = cpy(rt[f]); rt[u] = cur;
		for (int l = 1, r = siz; l < r; ) {
			sum[cur] += v;
			int mid = (l + r) >> 1;
			if (p <= mid) cur = (ls[cur] = cpy(ls[cur])), r = mid;
			else cur = (rs[cur] = cpy(rs[cur])), l = mid + 1;
		}
		sum[cur] += v;
	}
	int qry(int u, int v, int lc, int p) {
		int cu = rt[u], cv = rt[v], cl = rt[lc], res = 0;
		for (int l = 1, r = siz; l < r; ) {
			int mid = (l + r) >> 1;
			if (p <= mid) r = mid, cu = ls[cu], cv = ls[cv], cl = ls[cl];
			else {
				res += sum[ls[cu]] + sum[ls[cv]] - sum[ls[cl]] * 2;
				l = mid + 1, cu = rs[cu], cv = rs[cv], cl = rs[cl];
			}
		}
		return res += sum[cu] + sum[cv] - sum[cl] * 2;
	}
} sgt;
struct Edge {
	int to, v, c, s;
	Edge(int to, int v, int c, int s): to(to), v(v), c(c), s(s) {}
};
int n, q, a[N], b[N], v[N], c[N], s[N];
int vcnt, t[V], dep[N], st[N][L], mn[N][L];
std::vector<Edge> g[N];
void dfs(int u, int fa) {
	dep[u] = dep[fa] + 1;
	for (int i = 1; i < L; i++) {
		st[u][i] = st[st[u][i - 1]][i - 1];
		mn[u][i] = std::min(mn[u][i - 1], mn[st[u][i - 1]][i - 1]);
	}
	for (auto [to, v, c, s] : g[u])
		if (to != fa) {
			st[to][0] = u, mn[to][0] = s, sgt.mdf(to, u, v, c);
			dfs(to, u);
		}
}
std::pair<int, int> lca(int u, int v) {
	int res = inf;
	if (dep[u] < dep[v]) std::swap(u, v);
	for (int i = L - 1; ~i; i--)
		if (dep[st[u][i]] >= dep[v]) res = std::min(res, mn[u][i]), u = st[u][i];
	if (u == v) return { u, res };
	for (int i = L - 1; ~i; i--)
		if (st[u][i] != st[v][i]) res = std::min({ res, mn[u][i], mn[v][i] }), u = st[u][i], v = st[v][i];
	return { st[u][0], std::min({ res, mn[u][0], mn[v][0] }) };
}
signed main() {
	scanf("%lld", &n);
	t[++vcnt] = 0;
	for (int i = 1; i < n; i++) {
		scanf("%lld%lld%lld%lld%lld", &a[i], &b[i], &v[i], &c[i], &s[i]);
		t[++vcnt] = v[i], t[++vcnt] = s[i];
	}
	std::sort(t + 1, t + vcnt + 1), vcnt = std::unique(t + 1, t + vcnt + 1) - t - 1;
	for (int i = 1; i < n; i++) {
		v[i] = std::lower_bound(t + 1, t + vcnt + 1, v[i]) - t;
		s[i] = std::lower_bound(t + 1, t + vcnt + 1, s[i]) - t;
		g[a[i]].emplace_back(b[i], v[i], c[i], s[i]), g[b[i]].emplace_back(a[i], v[i], c[i], s[i]);
	}
	sgt.rsz(vcnt), sgt.mdf(1, 0, 1, 0);
	for (int i = 0; i < L; i++) mn[0][i] = inf;
	dfs(1, 0);
	scanf("%lld", &q);
	while (q--) {
		int a, b, e; scanf("%lld%lld%lld", &a, &b, &e);
		auto [lc, mn] = lca(a, b);
		int l = 1, r = mn, ans;
		while (l <= r) {
			int mid = (l + r) >> 1;
			if (sgt.qry(a, b, lc, mid - 1) <= e) ans = mid, l = mid + 1;
			else r = mid - 1;
		}
		printf("%lld\n", t[ans]);
	}
	return 0;
}
```
