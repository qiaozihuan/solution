人话题意：DAG 删掉一个点后，$1 \to n$ 的最长路，以及最长路的方案数。这个 $k$ 唯一的作用就是要分层图，导致常数多了 $100$ 倍。

首先我们做一遍 toposort，过程中加一点小巧思，使得 $1$ 的拓扑序是 $1$、$n$ 的拓扑序是 $n$。

考虑 DAG 上的一条路径的拓扑序肯定是递增的。因此假设要删掉 $x$，我们可以枚举那条跨过 $id_x$ 的边，然后拿一个前后缀最长路拼起来。

对于一条边 $(x, y)$，它可以用 $f_x + g_y$ 来覆盖删掉 $[id_x+1, id_y-1]$ 中的点的答案。其中 $f_x$ 是 $1 \to x$ 的最长路，$g_y$ 是 $y \to n$ 的最长路。由于每条路径都恰好会在跨过 $x$ 的那条边更新到 $x$，因此方案数是不重不漏的。

时间复杂度 $O(mk + m \log n)$。

```cpp
#include <bits/stdc++.h>
using namespace std;

const int N = 2e5 + 5, mod = 1e9 + 7;

#define int long long

int n, m, w[N], c[N], u, v, k, t;
int f[N][101]; // 从 u 走到 n 的最短路和方案数
int f2[N][101]; // 反图上从 u 走到 1 的最短路和方案数
int h[N][101], h2[N][101];
bool vis[N], vis2[N];
vector<int> g[N], g2[N];

void dfs(int u)
{
	if(vis[u]) return;
	vis[u] = 1;
	if(u == n)
	{
		f[u][w[u] % k] = c[u];
		h[u][w[u] % k] = 1;
		return;
	}
	for(auto v : g[u])
	{
		dfs(v);
		for(int i = 0; i < k; i++)
		{
			if(f[v][i] < 0) continue;
			int tar = (i + w[u]) % k;
			if(f[u][tar] < f[v][i] + c[u])
			{
 				f[u][tar] = f[v][i] + c[u];
				h[u][tar] = h[v][i];
			}
			else if(f[u][tar] == f[v][i] + c[u])
			{
				h[u][tar] += h[v][i];
				if(h[u][tar] >= mod) h[u][tar] -= mod;
			}
		}
	}
	return;
}

void dfs2(int u)
{
	if(vis2[u]) return;
	vis2[u] = 1;
	if(u == 1)
	{
		f2[u][w[u] % k] = c[u];
		h2[u][w[u] % k] = 1;
		return;
	}
	for(auto v : g2[u])
	{
		dfs2(v);
		for(int i = 0; i < k; i++)
		{
			if(f2[v][i] < 0) continue;
			int tar = (i + w[u]) % k;
			if(f2[u][tar] < f2[v][i] + c[u])
			{
				f2[u][tar] = f2[v][i] + c[u];
				h2[u][tar] = h2[v][i];
			}
			else if(f2[u][tar] == f2[v][i] + c[u])
			{
				h2[u][tar] += h2[v][i];
				if(h2[u][tar] >= mod) h2[u][tar] -= mod;
			}
		}
	}
	return;
}

queue<int> q;
int id[N], rk[N], deg[N], idx, ans[N], cans[N];
vector<pair<int, int> > ins[N], ers[N];
unordered_map<int, int> mp;
multiset<pair<int, int> > st;

void solve()
{
	cin >> n >> m;
	idx = 0; mp.clear(), st.clear();
	for(int i = 1; i <= n; i++)
	{
		ins[i].clear(), ers[i].clear();
		deg[i] = id[i] = rk[i] = 0;
		g[i].clear(), vis[i] = 0;
		for(int j = 0; j <= 99; j++) f[i][j] = -1e17, h[i][j] = 0;
		g2[i].clear(), vis2[i] = 0;
		for(int j = 0; j <= 99; j++) f2[i][j] = -1e17, h2[i][j] = 0;
	}
	for(int i = 1; i <= n; i++) cin >> w[i] >> c[i];
	for(int i = 1; i <= m; i++)
	{
		cin >> u >> v;
		if(u == v) continue;
		if(u == n || v == 1) continue;
		deg[v]++;
		g[u].push_back(v);
		g2[v].push_back(u);
	}
	cin >> k >> t;
	for(int i = 1; i <= n; i++)
		if(!vis[i]) dfs(i);
	for(int i = 1; i <= n; i++)
		if(!vis2[i]) dfs2(i);
	for(int i = 1; i <= n; i++)
		if(!deg[i]) q.push(i);
	while(!q.empty())
	{
		int u = q.front(); q.pop();
		if(u == n && !q.empty())
		{
			u = q.front(); q.pop();
			q.push(n);
		}
		id[u] = ++idx; rk[id[u]] = u;
		for(auto v : g[u])
		{
			if(!--deg[v])
			{
				q.push(v);
			}
		}
	}
	for(int i = 1; i <= n; i++) ans[i] = -1, cans[i] = 0;
	for(int x = 1; x <= n; x++)
	for(auto y : g[x])
	{		
		// 枚举 x -> y，用 f2[x] + f[y] 更新 [id[x] + 1, id[y] - 1] 的答案
		int tv = -1, tc = 0;
		for(int i = 0; i < k; i++)
		{
			int val = f2[x][i] + f[y][(t - i + k) % k];
			int cnt = h2[x][i] * h[y][(t - i + k) % k] % mod;
			if(tv < val) tv = val, tc = cnt;
			else if(tv == val) tc += cnt;		
		}
		if(tc >= mod) tc -= mod;
		if(tv == -1) continue;
		
		if(id[x] + 1 <= id[y] - 1)
		{
			ins[id[x] + 1].push_back({tv, tc});
			ers[id[y] - 1].push_back({tv, tc});
		}
	}
	for(int i = 1; i <= n; i++)
	{
		for(auto p : ins[i])
		{
			st.insert(p);
			mp[p.first] += p.second;
		}
		if(!st.empty())
		{
			int vs = (*--st.end()).first;
			ans[i] = vs; cans[i] = mp[vs] % mod;
		}
		for(auto p : ers[i])
		{
			st.erase(st.find(p));
			mp[p.first] -= p.second;
		}
	}
	for(int i = 1; i <= n; i++)
	{
		cout << ans[id[i]];
		if(ans[id[i]] != -1) cout << ' ' << cans[id[i]];
		cout << '\n';
	}
	return;
}

signed main()
{
	ios :: sync_with_stdio(false);
	cin.tie(0), cout.tie(0);
	int t; cin >> t;
	while(t--) solve();
	return 0;
}
```
