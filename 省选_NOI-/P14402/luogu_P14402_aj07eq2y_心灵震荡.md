绝世图论建模题。

在走动的时候，我们有两种决策：

- 向某个方向一直滑直到撞到冰块，消耗 $1$ 步。
- 先往一个方向走，撞到冰块后再朝反方向走，因为原来的位置已经变成了冰块，这样可以移动到相邻位置，要消耗 $2$ 步。

我们直接按照这样的方式连边跑最短路，但发现会出现不合法情况。但我们会发现这些不合法情况都走了回头路，平白多出了很多步。于是我们发现，**不合法情况显然不优**。

所以直接跑最短路可以做到 $O(n \log n)$，其中 $n=rc$，是点数。

似乎也可以用 12-BFS 做到 $O(n)$.

```cpp
#include <bits/stdc++.h>
using namespace std;

const int N = 1005, M = 8e6 + 5;

int n, m, head[M], tot, dis[M], sx, sy, tx, ty;
char a[N][N];
bool vis[M];

struct edge
{
	int to, nxt, val;
} e[M];

inline int id(int x, int y)
{
	return (x - 1) * m + y;
}

void addedge(int u, int v, int w)
{
	e[++tot] = {v, head[u], w}, head[u] = tot;
}

struct node
{
	int id, dis;
	
	bool operator < (const node &nd) const
	{
		return dis > nd.dis;
	}
};

priority_queue<node> q;

void Dijkstra(int s)
{
	memset(dis, 0x3f, sizeof dis);
	q.push({s, 0}), dis[s] = 0;
	while(!q.empty())
	{
		int u = q.top().id; q.pop();
		if(vis[u]) continue;
		vis[u] = 1;
		for(int i = head[u]; i; i = e[i].nxt)
		{
			int v = e[i].to;
			if(dis[v] > dis[u] + e[i].val)
			{
				dis[v] = dis[u] + e[i].val;
				if(!vis[v]) q.push({v, dis[v]});
			}
		}
	}
}

int main()
{
	ios :: sync_with_stdio(false);
	cin.tie(0), cout.tie(0);
	cin >> n >> m;
	for(int i = 1; i <= n; i++)
	for(int j = 1; j <= m; j++)
		cin >> a[i][j];
	for(int i = 1; i <= n; i++)
	{
		int lt = 1, rt = 0;
		for(int j = 1; j <= m; j++)
		{
			if(a[i][j] == '#') {lt = j + 1; continue;}
			if(j == m || a[i][j + 1] == '#')
			{
				rt = j;
				if(lt == rt) continue;
				for(int k = lt; k <= rt; k++)
				{
					if(k > lt)
					{
						addedge(id(i, k), id(i, lt), 1);
						addedge(id(i, k), id(i, k - 1), 2);
					}
					if(k < rt)
					{
						addedge(id(i, k), id(i, rt), 1);
						addedge(id(i, k), id(i, k + 1), 2);
					}
				}
				lt = rt + 1;
			}
		}
	}
	for(int i = 1; i <= m; i++)
	{
		int lt = 1, rt = 0;
		for(int j = 1; j <= n; j++)
		{
			if(a[j][i] == '#') {lt = j + 1; continue;}
			if(j == n || a[j + 1][i] == '#')
			{
				rt = j;
				if(lt == rt) continue;
				for(int k = lt; k <= rt; k++)
				{
					if(k > lt)
					{
						addedge(id(k, i), id(lt, i), 1);
						addedge(id(k, i), id(k - 1, i), 2);
					}
					if(k < rt)
					{
						addedge(id(k, i), id(rt, i), 1);
						addedge(id(k, i), id(k + 1, i), 2);
					}
				}
				lt = rt + 1;
			}
		}
	}
	cin >> sx >> sy >> tx >> ty;
	Dijkstra(id(sx, sy));
	cout << (dis[id(tx, ty)] > 1e9 ? -1 : dis[id(tx, ty)]);
	return 0;
}
```
