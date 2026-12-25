前置芝士：[Dijkstra](https://oi-wiki.org/graph/shortest-path/#dijkstra-%E7%AE%97%E6%B3%95)、图论建模。

暴搜 TLE，DP 难搞，那么容易想到图论建模。

接下来就是考虑如何建边，  
每点只要建两种边：  

1. 向无冰块的相邻点，边权为 $2$ （过去再回来）。
2. 向最近（自己除外）的冰块的前一个点，边权为 $1$。

如果要通过其他路径到达这两种点，那么距离必然大于 $2$，一定不优。

然后跑最短路即可。

示例代码（C++）：

```cpp
#include <bits/stdc++.h>
//#define int long long
#define pb push_back
#define lowbit(x) (1 << __builtin_ctz(x))
using namespace std;
const int N = 1005;
using PII = pair<int, int>;

int r, c, r1, c1, r2, c2;
int dis[N * N];
vector<PII> ve[N * N];
char g[N][N];
int up[N][N], down[N][N], lef[N][N], righ[N][N];
bool vis[N * N];

int id(int x, int y){return (x - 1) * c + y;
}

signed main()
{
//	freopen(".in", "r", stdin);
//	freopen(".out", "w", stdout);
	cin.tie(0) -> sync_with_stdio(0);
	cin >> r >> c;
	for (int i = 1; i <= r; ++i) for (int j = 1; j <= c; ++j) cin >> g[i][j];
	cin >> r1 >> c1 >> r2 >> c2; 
	for (int i = 1; i <= r; ++i)
	{
		for (int j = 1; j <= c; ++j)
		{
			if (g[i][j] == '#') lef[i][j] = j;
			else lef[i][j] = lef[i][j - 1];
		}
		for (int j = c; j; --j)
		{
			if (g[i][j] == '#') righ[i][j] = j;
			else righ[i][j] = righ[i][j + 1];
		}
	}
	for (int j = 1; j <= c; ++j)
	{
		for (int i = 1; i <= r; ++i)
		{
			if (g[i][j] == '#') up[i][j] = i;
			else up[i][j] = up[i - 1][j];
		}
		for (int i = r; i; --i)
		{
			if (g[i][j] == '#') down[i][j] = i;
			else down[i][j] = down[i + 1][j];
		}
	}
	for (int i = 1; i <= r; ++i)
	{
		for (int j = 1; j <= c; ++j)
		{
			ve[id(i, j)].pb({id(i, lef[i][j] + 1), 1});
			ve[id(i, j)].pb({id(i, righ[i][j] - 1), 1});
			ve[id(i, j)].pb({id(up[i][j] + 1, j), 1});
			ve[id(i, j)].pb({id(down[i][j] - 1, j), 1});
			if (g[i][j + 1] == '.') ve[id(i, j)].pb({id(i, j + 1), 2});
			if (g[i][j - 1] == '.') ve[id(i, j)].pb({id(i, j - 1), 2});
			if (g[i - 1][j] == '.') ve[id(i, j)].pb({id(i - 1, j), 2});
			if (g[i + 1][j] == '.') ve[id(i, j)].pb({id(i + 1, j), 2});
		}
	}
	memset(dis, 0x3f, sizeof dis);
	dis[id(r1, c1)] = 0;
	priority_queue<PII, vector<PII>, greater<PII>> q;
	q.push({0, id(r1, c1)});
	while (q.size())
	{
		int u = q.top().second; q.pop();
		if (vis[u]) continue;
		vis[u] = 1;
		for (auto e : ve[u])
		{
			if (dis[u] + e.second < dis[e.first])
			{
				dis[e.first] = dis[u] + e.second;
				q.push({dis[e.first], e.first});
			}
		}
	}
	cout << (dis[id(r2, c2)] == 0x3f3f3f3f ? -1 : dis[id(r2, c2)]);
	return 0;
}

```
