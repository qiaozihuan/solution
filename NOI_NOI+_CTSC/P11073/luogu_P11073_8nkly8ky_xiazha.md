好题，考虑缩点后变成一个有向无环图，那么一个点若满足题目要求，则在拓扑序中，拓扑序比他小的点皆可到他，同时他可到所有拓扑序比他大的点。

考虑如何判断后者，你会发现当你按拓扑序从大到小依次加点时，若当前新加的点能到所有拓扑序比他大的点，当且仅当目前的图中只有他一个点入度为 $0$，若有多个，那么他走不到其他入度为 $0$ 的点。

而对于另一个条件的判断，考虑建反图，按照拓扑序小到大模仿刚才的操作搞一遍就行了。

这里代码有个可以简化的小细节，就是当你 ```tarjan``` 缩点后其实就是个逆拓扑序了，不用再跑一遍拓扑排序直接循环加点即可。

~~要是还有不理解的地方看看代码吧。~~


```
#include<bits/stdc++.h>
using namespace std;
int n,m,dfn[1000001],low[1000001],st[1000001],cnt,tot,top,vis[1000001],num[1000001],scc[1000001],ind1[1000001],ind2[1000001],vv[1000001],ans,h[1000001];
vector<int> g[1000001],g1[1000001],g2[1000001];
inline int read()
{
	int res=0;char c=getchar(),f=1;
	while(c<48||c>57){if(c=='-')f=0;c=getchar();}
	while(c>=48&&c<=57)res=(res<<3)+(res<<1)+(c&15),c=getchar();
	return f?res:-res;
}
void tarjan(int x)
{
	dfn[x]=low[x]=++tot;st[++top]=x;vis[x]=1;
	for(int y:g[x])
		if(!dfn[y]) tarjan(y),low[x]=min(low[x],low[y]);
		else if(vis[y]) low[x]=min(low[x],dfn[y]);
	if(low[x]==dfn[x])
	{
		int y=0;cnt++;
		do
		{
			y=st[top--];
			scc[y]=cnt;num[cnt]++;vis[y]=0;
		}while(y!=x);
	}
}
signed main()
{
	cin>>n>>m;
	for(int i=1;i<=m;i++)
	{
		int u,v;u=read();v=read();
		g[u].push_back(v);
	}
	for(int i=1;i<=n;i++)
		if(!dfn[i]) tarjan(i);
	for(int x=1;x<=n;x++)
		for(int y:g[x])
			if(scc[x]!=scc[y]&&h[y]!=x)
				g1[scc[x]].push_back(scc[y]),g2[scc[y]].push_back(scc[x]),h[y]=x;
	int now=0;
	for(int x=1;x<=cnt;x++)
	{
		now++;
		for(int y:g1[x])
			if(y<x)
			{
				if(ind1[y]==0) now--;
				ind1[y]++;
			}
		if(now>=2) vv[x]++;
	}
	now=0;
	for(int x=cnt;x>=1;x--)
	{
		now++;
		for(int y:g2[x])
			if(y>x)
			{
				if(ind2[y]==0) now--;
				ind2[y]++;
			}
		if(now>=2) vv[x]++;
	}
	for(int i=1;i<=cnt;i++)
		if(!vv[i]) ans+=num[i];
	cout<<ans;
	return 0;
}

```
