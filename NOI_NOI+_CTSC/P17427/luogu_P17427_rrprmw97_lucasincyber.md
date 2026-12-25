[题目传送门](https://www.luogu.com.cn/problem/P17427)

参考了 @[心灵震荡](https://www.luogu.com.cn/user/649315) 的做法。
## 思路
首先考虑将不能经过的点转化为经过一条边使得这个点不被经过。由于是一张 DAG，考虑先跑拓扑排序。设 $id_i$ 代表 $i$ 的拓扑序。为了方便，可以用一个 trick 使得 $id_1 = 1, id_n = n$。就是在拓扑排序中，每次弹出节点时，如果是 $n$ 且还有其它节点在队列里，就把它推回队尾。

那么我们发现，如果一条边是 $u \to v$，那么 $id_u < id_v$。实际上，对于每一个删除的点 $x$，只要满足 $id_u < id_x < id_v$ 的边 $u \to v$ 就可以通过这一个点。那么考虑在正图、反图上分别跑记忆化搜索，预处理出从 $1$ 到每一个点的最大价值和方案数，以及从每一个点到 $n$ 的最大价值和方案数，这样就可以拼接答案了。

怎么拼接呢？如果对于每一个点，都枚举所有可以穿过它的边，复杂度为 $\mathcal{O}(nm)$。所以考虑将所有边提前枚举一遍，因为点 $x$ 会被边 $u \to v$ 贡献当且仅当 $id_u < id_x < id_v$，所以每一条边 $u \to v$ 的贡献范围就是 $[id_u + 1, id_v - 1]$。可以用线段树维护。

当然，这不是一棵普通的线段树，因为这种线段树需要标记永久化。具体地，将 $[l, r]$ 中每一个数和 $x$ 取最大值，只需要把 $x$ 能够影响的范围存到对应的线段树节点上，而不下传。这样在查询时将其路径上的所有标记取最大值即可。
## 代码
```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;
typedef pair<int, int> pr;

const int N = 1e5 + 5, M = 105, mod = 1e9 + 7;

int T, n, m, k, t;
int w[N], c[N], id[N], bel[N], deg[N], dp[N][M], f[N][M], dp2[N][M], f2[N][M];
bool vis[N];
vector<int> tr[N], g[N];

struct node2
{
	int sum, cnt;
} ans[N];

node2 calc(node2 x, node2 y)
{
	if (x.sum > y.sum) return x;
	if (x.sum < y.sum) return y;
	return (node2){x.sum, (x.cnt + y.cnt) % mod};
}

struct seg_tree
{
	struct node
	{
		int l, r;
		node2 val;
	} tr[4 * N];
	void build(int p, int l, int r)
	{
		tr[p] = {l, r, {(int)-1e16, 0}};
		if (l == r) return;
		int mid = (l + r) >> 1;
		build(p * 2, l, mid);
		build(p * 2 + 1, mid + 1, r);
	}
	void modify(int p, int l, int r, node2 x)
	{
		if (l <= tr[p].l && tr[p].r <= r)
		{
			tr[p].val = calc(tr[p].val, x);
			return;
		}
		int mid = (tr[p].l + tr[p].r) >> 1;
		if (l <= mid) modify(p * 2, l, r, x);
		if (r > mid) modify(p * 2 + 1, l, r, x);
	}
	node2 query(int p, int l, int r, int k, node2 res)
	{
		res = calc(res, tr[p].val);
		if (l == r) return res;
		int mid = (l + r) >> 1;
		if (k <= mid) return query(p * 2, l, mid, k, res);
		return query(p * 2 + 1, mid + 1, r, k, res);
	}
} ST;

void dfs(int u)
{
	if (vis[u]) return;
	vis[u] = 1;
	if (u == n)
	{
		int rem = w[u] % k;
		dp[u][rem] = c[u], f[u][rem] = 1;
		return;
	}
	for (int v : tr[u])
	{
		dfs(v);
		for (int i = 0; i < k; i++)
		{
			int rem = (i + w[u]) % k;
			if (dp[v][i] < 0) continue;
			if (dp[u][rem] < dp[v][i] + c[u])
			{
				dp[u][rem] = dp[v][i] + c[u];
				f[u][rem] = f[v][i];
			}
			else if (dp[u][rem] == dp[v][i] + c[u])
				f[u][rem] = (f[u][rem] + f[v][i]) % mod;
		}
	}
}

void dfs2(int u)
{
	if (vis[u]) return;
	vis[u] = 1;
	if (u == 1)
	{
		int rem = w[u] % k;
		dp2[u][rem] = c[u], f2[u][rem] = 1;
		return;
	}
	for (int v : g[u])
	{
		dfs2(v);
		for (int i = 0; i < k; i++)
		{
			int rem = (i + w[u]) % k;
			if (dp2[v][i] < 0) continue;
			if (dp2[u][rem] < dp2[v][i] + c[u])
			{
				dp2[u][rem] = dp2[v][i] + c[u];
				f2[u][rem] = f2[v][i];
			}
			else if (dp2[u][rem] == dp2[v][i] + c[u])
				f2[u][rem] = (f2[u][rem] + f2[v][i]) % mod;
		}
	}
}

void init()
{
	for (int i = 1; i <= n; i++)
	{
		for (int j = 0; j < 100; j++)
		{
			dp[i][j] = dp2[i][j] = -1e16;
			f[i][j] = f2[i][j] = 0;
		}
		deg[i] = vis[i] = 0;
		tr[i].clear(), g[i].clear();
	}
}

void solve()
{
	scanf("%lld%lld", &n, &m);
	init();
	for (int i = 1; i <= n; i++)
		scanf("%lld%lld", &w[i], &c[i]);
	for (int i = 1, u, v; i <= m; i++)
	{
		scanf("%lld%lld", &u, &v);
		if (u == v || u == n || v == 1) continue;
		tr[u].push_back(v);
		g[v].push_back(u);
		deg[v]++;
	}
	scanf("%lld%lld", &k, &t);
	queue<int> q;
	for (int i = 1; i <= n; i++)
		if (!deg[i]) q.push(i);
	int cur = 0;
	while (q.size())
	{
		int u = q.front();
		q.pop();
		if (q.size() && u == n)
		{
			u = q.front();
			q.pop();
			q.push(n);
		}
		id[u] = ++cur, bel[cur] = u;
		for (int v : tr[u])
		{
			deg[v]--;
			if (!deg[v]) q.push(v);
		}
	}
	for (int i = 1; i <= n; i++)
		if (!vis[i]) dfs(i);
	for (int i = 1; i <= n; i++) vis[i] = 0;
	for (int i = 1; i <= n; i++)
		if (!vis[i]) dfs2(i);
	ST.build(1, 1, n);
	for (int u = 1; u <= n; u++)
	{
		for (int v : tr[u])
		{
			node2 maxn = {(int)-1e16, 0};
			for (int i = 0; i < k; i++)
			{
				int rem = ((t - i) % k + k) % k;
				if (dp2[u][i] < 0 || dp[v][rem] < 0) continue;
				node2 now = {(int)-1e16, 0};
				now.sum = dp2[u][i] + dp[v][rem], now.cnt = f2[u][i] * f[v][rem] % mod;
				maxn = calc(maxn, now);
			}
			if (maxn.sum >= 0 && id[u] + 1 <= id[v] - 1) ST.modify(1, id[u] + 1, id[v] - 1, maxn);
		}
	}
	for (int i = 1; i <= n; i++)
		ans[bel[i]] = ST.query(1, 1, n, i, {(int)-1e16, 0});
	for (int i = 1; i <= n; i++)
	{
		if (ans[i].sum <= -1e16) printf("-1\n");
		else printf("%lld %lld\n", ans[i].sum, ans[i].cnt);
	}
}

signed main()
{
	scanf("%lld", &T);
	while (T--) solve();
	return 0;
}
```
