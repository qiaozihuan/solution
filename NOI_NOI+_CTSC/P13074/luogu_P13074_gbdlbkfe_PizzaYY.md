感谢 @[Miss_SGT](https://www.luogu.com.cn/user/705012) 提供做法。

## 思路

首先我们只需要关心字符串现在包含哪些字符，而不关心字符在具体的哪个位置。所以字符串可以被扔掉。

考虑建图，把字符 $x$ 全部替换为字符 $y$ 的操作变成一条从 $x$ 连向 $y$ 的有向边。定义 $x$ 为黑点表示字符串中有 $x$，反之为白点。

那么操作的本质就是若 $x$ 是黑点，那么操作后 $x$ 会变为白点，$y$ 会变为黑点。若 $y$ 原来就是黑点相当于发生了一次合并，此时就会少一个字符。

在图上，黑点 $x$ 肯定会经过一条路径最后到达点 $y$，但是对于一个 $y$ 来说可能会有很多个 $x$ 到达他，这样相当于合并了。考虑对 $y$ 只留下一个 $x$，建立一个新的二分图，此时可以看作左部点 $x$ 和右部点 $y$ 匹配。$x,y$ 可以匹配当且仅当在原图中 $x$ 可以到达 $y$（注意，$x$ 和 $x$ 匹配也是合法的）。最后的字符个数就是匹配个数。

发现，只要是这样的匹配，最后一定可以取到这个答案。证明如下：

> 设两个黑点 $x_1,x_2$ 分别到了 $y_1,y_2$。若 $x_2$ 不在 $x_1\to y_1$ 上，显然不会有问题。否则若 $y_2$ 不在 $x_1\to y_1$ 上，我们可以先把 $x_2$ 挪到 $y_2$，再去动 $x_1$。若 $y_2$ 在 $x_1\to y_1$ 上，那么 $x_2$ 一定可以到 $y_1$，$x_1$ 一定可以到 $y_2$，此时可以交换 $y_1,y_2$，对匹配个数没有影响。
>
> 若原图是一个拓扑图，那么挪动的先后顺序一定不会有矛盾。不是拓扑图的情况我们在以后讨论。

接下来考虑每条边必须经过一次的限制。当我们取到最大匹配时，若原图是一个拓扑图，显然我们没有和别的点匹配的黑点要么是一个出度为 $0$ 的点，要么会在至少一个黑点的挪动路径上。也就是说，所有有出度的点都至少存在一个时刻为白点，当其为白点时操作它的出边即可。

那如果不是拓扑图呢？

对于一个环来说，若环上存在一个白点，那么我们可以控制这个白点在环上转一圈，并将所有的点的出边都操作一次。否则，必须让环上的点往下移，或者自己合并环上的相邻两个点。这样都会空出来一个白点。最后让那些不下放的 $i$ 和右部点的 $i$ 匹配（实际上可以在分量内部随便匹配，因为这样不影响个数，所以正常连边即可）。

这启发我们对原图缩强连通分量。仍然考虑匹配。按照拓扑序从大到小遍历缩点后的图。

对于当前这个强连通分量，若不是满的或者是大小为一的叶子，那么就正常匹配。否则，我们优先考虑不合并的情况，那么分量内部存在一个往这个分量之外的匹配。我们可以枚举分量内部的点 $p$，只建立 $p$ 到分量外部匹配的边。若此时有新增的匹配，那么就可以将 $p$ 下放，左部点 $p$ 不能和分量内部的点匹配，其他点正常。如果没有找到这样的 $p$，就随便选一个分量内部的点 $p'$，让这个点变为白点，左部点 $p'$ 不能有任何的匹配，其他点正常。

二分图匹配使用网络流即可。由于点数非常少，所以可以轻松通过。

## 代码

```cpp
#include<bits/stdc++.h>
using namespace std;
int id[256];
const int N = 70;
int n = 62,m,du[N];bool ok[N],d[N][N];
string str;
vector<int> g[N],_g[N];
int dfn[N],low[N],idx,stk[N],top,scc[N],c;
bool inc[N];
void dfs(int u)
{
	dfn[u] = low[u] = ++idx,stk[++top] = u,inc[u] = 1;
	for(auto v:g[u])
	{
		if(!dfn[v])
		{
			dfs(v);
			low[u] = min(low[u],low[v]);
		}
		else if(inc[v]) low[u] = min(low[u],dfn[v]);
	}
	if(dfn[u]==low[u])
	{
		c++;
		while(stk[top]!=u)
			inc[stk[top]] = 0,scc[stk[top]] = c,top--;
		inc[u] = 0,scc[u] = c,top--;
	}
}
int s,t,cnt = 1,head[N<<1],to[N*N*2],nxt[N*N*2],fl[N*N*2];
inline void add(int x,int y,int z)
{
    nxt[++cnt] = head[x];
    head[x] = cnt;
    to[cnt] = y,fl[cnt] = z;
    nxt[++cnt] = head[y];
    head[y] = cnt;
    to[cnt] = x,fl[cnt] = 0;
}
int dis[N<<1],now[N<<1];
inline bool bfs()
{
    for(int i = s;i<=t;i++) dis[i] = -1;
    queue<int> q;
    q.push(s);
    dis[s] = 0;
    now[s] = head[s];
    while(!q.empty())
	{
	    int u = q.front();q.pop();
	    for(int i = head[u];i;i = nxt[i])
		{
		    int v = to[i];
		    if(fl[i]>0&&dis[v]==-1)
			{
			    q.push(v);
			    dis[v] = dis[u]+1,now[v] = head[v];
			    if(v==t) return 1;
			}
		}
	}
    return 0;
}
int dfs(int u,int s)
{
    if(u==t) return s;
    int k,res = 0;
    for(int i = now[u];i;i = nxt[i])
	{
	    if(!s) break;	
	    int v = to[i];
	    now[u] = i;
	    if(fl[i]>0&&dis[v]==dis[u]+1)
		{
		    k = dfs(v,min(s,fl[i]));
		    if(k==0) dis[v] = 2e9;
		    fl[i]-=k,fl[i^1]+=k,res+=k,s-=k;
		} 
	}
    return res;
}
inline void solve()
{
	idx = c = 0,cnt = 1;
	for(int i = 0;i<=2*n+1;i++) head[i] = 0;
	for(int i = 1;i<=n;i++)
	{
		du[i] = ok[i] = dfn[i] = 0,g[i].clear(),_g[i].clear();
		for(int j = 1;j<=n;j++) d[i][j] = 0;
		d[i][i] = 1;
	}
	cin>>str;
	for(auto i:str) ok[id[i]] = 1;
	cin>>m;
	for(int i = 1;i<=m;i++)
	{
		char u,v;
		cin>>u>>v;
		g[id[u]].push_back(id[v]);
		d[id[u]][id[v]] = 1;
	}
	for(int k = 1;k<=n;k++)
		for(int i = 1;i<=n;i++)
			for(int j = 1;j<=n;j++)
				d[i][j]|=(d[i][k]&d[k][j]);
	for(int i = 1;i<=n;i++)
		if(!dfn[i]) dfs(i);
	for(int i = 1;i<=n;i++)
		for(auto j:g[i])
			if(scc[i]!=scc[j]) _g[scc[j]].push_back(scc[i]),du[scc[i]]++;
	queue<int> q;
	s = 0,t = 2*n+1;
	for(int i = 1;i<=n;i++) add(s,i,1),add(i+n,t,1);
	for(int i = 1;i<=n;i++)
		if(!du[i]) q.push(i);
	int res = 0;
	while(!q.empty())
	{
		int u = q.front();q.pop();
		bool fl = 1,out = 0;
		for(int i = 1;i<=n;i++)
			if(scc[i]==u) fl&=ok[i],out|=(g[i].size()>=1);
		int p = 0;
		if(fl&&out)
		{
			for(int i = 1;i<=n;i++)
			{
				if(scc[i]!=u) continue;
				for(int j = 1;j<=n;j++)
					if(d[i][j]&&scc[i]!=scc[j]) add(i,j+n,1);
				bool fl = 0;
				while(bfs()) res+=dfs(s,2e9),fl = 1;
				if(fl)
				{
					p = i;
					break;
				}
			}
			if(!p)
			{
				for(int i = 1;i<=n;i++)
					if(scc[i]==u)
					{
						p = i;
						break;
					}
			}
			else
			{
				for(int i = p+1;i<=n;i++)
				{
					if(scc[i]!=u) continue;
					for(int j = 1;j<=n;j++)
						if(d[i][j]&&scc[i]!=scc[j]) add(i,j+n,1);
				}
			}
			for(int i = 1;i<=n;i++)
			{
				if(scc[i]!=u) continue;
				if(i!=p)
				{
					for(int j = 1;j<=n;j++)
						if(scc[j]==u) add(i,j+n,1);
				}
			}
		}
		else
		{
			for(int i = p+1;i<=n;i++)
			{
				if(scc[i]!=u||!ok[i]) continue;
				for(int j = 1;j<=n;j++)
					if(d[i][j]&&ok[i]) add(i,j+n,1);
			}
		}
		while(bfs()) res+=dfs(s,2e9);
		for(auto v:_g[u])
		{
			du[v]--;
			if(!du[v]) q.push(v);
		}
	}
	cout<<res<<'\n';
}
signed main()
{
//	freopen(".in","r",stdin);
//	freopen(".out","w",stdout);
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	int cnt = 0;
	for(int i = 'a';i<='z';i++) id[i] = ++cnt;
	for(int i = 'A';i<='Z';i++) id[i] = ++cnt;
	for(int i = '0';i<='9';i++) id[i] = ++cnt;
	int T;cin>>T;
	for(int _ = 1;_<=T;_++) cout<<"Case #"<<_<<": ",solve();
	return 0;
}
```
