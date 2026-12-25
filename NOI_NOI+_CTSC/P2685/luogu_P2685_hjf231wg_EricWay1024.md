这题时限 3 秒，因此可以考虑更暴力的做法。这里提供一个 [@iwowi](https://www.luogu.com.cn/user/258976) 想出来的思路。

首先，和其他题解一样，我们知道只有删去原图最短路上的一条边，才有可能影响答案。所以最暴力的做法就是找到一条最短路，直接枚举最短路上的边，删去，然后重新跑最短路。容易知道这是会 TLE 的。

然而，我们可以进一步缩小需要枚举的边的范围。首先我们用 Dijkstra 跑一个从 $1$ 开始的单源最短路，得到一个 $\text{dist}$ 数组。之后，我们建一个子图 $G'$，这个子图上的每条边都能出现在 **至少一条** 从 $1$ 到 $n$ 的最短路中（因为最短路可能不止一条）。这个子图的建立可以通过从 $n$ 开始跑一个 DFS 来完成，只需保证如果当前节点是 $u$，我们只转移到满足 $\text{dist}[u] = \text{dist}[v] + w$ 的节点 $v$ 即可，其中 $w$ 是 $u$ 和 $v$ 之间的边权。

现在我们在这个子图 $G'$ 上跑一个 Tarjan，求出它的所有割边。我们注意到，如果删去的一条边不是 $G'$ 的割边，那么既然 $G'$ 的连通性不变，从 $1$ 到 $n$ 的最短路一定不变。这就表示，在我们暴力枚举所删的边的时候，只需枚举 $G'$ 的割边即可。

这样做的时间复杂度显然和 $G'$ 的割边数量成正比，因此似乎可以构造数据把这个做法卡掉。不过，题目的数据跑出来最慢的一个点是 1.85 秒，足以通过本题 3 秒的时间限制。

代码如下。重申，这是 [@iwowi](https://www.luogu.com.cn/user/258976) 得出的思路和代码，我帮助 debug 并记录了下来。


```cpp
#include <bits/stdc++.h>
using namespace std;
const int MAXN = 1e5 + 10;
#define int long long
typedef pair<int, int> pii;
vector<pii> v[MAXN], nv[MAXN];
vector<int> ts;
int dfn[MAXN], low[MAXN], wd[MAXN << 1], dist[MAXN];
bool hash_s[MAXN << 1], bp[MAXN];
int n, m, t, cnt, tag = -1;
void tarjan(int i)
{
	t++;
	dfn[i] = low[i] = t;
	int len = nv[i].size();
	for (int j = 0; j < len; ++j)
	{
		int ni = nv[i][j].first, ns = nv[i][j].second;
		if (hash_s[ns])
			continue;
		hash_s[ns] = true;
		if (dfn[ni] == 0)
		{
			tarjan(ni);
			low[i] = min(low[i], low[ni]);
			if (low[ni] > dfn[i])
			{
				ts.push_back(ns);
				cnt++;
			}
		}
		else
		{
			low[i] = min(low[i], dfn[ni]);
		}
	}
}
void dij()
{
	priority_queue<pii, vector<pii>, greater<pii>> q;
	pii p = make_pair(0, 1);
	q.push(p);
	bool b[MAXN];
	memset(b, false, sizeof(b));
	while (!q.empty())
	{
		p = q.top();
		q.pop();
		int i = p.second, dis = p.first;
		if (b[i])
			continue;
		b[i] = true;
		int len = v[i].size();
		for (int j = 0; j < len; ++j)
		{
			int ni = v[i][j].first, ndis = v[i][j].second;
			ndis = wd[ndis];
			if (dist[ni] <= ndis + dis || v[i][j].second == tag)
				continue;
			dist[ni] = dis + ndis;
			q.push(make_pair(dist[ni], ni));
		}
	}
}
void dfs(int i)
{
	if (bp[i])
		return;
	bp[i] = true;
	if (i == 1)
		return;
	int len = v[i].size();
	for (int j = 0; j < len; ++j)
	{
		int ni = v[i][j].first, ns = v[i][j].second;
		if (dist[ni] + wd[ns] != dist[i])
			continue;
		nv[i].push_back(make_pair(ni, ns));
		nv[ni].push_back(make_pair(i, ns));
		dfs(ni);
	}
}
void re_set()
{
	for (int i = 1; i <= n; ++i)
	{
		dist[i] = INT_MAX;
	}
	dist[1] = 0;
}
signed main()
{
	cin >> n >> m;
	int m0 = m;
	re_set();
	for (int i = 1; i <= m; ++i)
	{
		int a, b, c;
		cin >> a >> b >> c;
  // 直接删去自环
		if (a == b)
		{
			i--, m--;
			continue;
		}
		v[a].push_back(make_pair(b, i)), v[b].push_back(make_pair(a, i));
		wd[i] = c;
	}
	dij();
	dfs(n);
	tarjan(1);
	int ans = 0;
	int flen = ts.size();
	if (flen == 0)
	{
		cout << dist[n] << ' ' << m0 << endl;
		return 0;
	}
	cnt = 0;
	for (int i = 0; i < flen; ++i)
	{
		tag = ts[i];
		re_set();
		dij();
		int temp = ans;
		ans = max(ans, dist[n]);
		if (ans == temp && dist[n] == ans)
			cnt++;
		else if (ans != temp)
			cnt = 1;
	}

	cout << ans << ' ' << cnt << endl;
	return 0;
}
```
