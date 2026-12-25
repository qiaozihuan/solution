抛开禁止经过的点， 我们求出 $dp_{u, t}$ 表示 $1 \rightarrow u$ 余数是 $t$ 的路径的价值的最大值，$rdp_{u, t}$ 表示 $u \leftarrow n$ 余数是 $t$ 的路径的价值的最大值。$f_{u, t}$ 表示 $1 \rightarrow u$ 余数是 $t$ 的路径最大价值的方案数，$rf_{u, t}$ 表示 $u \leftarrow n$ 余数是 $t$ 的路径最大价值方案数。可以拓扑排序求出。

在对原图拓扑排序中求出 $u$ 的拓扑序为 $dfn_u$。钦定 $dfn_1 < dfn_n$，不然就全部无解了。路径上的点的拓扑序一定是递增的。一条不经过 $x$ 点的路径需满足以下两个条件之一。

- $x < dfn_1$ 或 $x > dfn_n$。
- 存在路径经过的一边 $u \rightarrow v$，使得 $dfn_u < dfn_x < dfn_v$。

这样就可以把不经过某一个点转化为经过一些特定的边。对于每一条边 $u \rightarrow v$，枚举 $1 \rightarrow u$ 的路径的余数 $x$，$v \leftarrow n$ 的余数即为 $y \equiv t - x  \mod k$。计算出 $dp_{u, x} + rdp_{v, y}$ 的最大值，并将等于最大值的 $x$ 的 $f_{u, x} \times rf_{v, y}$ 相加。拿一个线段树在区间 $[dfn_u + 1, dfn_v - 1]$ 上进行操作。最后只需访问一个点在线段树上的叶节点即可。

::::success[代码]
```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
const ll mod = 1e9 + 7, inf = 0x3f3f3f3f3f3f3f3f;
const int N = 1e5 + 7, M = 107;
void comp(pair<ll, ll> &p1, pair<ll, ll> p2) {
	if(p1.first < p2.first) p1 = p2;
	else if(p1.first == p2.first) 
		(p1.second += p2.second) %= mod;
}
pair<ll, ll> ans[N];
int T, n, m, deg[N][2], dfn[N], m1, w[N], val;
ll dp[N][M][2], f[N][M][2], c[N];
struct node {
	pair<ll, ll> lasy;
}tr[N << 2];
void pushdown(int p) {
	comp(tr[p << 1].lasy, tr[p].lasy);
	comp(tr[p << 1 | 1].lasy, tr[p].lasy);
	tr[p].lasy = {-inf, 0};
}
void build(int p, int l, int r) {
	tr[p].lasy = {-inf, 0};
	if(l == r) return ;
	int mid = l + r >> 1;
	build(p << 1, l, mid), build(p << 1 | 1, mid + 1, r);
}
void update(int p, int l, int r, int lq, int rq, pair<ll, ll> upd) {
	if(lq <= l && rq >= r) {
		comp(tr[p].lasy, upd);
		return ;
	}
	pushdown(p);
	int mid = l + r >> 1;
	if(lq <= mid) update(p << 1, l, mid, lq, rq, upd);
	if(rq > mid) update(p << 1 | 1, mid + 1, r, lq, rq, upd);
}
void getans(int p, int l, int r) {
	if(l == r) {
		ans[l] = tr[p].lasy;
		return ;
	}
	pushdown(p);
	int mid = l + r >> 1;
	getans(p << 1, l, mid), getans(p << 1 | 1, mid + 1, r);
}
vector<int> g[N][2];
queue<int> q;
void topsort(int k) {
	for(int i = 1; i <= n; i ++) {
		if(!deg[i][k]) q.push(i);
		for(int j = 0; j < m1; j ++) 
			dp[i][j][k] = -inf, f[i][j][k] = 0;
	}
	int s = k ? n : 1, cnt = 0;
	dp[s][w[s] % m1][k] = 0, f[s][w[s] % m1][k] = 1;
	while(!q.empty()) {
		int u = q.front(); q.pop();
		dfn[u] = ++ cnt;
		for(int i = 0; i < m1; i ++) {
			dp[u][i][k] += c[u];
			for(auto v : g[u][k]) {
				int x = (i + w[v]) % m1;
				if(dp[v][x][k] < dp[u][i][k]) {
					dp[v][x][k] = dp[u][i][k];
					f[v][x][k] = f[u][i][k];
				} else if(dp[v][x][k] == dp[u][i][k]) 
					(f[v][x][k] += f[u][i][k]) %= mod;
			}
		}
		for(auto v : g[u][k]) 
			if(!-- deg[v][k]) q.push(v);
	}
}
int main() {
	ios :: sync_with_stdio(false);
	cin.tie(0), cout.tie(0);
	cin >> T;
	while(T --) {
		for(int i = 1; i <= n; i ++) {
			g[i][0].clear(), g[i][1].clear();
			deg[i][0] = deg[i][0] = 0;
		}
		cin >> n >> m;
		for(int i = 1; i <= n; i ++) cin >> w[i] >> c[i];
		for(int i = 1; i <= m; i ++) {
			int u, v; cin >> u >> v;
			g[u][0].push_back(v), deg[v][0] ++;
			g[v][1].push_back(u), deg[u][1] ++;
		}
		cin >> m1 >> val;
		topsort(1), topsort(0);
		build(1, 1, n);
		for(int u = 1; u <= n; u ++)
			for(auto v : g[u][0])  {
				if(dfn[u] + 1 > dfn[v] - 1) continue;
				pair<ll, ll> tmp = {-inf, 0};
				for(int i = 0; i < m1; i ++) {
					int j = (val - i + m1) % m1; 
					comp(tmp, {dp[u][i][0] + dp[v][j][1], f[u][i][0] * f[v][j][1] % mod});
				}
				update(1, 1, n, dfn[u] + 1, dfn[v] - 1, tmp);
			}
		if(dfn[1] > 1) update(1, 1, n, 1, dfn[1] - 1, {dp[n][val][0], f[n][val][0]});
		if(dfn[n] < n) update(1, 1, n, dfn[n] + 1, n, {dp[n][val][0], f[n][val][0]});
		getans(1, 1, n);
		for(int u = 1; u <= n; u ++) {
			if(ans[dfn[u]].first > 0) cout << ans[dfn[u]].first << ' ' << ans[dfn[u]].second;
			else cout << -1;
			cout << '\n';
		}
	}
	return 0;
}
```
::::
