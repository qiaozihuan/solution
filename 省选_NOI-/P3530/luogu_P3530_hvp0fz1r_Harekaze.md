边权只有 $0$ 和 $\pm 1$，这就意味着，当我们限定一个起点开始跑差分约束，这些点的相对起点差值会是连续的。即我们需要求一个集合 $S$ 中选择一个起点，与它相距最远的节点距离。那么我们确定一个起点 $st$ 后，就可以先用最短路跑出来每个节点可能的最大相对差值记在 $dis$ 里，那么集合 $S$ 里的 $dis$ 极差 $+1$ 就会是集合 $S$ 的种类数，因为这些点的相对起点差值会是连续的。

但是差分约束建出来的图可能不是强连通的。每个强连通分量之间是互不影响的，因此当我们算出来每个强连通分量的答案时，这是可以加起来的。

这就意味着我们需要在每个强连通分量中，以每一个节点都跑一遍最短路，那么可以直接全局跑一遍全源最短路，再在每一个强连通分量内部统计极差 $+1$ 即可。那么这样复杂度理应是 $O(n^3)$ 的。

当存在负环时，最短路差分约束无解，即存在一组 $u,v$，使得 $dis_{u,v}+dis_{v,u}<0$ 无解，即 $dis_{u,u}\leq dis_{u,v}+dis_{v,u}<0$，那么判断是否存在 $dis_{u,u}<0$ 则无解。
::::success[代码]
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=605,M=1e5+5,INF=1e9;
int n,m1,m2,ans,cnt,top,scc,stk[N],ins[N];
int dfn[N],low[N],dis[N][N];vector<int>bel[N];
void tarjan(int u)
{
	dfn[u]=low[u]=++cnt;
	stk[++top]=u,ins[u]=1;
	for(int v=1;v<=n;v++)
	{
		if(dis[u][v]>=2)continue;
		if(!dfn[v])
		{
			tarjan(v);
			low[u]=min(low[u],low[v]);
		}
		else if(ins[v])low[u]=min(low[u],dfn[v]);
	}
	if(dfn[u]==low[u])
	{
		int v;
		scc++;
		do
		{
			v=stk[top--];
			ins[v]=0,bel[scc].emplace_back(v);
		}while(v!=u);
	}
}
int main()
{
	scanf("%d%d%d",&n,&m1,&m2);
	for(int i=1;i<=n;i++)
	{
		for(int j=1;j<=n;j++)
		{
			if(i==j)dis[i][j]=0;
			else dis[i][j]=INF;
		}
	}
	for(int i=1;i<=m1;i++)
	{
		int a,b;
		scanf("%d%d",&a,&b);
		dis[a][b]=min(dis[a][b],1);
		dis[b][a]=min(dis[b][a],-1);
	}
	for(int i=1;i<=m2;i++)
	{
		int c,d;
		scanf("%d%d",&c,&d);
		dis[d][c]=min(dis[d][c],0);
	}
	for(int i=1;i<=n;i++)if(!dfn[i])tarjan(i);
	for(int k=1;k<=n;k++)
	{
		for(int i=1;i<=n;i++)
		{
			for(int j=1;j<=n;j++)
			{
				if(dis[i][k]==INF||dis[k][j]==INF)continue;
				dis[i][j]=min(dis[i][j],dis[i][k]+dis[k][j]);
			}
		}
	}
	for(int i=1;i<=n;i++)if(dis[i][i]<=-1)return printf("NIE\n"),0;
	for(int i=1;i<=scc;i++)
	{
		int sum=-INF;
		for(int u:bel[i])for(int v:bel[i])sum=max(sum,dis[u][v]);
		ans+=sum+1;
	}
	printf("%d\n",ans);
	return 0;
} 
```
::::
