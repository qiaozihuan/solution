首先观察到最大减最小。

那么先将交易按代价排序。考虑最优的方案是进行一段区间的交易，因为如果不是的话，将中间部分也加上不会使代价之差增大。

考虑对于一个右端点，找到代价最小的合法左端点。当前状态合法，当树上存在 至少被 $k$ 个交易经过的 点。显然有单调性，如果当前状态合法，再加一次交易同样合法。双指针即可。那么要进行的操作即为树链加和求全局最大。

上树剖即可。

```cpp
#include<bits/stdc++.h>
using namespace std;
int n,m,k,t[200001],tg[200001],d[50001],f[50001],siz[50001],son[50001],dfn[50001],top[50001],ans;
vector<int>g[50001];
void dfs1(int u,int fa)
{
	d[u]=d[f[u]=fa]+(siz[u]=1);
	for(int&v:g[u])
	{
		if(v==fa)continue;
		dfs1(v,u);
		siz[u]+=siz[v];
		if(siz[v]>siz[son[u]])son[u]=v;
	}
}
void dfs2(int u,int fa)
{
	dfn[u]=++dfn[0];
	top[u]=fa;
	if(son[u])dfs2(son[u],fa);
	for(int&v:g[u])if(v!=f[u]&&v!=son[u])dfs2(v,v);
}
void pd(int p,int k)
{
	t[p]+=k;
	tg[p]+=k;
}
void pushdown(int p)
{
	pd(p<<1,tg[p]);
	pd(p<<1|1,tg[p]);
	tg[p]=0;
}
void update(int p,int cl,int cr,int x,int y,int k)
{
	if(x<=cl&&cr<=y)return pd(p,k);
	pushdown(p);
	int mid=cl+cr>>1;
	if(mid>=x)update(p<<1,cl,mid,x,y,k);
	if(mid<y)update(p<<1|1,mid+1,cr,x,y,k);
	t[p]=max(t[p<<1],t[p<<1|1]);
}
void mdf(int x,int y,int op)
{
	while(top[x]!=top[y])
	{
		if(d[top[x]]<d[top[y]])swap(x,y);
		update(1,1,n,dfn[top[x]],dfn[x],op);
		x=f[top[x]];
	}
	if(d[x]>d[y])swap(x,y);
	update(1,1,n,dfn[x],dfn[y],op);
}
int lca(int x,int y)
{
	while(top[x]!=top[y])
	{
		if(d[top[x]]<d[top[y]])swap(x,y);
		x=f[top[x]];
	}
	if(d[x]>d[y])swap(x,y);
	return x;
}
int dis(int x,int y){return d[x]+d[y]-(d[lca(x,y)]<<1)+1;}
struct trade_t
{
	int s,t;
	bool operator<(trade_t a)const{return dis(s,t)<dis(a.s,a.t);}
}a[10001];
signed main()
{
	scanf("%d%d%d",&n,&m,&k);
	for(int i=1,x,y;i<n;i++)
	{
		scanf("%d%d",&x,&y);
		g[x].push_back(y);
		g[y].push_back(x);
	}
	dfs1(1,0);
	dfs2(1,1);
	for(int i=1;i<=m;i++)scanf("%d%d",&a[i].s,&a[i].t);
	sort(a+1,a+m+1);
	ans=n;
	for(int i=1,j=1;i<=m;i++)
	{
		mdf(a[i].s,a[i].t,1);
		while(t[1]>=k)
		{
			ans=min(ans,dis(a[i].s,a[i].t)-dis(a[j].s,a[j].t));
			mdf(a[j].s,a[j].t,-1);
			++j;
		}
	}
	printf("%d\n",ans<n?ans:-1);
	return 0;
}
```
