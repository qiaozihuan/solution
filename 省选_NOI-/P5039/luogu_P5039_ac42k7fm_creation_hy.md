根据 kruskal 的做法，容易发现一条边能出现在所有最小生成树上的前提是（最晚）遍历到它的时候 $x$ 和 $y$ 在两个连通块，也就是不存在边权小于等于它的一些边的集合能将 $x,y$ 连通。

而数量之间只有大小关系有意义，所以操作等价于给一条边 $+1$。容易发现一条边的删除代价等同于把它的值改为不小于等于给定边的代价，即为 $Lab_w-e_w+1$。

转化为用最小代价删除一些边使给定两点不连通，最小割即可。

```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N = 505;
const int M = 1e7 + 5;
const ll inf = 1e18;
int n, m, p, s, t, etot, head[N], to[M], nxt[M], stt[N], d[N];
ll val[M];
inline void link(int u, int v, ll w)
{
	to[etot] = v;
	nxt[etot] = head[u];
	val[etot] = w;
	head[u] = etot++;
}
inline void add(int u, int v, ll w)
{
	link(u, v, w);
	link(v, u, 0);
}
inline bool bfs()
{
	queue<int> q;
	memset(d, 0, sizeof(d));
	d[s] = 1;
	q.emplace(s);
	while (!q.empty())
	{
		int x = q.front();
		q.pop();
		for (int i = head[x]; ~i; i = nxt[i])
			if (!d[to[i]] && val[i])
			{
				d[to[i]] = d[x] + 1;
				q.emplace(to[i]);
				if (to[i] == t)
					return true;
			}
	}
	return false;
}
inline ll dfs(int x, ll flow)
{
	if (x == t)
		return flow;
	ll res = 0;
	for (int &i = stt[x]; ~i; i = nxt[i])
		if (d[to[i]] == d[x] + 1 && val[i])
		{
			ll tmp = dfs(to[i], min(flow - res, val[i]));
			if (tmp)
			{
				res += tmp;
				val[i] -= tmp;
				val[i ^ 1] += tmp;
				if (res == flow)
					break;
			}
		}
	return res;
}
inline ll dinic()
{
	ll res = 0;
	while (bfs())
	{
		memcpy(stt, head, sizeof(head));
		res += dfs(s, inf);
	}
	return res;
}
struct edge
{
	int u, v, w, t;
} e[N << 1];
int main()
{
	ios::sync_with_stdio(false);
	cin.tie(nullptr);
	memset(head, -1, sizeof(head));
	cin >> n >> m >> p;
	for (int i = 1; i <= m; i++)
		cin >> e[i].u >> e[i].v >> e[i].w;
	for (int i = 1; i <= m; i++)
		if (i != p && e[i].w <= e[p].w)
			add(e[i].u, e[i].v, e[p].w - e[i].w + 1), add(e[i].v, e[i].u, e[p].w - e[i].w + 1);
	s = e[p].u, t = e[p].v;
	cout << dinic() << '\n';
	return 0;
}
```
