## Problem

> 给定一棵树，树边有字母权值。再给定 $m$ 种方案，每种方案代价给出，以及可以沿着走的边边权字符串。问经过每个点至少一次的最小代价。

## Solution

注意到题面中是要求从上到下的，但是这样儿子不止一个，很麻烦，所以考虑翻转给定字符串。  
然后设 $f_{u,k}$ 表示点 $u$ 走完子树再向上能走 $k$ 步的最小代价。  
转移即 $$ f'_{u,\max(i, j)} = \min \limits_{i=0,j=0}^{d_u,d_u}f_{u,i} + f_{v,j + 1} $$。

## Code

```cpp
#include <bits/stdc++.h>
#define int long long

using namespace std;

const int N = 510, M = 100010, inf = 1e18;

int n, m, t;
int h[N], e[N], ne[N], idx;
char ch[N];
string str[M];
int fa[N], depth[N];
int tr[M][26], tot = 1;
struct Data
{
	int w, id;
	bool operator < (const Data &W) const
	{
		return w < W.w;
	}
} edw[M];
vector<pair<int, int>> g[N][N], g_[N];
int f[N][N], f_[N];

void add(int a, int b)
{
	e[idx] = b, ne[idx] = h[a], h[a] = idx ++ ;
}

void dfs(int u)
{
	for (int i = 0; i <= depth[u]; i ++ ) f[u][i] = inf;
	f[u][0] = 0;
	for (int i = h[u]; ~i; i = ne[i])
	{
		int j = e[i];
		depth[j] = depth[u] + 1;
		dfs(j);
		for (int k = 0; k <= n; k ++ ) 
			f_[k] = f[u][k], g_[k] = g[u][k], f[u][k] = inf, g[u][k].clear();
		for (int fir_up = 0; fir_up <= depth[u]; fir_up ++ )
			for (int snd_up = 0; snd_up <= depth[u]; snd_up ++ )
				f[u][max(fir_up, snd_up)] = min(f[u][max(fir_up, snd_up)], f_[fir_up] + f[j][snd_up + 1]);
		for (int fir_up = 0; fir_up <= depth[u]; fir_up ++ )
			for (int snd_up = 0; snd_up <= depth[u]; snd_up ++ )
				if (f[u][max(fir_up, snd_up)] < inf && f[u][max(fir_up, snd_up)] == f_[fir_up] + f[j][snd_up + 1] && !g[u][max(fir_up, snd_up)].size())
				{
					int k = max(fir_up, snd_up);
					g[u][k] = g_[fir_up];
					g[u][k].insert(g[u][k].end(), g[j][snd_up + 1].begin(), g[j][snd_up + 1].end());
				}
	}
	for (int i = u, tmp = 0, k = 0, p = 1; i && p; p = tr[p][ch[i] - 'a'], i = fa[i], k ++ )
	{
		if (f[u][tmp] + edw[p].w < f[u][k])
			f[u][k] = f[u][tmp] + edw[p].w, g[u][k] = g[u][tmp], 
			g[u][k].push_back({u, edw[p].id});
		if (f[u][k] < f[u][tmp]) tmp = k;
	}
}

signed main()
{
	memset(h, -1, sizeof h);
	cin >> n >> m >> t;
	for (int i = 2; i <= n; i ++ )
	{
		cin >> fa[i] >> ch[i];
		add(fa[i], i);
	}
	for (int i = 1; i <= m; i ++ )
	{
		int w, p = 1;
		cin >> w >> str[i];
		reverse(str[i].begin(), str[i].end());
		for (int j = 0; j < str[i].size(); j ++ )
		{
			int &u = tr[p][str[i][j] - 'a'];
			if (!u) u = ++ tot, edw[tot] = {inf, 0};
			p = tr[p][str[i][j] - 'a'];
		}
		edw[p] = min(edw[p], {w, i});
	}
	
	dfs(1);
	
	if (f[1][0] >= inf / 2) puts("-1"), exit(0);
	cout << f[1][0] << '\n';
	if (t == 1)
	{
		cout << g[1][0].size() << '\n';
		for (auto p : g[1][0])
		{
			int k = p.first, s = p.second;
			for (int i = 1; i <= str[s].size(); i ++ ) k = fa[k];
			cout << k << ' ' << ' ' << p.first << ' ' << s << '\n';
		}
	}
	
	return 0;
}
```
