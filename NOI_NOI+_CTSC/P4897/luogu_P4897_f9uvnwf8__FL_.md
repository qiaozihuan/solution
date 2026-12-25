## 最小割树
我们先简单介绍一下最小割树的思想。

最小割树满足这样的一种性质：对于一张流量图的最小割树，**这张图上任意两点的最小割，等于最小割树上对应两点的最小割**。

这类题目一般伴有多组询问，如果我们已经得到了最小割树，就可以根据树的良好性质，$O(N^2)$ 进行预处理，然后 $O(1)$ 处理询问。

那么我们怎么得到最小割树呢？

过程是这样的：对于一张流量图，我们任取两个点 $s,t$，然后求 $s,t$ 之间的最小割 $c$。显然这时两个点不再连通，并且整个图被分为两部分，一部分与 $s$ 连通，另一部分不与 $s$ 连通。我们在树中（注意不是流量图）连一条 $(s,t)$ 的权为 $c$ 的双向边，然后将与 $s$ 连通的一部分点在 $s$ 那头递归建立最小割子树，另一部分点在 $t$ 那头建立最小割子树。这里运用的是分治思想。

尤其需要注意的是，每次求最小割时，都应在**流量图原图**上跑最大流。

于是我们得到了一棵最小割树。

这个思路的证明比较复杂，但是如果你将树的性质和“最小割要在原图上跑”这个问题联合起来想一想，应该能隐约想到它是正确的。至于其他可以自行查阅证明。

## 代码

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N = 505,M = 6005,inf = 1e15;
int n,m,x,y,z,s,t,Q,head[N],nxt[M],to[M],w[M],init_w[M],cnt=-1,d[N],a[N],temp[N],f[N][N];
vector<pair<int,int>>vec[N];
queue<int>q;
inline void add(int u,int v,int c) {nxt[++cnt] = head[u]; head[u] = cnt; to[cnt] = v; w[cnt] = c;}
inline void Add(int u,int v,int c) {add(u,v,c); add(v,u,0);}
inline void addvec(int u,int v,int c) {vec[u].push_back({v,c}); vec[v].push_back({u,c});}
bool bfs()
{
	while (!q.empty()) q.pop();
	memset(d,0,sizeof d);
	q.push(s);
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
		if (d[v] == d[u]+1 && w[i])
		{
			int p = dfs(v,min(limit-flow,w[i]));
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
	s = a[l],t = a[r];
	for (int i = 0; i <= cnt; i++)
		init_w[i] = w[i];
	int ans = Dinic();
	for (int i = 0; i <= cnt; i++)
		w[i] = init_w[i];
	addvec(s,t,ans);
	int tl = l-1,tr = r+1;
	for (int i = l; i <= r; i++)
	{
		if (d[a[i]]) temp[++tl] = a[i];
		else temp[--tr] = a[i];
	}
	for (int i = l; i <= r; i++)
		a[i] = temp[i];
	build(l,tl);
	build(tr,r);
}
void dfs_init(int u,int fa,int root,int mmin)
{
	f[root][u] = mmin;
	for (pair<int,int>i: vec[u])
		if (i.first != fa)
			dfs_init(i.first,u,root,min(mmin,i.second));
}
signed main()
{
	ios_base::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	memset(head,-1,sizeof head);
	cin >> n >> m;
	for (int i = 1; i <= m; i++)
	{
		cin >> x >> y >> z;
		Add(x,y,z);
		Add(y,x,z);
	}
	for (int i = 0; i <= n; i++)
		a[i] = i;
	build(0,n);
	for (int i = 0; i <= n; i++)
		dfs_init(i,i,i,inf);
	cin >> Q;
	while (Q--)
	{
		cin >> x >> y;
		cout << f[x][y] << '\n';
	}
	return 0;
}
```
推荐练习最小割树：[P4214 [CERC2015] Juice Junctions](https://www.luogu.com.cn/problem/P4214)
