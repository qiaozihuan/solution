最小割树模板。
## 最小割树
我们先简单介绍一下最小割树的思想。

最小割树满足这样的一种性质：对于一张流量图的最小割树，**这张图上任意两点的最小割，等于最小割树上对应两点的最小割**。

这类题目一般伴有多组询问，如果我们已经得到了最小割树，就可以根据树的良好性质，$O(N^2)$ 累加得到答案。

那么我们怎么得到最小割树呢？

过程是这样的：对于一张流量图，我们任取两个点 $s,t$，然后求 $s,t$ 之间的最小割 $c$。显然这时两个点不再连通，并且整个图被分为两部分，一部分与 $s$ 连通，另一部分不与 $s$ 连通。我们在树中（注意不是流量图）连一条 $(s,t)$ 的权为 $c$ 的双向边，然后将与 $s$ 连通的一部分点在 $s$ 那头递归建立最小割子树，另一部分点在 $t$ 那头建立最小割子树。这里运用的是分治思想。

尤其需要注意的是，每次求最小割时，都应在**流量图原图**上跑最大流。

于是我们得到了一棵最小割树。

这个思路的证明比较复杂，但是如果你将树的性质和“最小割要在原图上跑”这个问题联合起来想一想，应该能隐约想到它是正确的。至于其他可以自行查阅证明。

这道题提到了一个性质：每个节点最多可以连接 $3$ 条管道，这意味着这道题可以用 Tarjan 等算法解决。这里不再赘述。

## 代码

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N = 6005,M = 30005,inf = 1e9;
int n,m,u,v,head[N],nxt[M],to[M],w[M],init_w[M],cnt=-1,s,t,d[N],a[N],tmp[N],f[N>>1][N>>1],sum;
queue<int>q;
vector<pair<int,int>>vec[N];
inline void add(int u,int v,int c) {nxt[++cnt] = head[u],head[u] = cnt,to[cnt] = v,w[cnt] = c;}
inline void Add(int u,int v,int c) {add(u,v,c); add(v,u,c);}
inline void Acc(int u,int v,int c) {vec[u].push_back({v,c}); vec[v].push_back({u,c});}
bool bfs()
{
	while (!q.empty()) q.pop();
	q.push(s);
	memset(d,0,sizeof d);
	d[s] = 1;
	while (!q.empty())
	{
		int u = q.front();
		q.pop();
		for (int i = head[u]; ~i; i = nxt[i])
		{
			int v = to[i];
			if (w[i] && !d[v])
			{
				d[v] = d[u]+1;
				if (v == t) return 1;
				q.push(v);
			}
		}
	}
	return 0;
}
int dfs(int u,int limit)
{
	if (u == t) return limit;
	int flow = 0;
	for (int i = head[u]; ~i; i = nxt[i])
	{
		int v = to[i];
		if (w[i] && d[v] == d[u]+1)
		{
			int p = dfs(v,min(w[i],limit-flow));
			if (!p) d[v] = 0;
			flow += p;
			w[i] -= p;
			w[i^1] += p;
			if (flow == limit) return flow;
		}
	}
	return flow;
}
int Dinic()
{
	int ans = 0;
	while (bfs())
		ans += dfs(s,inf);
	return ans;
}
void build(int l,int r)
{
	if (l >= r) return;
	for (int i = 0; i <= cnt; i++)
		w[i] = init_w[i];
	s = a[l],t = a[r];
	int c = Dinic();
	Acc(s,t,c);
	int f = l-1,g = r+1;
	for (int i = l; i <= r; i++)
		if (d[a[i]]) tmp[++f] = a[i];
		else tmp[--g] = a[i];
	for (int i = l; i <= r; i++)
		a[i] = tmp[i];
	build(l,f);
	build(g,r);
}
void init(int u,int mmin,int root,int fa)
{
	f[root][u] = mmin;
	for (pair<int,int>i: vec[u])
		if (i.first != fa)
			init(i.first,min(mmin,i.second),root,u);
}
int main()
{
	memset(head,-1,sizeof head);
	cin >> n >> m;
	for (int i = 1; i <= m; i++)
	{
		cin >> u >> v;
		Add(u,v,1);
		Add(v,u,1);
	}
	for (int i = 0; i <= cnt; i++)
		init_w[i] = w[i];
	for (int i = 1; i <= n; i++)
		a[i] = i;
	build(1,n);
	for (int i = 1; i <= n; i++)
		init(i,inf,i,i);
	for (int i = 1; i <= n; i++)
		for (int j = i+1; j <= n; j++)
			sum += f[i][j];
	cout << sum/2;
	return 0;
}
```
