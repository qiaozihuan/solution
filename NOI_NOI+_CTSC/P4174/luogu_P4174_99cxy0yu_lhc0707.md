我们发现这个题计算答案时可以用总的收益减去最小代价，二最小代价相当于不要的收益和耗费的代价的总和，于是我们想到了[太空飞行计划问题](https://www.luogu.com.cn/problem/P2762)，类比一下容易想到将用户群看作二分图中的一部分，每个点的点权是建立用户群的贡献；将通讯中转站看成二分图中的另一部分，每个点的点权为 $-p_i$，这样我们得到了一个二分图上的最大权闭合子图问题，于是我们有建边：

1. 建立源点 $s$ 与汇点 $t$，用户群连 $s$，容量设为 $C_i$，中转站连 $t$，容量设为 $p_i$。
2. 对于每个有依存关系的用户群和中转站，从用户群向中转站连边，容量为正无穷。

然后我们跑一边网络最大流，根据最大流最小割定理，就可以求出答案。

代码：

```cpp
#include<iostream>
#include<cstring>
#include<cstdio>
#include<queue>
using namespace std;
const int N=600005,INF=1e9;
int n,m,p[N],head[N],tot=1,s,t;
struct edge{
	int v,w,nxt;
}e[N<<1];
inline void add(int u,int v,int w)
{
	e[++tot].v=v,e[tot].w=w;
	e[tot].nxt=head[u],head[u]=tot;
}
inline void addedge(int u,int v,int w){add(u,v,w),add(v,u,0);}
queue<int> q;
int dis[N],cur[N],sum;
bool bfs()
{
	for(int i=1;i<=t;i++)dis[i]=-1;
	dis[s]=0;q.push(s);
	while(!q.empty())
	{
		int u=q.front();q.pop();
		for(int i=head[u];i;i=e[i].nxt)
		{
			int v=e[i].v;
			if(e[i].w&&dis[v]==-1)
			{
				dis[v]=dis[u]+1;
				q.push(v);
			}
		}
	}
	return dis[t]!=-1;
}
int dfs(int u,int minf)
{
	if(u==t||!minf) return minf;
	int flow=0,f;
	for(int i=cur[u];i;i=e[i].nxt)
	{
		int v=e[i].v;cur[u]=i;
		if(dis[v]==dis[u]+1&&e[i].w&&(f=dfs(v,min(minf,e[i].w))))
		{
			e[i].w-=f,e[i^1].w+=f,minf-=f,flow+=f;
			if(!minf) return flow;
		}
	}
	return flow;
}
inline int dinic()
{
	int maxflow=0;
	while(bfs())
	{
		for(int i=1;i<=t;i++)cur[i]=head[i];
		maxflow+=dfs(s,INF);
	}
	return maxflow;
}
int main()
{
	cin.tie(0)->sync_with_stdio(false);
	cout.tie(0);	
	cin>>n>>m; s=n+m+1,t=n+m+2; 
	for(int i=1;i<=n;i++) 
	{
		cin>>p[i];
		addedge(i+m,t,p[i]);
	}
	for(int i=1;i<=m;i++)
	{
		int u,v,w;cin>>u>>v>>w;sum+=w;
		addedge(i,u+m,INF),addedge(i,v+m,INF),addedge(s,i,w);
	}
	int ans=dinic();
	cout<<sum-ans;
	return 0;
}
```
