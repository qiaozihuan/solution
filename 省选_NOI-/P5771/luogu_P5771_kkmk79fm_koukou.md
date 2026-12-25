这种题不会是不是没救了。

首先给相加是质数的点之间连边，答案变为求这张图的最大独立集。

如果这是一个二分图的话很好做，所以我们先分析以下这张图的性质。

由小学知识，$2$ 是唯一的偶质数，所以所有连边中必定是一奇一偶或者两个 $1$。然后因为多余的 $1$ 我们肯定不会选所以只需要留一个 $1$。

然后就是一个二分图了，只会有奇数和偶数之间连边，用网络流求最大匹配即可。

:::success[代码]
```cpp line-numbers
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const int V = 2e5 + 5;
const int N = 6e3 + 5;
const int M = 1e7 + 5;
const int inf = 0x3f3f3f3f;
ll maxflow;
bool isprime[V];
vector<int> odd, even;
int _n, n, s, t, tot, cur[N], dep[N], head[N];
struct edge
{
	ll val;
	int to, nxt;
}node[M];
void addedge(int u, int v, ll w)
{
	node[++tot].val = w, node[tot].to = v;
	node[tot].nxt = head[u], head[u] = tot;
	node[++tot].val = 0, node[tot].to = u;
	node[tot].nxt = head[v], head[v] = tot;
	return;
}
ll dfs(int u, ll flow)
{
	if(u == t)
	{
		maxflow += flow;
		return flow;
	}
	ll used = 0;
	for(int i = cur[u]; i; i = node[i].nxt)
	{
		cur[u] = i;
		int v = node[i].to;
		if(node[i].val && dep[v] == dep[u] + 1)
		{
			ll rlow = dfs(v, min(flow - used, node[i].val));
			if(rlow)
			{
				used += rlow, node[i].val -= rlow, node[i ^ 1].val += rlow;
				if(used == flow) break;
			}
		} 
	}
	return used;
}
bool bfs()
{
    for(int i = 0; i <= n; i++) dep[i] = inf;
	queue<int> q;
	q.push(s);
	dep[s] = 0;
	for(int i = 0; i <= n; i++) cur[i] = head[i];
	while(!q.empty())
	{
		int u = q.front();
		q.pop();
		for(int i = head[u]; i; i = node[i].nxt)
		{
			int v = node[i].to;
			if(node[i].val && dep[v] == inf)
			{
				q.push(v);
				dep[v] = dep[u] + 1;
			}
		}
	}
	return dep[t] != inf;
}
ll Dinic()
{
	while(bfs()) dfs(s, 1e18);
	return maxflow;
}
void init()
{
	memset(isprime, 1, sizeof(isprime));
	isprime[0] = isprime[1] = 0;
	for(int i = 2; i * i < V; i++)
	{
		if(isprime[i])
		{
			for(int j = i * i; j < V; j += i) isprime[j] = 0;
		}
	}
	return;
}
int main()
{
    ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
//	freopen(".in", "r", stdin);
//	freopen(".out", "w", stdout);
	init();
	cin >> _n;
	int tot1 = 0;
	for(int i = 1; i <= _n; i++)
	{
		int x;
		cin >> x;
		if(x == 1) tot1++;
		else if(x % 2 == 1) odd.push_back(x);
		else even.push_back(x);
	}
	if(tot1 > 0) odd.push_back(1);
	int leno = odd.size(), lene = even.size();
	tot = 1;
	n = leno + lene + 2;
	s = 0, t = n - 1;
	for(int i = 0; i < leno; i++) addedge(s, i + 1, 1);
	for(int i = 0; i < leno; i++)
    {
		for(int j = 0; j < lene; j++)
        {
			if(isprime[odd[i] + even[j]]) addedge(i + 1, leno + j + 1, 1);
        }
    }
	for(int j = 0; j < lene; j++) addedge(leno + j + 1, t, 1);
	cout << leno + lene - Dinic();
	return 0;
}
```
:::
