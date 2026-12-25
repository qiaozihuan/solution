upd：原来的代码有一点问题，稍微改了下。

假设图是一棵树，那答案显然是所有 $dis(i, i+1)$ 之和。

图的形态是，$S \to T$ 有两条链，每个点下面会挂一个子树。

考虑设 $f(i, 0/1, 0/1)$ 表示当前考虑前 $i$ 次操作，有没有通过第一条链到过点 $T$，有没有通过第二条链到过点 $T$。转移就是一些分讨，仔细想一想就写完了。

```cpp
// 注意答案需要开 ll 

#include <bits/stdc++.h>
using namespace std;

const int N = 5e5 + 5;

int n, m, u, v, f[21][N], dep[N], bel[N];
vector<int> g[N], G[N];

void dfs_tree(int u, int st, int fa)
{
	bel[u] = st;
	dep[u] = dep[fa] + 1;
	f[0][u] = fa;
	for(int i = 1; i <= 20; i++)
		f[i][u] = f[i - 1][f[i - 1][u]];
	for(auto v : g[u])
	{
		if(v == fa) continue;
		dfs_tree(v, st, u);
	}
	return;
}

int LCA(int x, int y)
{
	if(dep[x] < dep[y]) swap(x, y);
	for(int i = 20; i >= 0; i--)
		if(dep[f[i][x]] >= dep[y]) x = f[i][x];
	if(x == y) return x;
	for(int i = 20; i >= 0; i--)	
		if(f[i][x] != f[i][y]) x = f[i][x], y = f[i][y];
	return f[0][x];
}

int getdis(int x, int y)
{
	int lca = LCA(x, y);
	return dep[x] + dep[y] - 2 * dep[lca];
}

bool oncirc[N];
long long dp[N][2][2];
int x[N], y[N], deg[N], op[N], ds[2][N];
queue<int> q;
vector<int> vec[2];

void dfs(int u, int t, int o)
{
	op[u] |= (1 << o);
	vec[o].push_back(u);
	if(u == t) return;
	if(G[u].size() > 1) exit(3);
	ds[o][G[u][0]] = ds[o][u] + 1;
	dfs(G[u][0], t, o);
	return;
}


// 考虑到第 i 个点，左链有/没有被完全走遍，右链有/没有被完全走遍 
// 当我们从一个点 p[i] 走向另一个点 p[i+1] 时
// 如果这两个点都在同一棵树上，直接走过去
// 不然的话，先从 p[i] 走到环上，我们可以让 p[i] 选择打通所在的链然后从交汇点走过去，也可以不打通直接走过去。 
int main()
{
	ios :: sync_with_stdio(false);
	cin.tie(0), cout.tie(0);
	cin >> n >> m;
	if(m == n - 1)
	{
		for(int i = 1; i <= m; i++)
		{
			cin >> u >> v;
			g[u].push_back(v);
		}
		dfs_tree(1, 1, 0);
		long long ans = 0;
		for(int i = 2; i <= n; i++)
		{
			ans += getdis(i, i - 1);
			cout << ans << '\n';
		}
		return 0;
	}
	for(int i = 1; i <= m; i++)
	{
		cin >> x[i] >> y[i];
		G[x[i]].push_back(y[i]);
		G[y[i]].push_back(x[i]); 
		deg[x[i]]++, deg[y[i]]++;
	}
	for(int i = 1; i <= n; i++)	
	{
		oncirc[i] = 1;
		if(deg[i] == 1) q.push(i);
	}
	while(!q.empty())
	{
		int u = q.front(); q.pop();
		oncirc[u] = 0;
		for(auto v : G[u])
		{
			if(--deg[v] == 1) q.push(v);
			if(deg[v] != 0) g[v].push_back(u);
		}
	}
	for(int i = 1; i <= n; i++)
		if(oncirc[i]) dfs_tree(i, i, 0);
//	cout << dep[3];
	for(int i = 1; i <= n; i++) deg[i] = 0, G[i].clear();
	for(int i = 1; i <= m; i++)
		if(oncirc[x[i]] && oncirc[y[i]]) deg[y[i]]++, G[x[i]].push_back(y[i]);
		
	int S = -1, T = -1;
	for(int i = 1; i <= n; i++)
	{
		if(oncirc[i])
		{
			if(deg[i] == 0) S = i;
			if(deg[i] == 2) T = i;
		}
	}
    bool fl = 0;
    if(S == -1)
    {
        fl = 1;
        for(int i = 1; i <= n; i++)
        {
            if(oncirc[i] && bel[i] == bel[1])
            {
                S = T = i;
            }
        }
    }
	
	op[S] = 3;
	vec[0].push_back(S);
	ds[0][G[S][0]] = 1;
	dfs(G[S][0], T, 0);
    if(G[S].size() >= 2)
    {
		vec[1].push_back(S);
		ds[1][G[S][1]] = 1;
		dfs(G[S][1], T, 1);
	}
	
	memset(dp, 0x3f, sizeof dp);
	dp[1][0][fl] = 0;
	int m0 = 0, m1 = 0;
	for(int i = 2; i <= n; i++)
	{
		if(bel[i] == bel[i - 1])
		{
			for(int j = 0; j <= 1; j++)
			for(int k = 0; k <= 1; k++)	
				dp[i][j][k] = dp[i - 1][j][k] + getdis(i - 1, i);
		}	
		else
		{
			int tmp = (dep[i] - 1) + (dep[i - 1] - 1);
			int u = bel[i - 1], v = bel[i];			
			for(int j = 0; j <= 1; j++)
			for(int k = 0; k <= 1; k++)
			{
				if(u == T && v != S)
				{
					if(op[v] == 1)
					{
						if(j) dp[i][j][k] = min(dp[i][j][k], dp[i - 1][j][k] + ds[0][u] - ds[0][v]);
						if(k) dp[i][j][k] = min(dp[i][j][k], dp[i - 1][j][k] + ds[1][u] + ds[0][v]);
					}
					else
					{
						if(k) dp[i][j][k] = min(dp[i][j][k], dp[i - 1][j][k] + ds[1][u] - ds[1][v]);
						if(j) dp[i][j][k] = min(dp[i][j][k], dp[i - 1][j][k] + ds[0][u] + ds[1][v]);
					}
				}
				else if(v == T && u != S)
				{
					if(op[u] == 1)
					{
						dp[i][1][k] = min(dp[i][1][k], dp[i - 1][j][k] + abs(ds[0][u] - ds[0][v]));
						dp[i][j][1] = min(dp[i][j][1], dp[i - 1][j][k] + ds[0][u] + ds[1][v]);
						
						dp[i][1][1] = min(dp[i][1][1], dp[i - 1][j][k] + ds[0][u] + ds[0][v] + ds[1][v]);
					}
					else
					{
						dp[i][1][k] = min(dp[i][1][k], dp[i - 1][j][k] + ds[1][u] + ds[0][v]);
						dp[i][j][1] = min(dp[i][j][1], dp[i - 1][j][k] + abs(ds[1][u] - ds[1][v]));
						
						dp[i][1][1] = min(dp[i][1][1], dp[i - 1][j][k] + ds[1][u] + ds[0][v] + ds[1][v]);
					}
				}
				else if(op[u] & op[v])
				{
					int tp = op[u] & op[v];
					if(tp == 1) tp = 0;
					else if(tp == 2) tp = 1;
					else if(tp == 3) tp = 2;
					else exit(4);
					if(tp == 2)
					{
//						cout << '.';
						if(u == S && v == T)
						{
							dp[i][1][k] = min(dp[i][1][k], dp[i - 1][j][k] + ds[0][T]);
							dp[i][j][1] = min(dp[i][j][1], dp[i - 1][j][k] + ds[1][T]);
							
							dp[i][1][1] = min(dp[i][1][1], dp[i - 1][j][k] + ds[0][T] * 2 + ds[1][T]);
							dp[i][1][1] = min(dp[i][1][1], dp[i - 1][j][k] + ds[0][T] + ds[1][T] * 2);
						}
						else if(u == T && v == S)
						{
							if(j) dp[i][j][k] = min(dp[i][j][k], dp[i - 1][j][k] + ds[0][T]);
							if(k) dp[i][j][k] = min(dp[i][j][k], dp[i - 1][j][k] + ds[1][T]);
						}
						else exit(5);
					}
					else if(tp == 0)
					{
						dp[i][j][k] = min(dp[i][j][k], dp[i - 1][j][k] + abs(ds[0][u] - ds[0][v]));
						
						dp[i][1][k] = min(dp[i][1][k], dp[i - 1][j][k] + abs(ds[0][T] - ds[0][u]) + abs(ds[0][T] - ds[0][v]));
						if(j) dp[i][j][1] = min(dp[i][j][1], dp[i - 1][j][k] + ds[0][u] + ds[1][T] + abs(ds[0][T] - ds[0][v]));
						
						if(k) dp[i][1][k] = min(dp[i][1][k], dp[i - 1][j][k] + (ds[0][T] - ds[0][u]) + ds[1][T] + ds[0][v]);
						
						dp[i][j][1] = min(dp[i][j][1], dp[i - 1][j][k] + ds[0][u] + ds[1][T] * 2 + ds[0][v]);
						
					}
					else
					{
						dp[i][j][k] = min(dp[i][j][k], dp[i - 1][j][k] + abs(ds[1][u] - ds[1][v]));
						dp[i][j][1] = min(dp[i][j][1], dp[i - 1][j][k] + abs(ds[1][T] - ds[1][u]) + abs(ds[1][T] - ds[1][v]));
						
						if(k) dp[i][1][k] = min(dp[i][1][k], dp[i - 1][j][k] + ds[1][u] + ds[0][T] + abs(ds[1][T] - ds[1][v]));
						
						if(j) dp[i][j][1] = min(dp[i][j][1], dp[i - 1][j][k] + (ds[1][T] - ds[1][u]) + ds[0][T] + ds[1][v]);
						
						dp[i][1][k] = min(dp[i][1][k], dp[i - 1][j][k] + ds[1][u] + ds[0][T] * 2 + ds[1][v]);
//						dp[i][j][k] = min(dp[i][j][k], dp[i - 1][j][k] + ds[1][u] + ds[0][v]);
					}
				}
				else
				{
//					cout << '.';
					if(op[u] == 1) // u : 0, v : 1
					{
//						cout << '.';
						dp[i][j][k] = min(dp[i][j][k], dp[i - 1][j][k] + ds[0][u] + ds[1][v]);
						dp[i][1][k] = min(dp[i][1][k], dp[i - 1][j][k] + (ds[0][T] - ds[0][u]) + ds[0][T] + ds[1][v]);
						if(k) dp[i][1][k] = min(dp[i][1][k], dp[i - 1][j][k] + (ds[0][T] - ds[0][u]) + (ds[1][T] - ds[1][v]));
					}
					else // u : 1, v : 0
					{
//						cout << '.';
						dp[i][j][k] = min(dp[i][j][k], dp[i - 1][j][k] + ds[1][u] + ds[0][v]);
						dp[i][j][1] = min(dp[i][j][1], dp[i - 1][j][k] + (ds[1][T] - ds[1][u]) + ds[1][T] + ds[0][v]);
						if(j) dp[i][j][1] = min(dp[i][j][1], dp[i - 1][j][k] + (ds[1][T] - ds[1][u]) + (ds[0][T] - ds[0][v]));
					}
				}
				
			}
//			cout << tmp << '.';
			for(int j = 0; j <= 1; j++)
			for(int k = 0; k <= 1; k++) dp[i][j][k] += tmp;
		}
		m0 = max(m0, ds[0][bel[i]]);
		m1 = max(m1, ds[1][bel[i]]);
		
		long long ans = 1e18;
		for(int j = 0; j <= 1; j++)
		for(int k = 0; k <= 1; k++)
			ans = min(ans, dp[i][j][k]);
//		for(int j = 0; j <= 1; j++, cout << '\n')
//		for(int k = 0; k <= 1; k++)
//			ans = min(ans, dp[i][j][k]), cout << dp[i][j][k] << ' ';
		cout << ans << '\n';
	}
	
//	for(int i = 1; i <= n; i++)
//	{
		
//	}
	return 0;
}
```
