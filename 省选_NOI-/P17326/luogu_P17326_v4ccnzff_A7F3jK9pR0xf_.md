### [题目传送门](https://www.luogu.com.cn/problem/P17326)

注意到 $n,m,k\leq 500$，启示我们大概是流子题。

我们建立超级源点 $S$ 和 $T$，并建立 $n$ 个骑士节点和 $m$ 个怪物节点，以及一个药水节点 $M$。

我们考虑用流去刻画“打怪”。那么我们能这样建图：

+ 对于每个骑士节点 $i$，连一条 $S$ 到其的容量为 $1$ 的边。这确保了在不使用药水的情况下，每个骑士只能恰好打一个怪
+ 对于每个骑士节点 $i$，对他的每个能打的怪的节点都连一条容量为 $1$ 的边。确保每个怪只能最多被打一次
+ 对于每个怪物节点，连它到 $T$ 的容量为 $1$ 的边。这确保了每个怪物至多能产生一个被打死的贡献
+ $S$ 到 $M$ 连容量为 $k$ 的边，$M$ 对每个骑士节点都连一个容量为 $1$ 的边。这确保了限制药水最多只能使用 $k$ 次，且每次最多只能给某位骑士增加一个打怪的机会。

于是建图之后，跑最大流即为答案。用 dinic 可以做到约莫 $O((n+m)^3)$ 的上界，但是远远卡不满。故可以通过。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define il inline
typedef long long ll;
const int N = 1e6 + 10, inf = 2e9;
struct node
{
	int to, nxt;
	ll w;
}e[N << 1];
int head[N], tot = 1;
il void addedge(int u, int v, ll w)
{
	e[++tot].nxt = head[u], e[tot].to = v, e[tot].w = w, head[u] = tot;
	e[++tot].nxt = head[v], e[tot].to = u, e[tot].w = 0, head[v] = tot;
}
queue<int> q;
int dep[N], now[N];
il bool bfs(int s, int t, int n)
{
	for(int i = 1;i <= n;++i) dep[i] = inf;
	while(q.size()) q.pop();
	dep[s] = 0;
	now[s] = head[s];
	q.push(s);
	while(q.size())
	{
		int u = q.front();
		q.pop();
		for(int i = head[u];i;i = e[i].nxt)
		{
			int v = e[i].to;
			ll w = e[i].w;
			if(dep[v] != inf || w <= 0) continue;
			dep[v] = dep[u] + 1;
			now[v] = head[v];
			q.push(v);
			if(v == t) return true;
		}
	}
	return false;
}
il ll dfs(int u, int t, ll w)
{
	if(u == t) return w;
	ll flow = 0;
	for(int i = now[u];i && w > 0;i = e[i].nxt)
	{
		int v = e[i].to;
		ll ww = e[i].w;
		if((dep[v] == dep[u] + 1) && ww > 0)
		{
			now[u] = i;
			ll k = dfs(v, t, min(w, ww));
			if(!k) dep[v] = inf;
			e[i].w -= k, e[i ^ 1].w += k;
			flow += k, w -= k;
		}
	}
	return flow;
}
il ll Dinic(int s, int t, int n)
{
	ll ans = 0;
	while(bfs(s, t, n)) ans += dfs(s, t, 1e18);
	return ans;
}
int main()
{
	int n, m, k;
	cin >> n >> m >> k;
	int S = 1, T = n + m + 3, M = n + 2;
	addedge(S, M, k);
	for(int i = 1;i <= n;++i)
	{
		addedge(M, i + 1, 1);
		addedge(S, i + 1, 1);
		int t, x;
		cin >> t;
		while(t--)
		{
			cin >> x;
			addedge(i + 1, n + 2 + x, 1);
		}
	}
	for(int i = 1;i <= m;++i) addedge(n + 2 + i, T, 1);
	cout << Dinic(S, T, T); 
	return 0;
}
```
