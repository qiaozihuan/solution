树上无力回天，可以直接剖，$O(n\log^2n\log^2v)$，显然过不去。

观察发现树上距离大于 $\log v$ 的两个点答案肯定是 `Yes`，于是直接降到 $O(n\log^2v\log^2\log v)$，理论是 $2\times 10^9$ 过不去。

那就换种方式，既然都差分了那就直接放弃无力回天的方式，按着普通差分的方式，直接变成链的子树枚举暴力做，维护区间异或和 dfs 序暴力插入，树剖直接省了，线段树里面也不用维护线性基了，线性基也不用合并了，直接 $O(n\log^2v)$ 就可以了，也不用合并。

贴个代码吧。

```
#include<bits/stdc++.h>
using namespace std;
const int N=100005;
int n,q,idx,c[30],a[N],dfn[N],lst[N],fa[N][20],dep[N],xr[N<<2];
vector<int>g[N]; 
string op;
void dfs(int u,int co)
{
	dfn[u]=lst[u]=++idx;
	fa[u][0]=co;
	dep[u]=dep[co]+1;
	for(int i=1;i<20;i++)fa[u][i]=fa[fa[u][i-1]][i-1];
	for(int v:g[u])
	{
		if(v==co)continue;
		dfs(v,u);
		lst[u]=lst[v];
	}
}
int lca(int u,int v)
{
	while(dep[u]>dep[v])u=fa[u][__lg(dep[u]-dep[v])];
	while(dep[v]>dep[u])v=fa[v][__lg(dep[v]-dep[u])];
	if(u==v)return u;
	for(int i=19;~i;i--)if(fa[u][i]!=fa[v][i])
	{
		u=fa[u][i];
		v=fa[v][i];
	}
	return fa[u][0];
}
bool insert(int x)
{
	for(int i=29;~i;i--)if(x&(1ll<<i))
	{
		if(c[i])x^=c[i];
		else
		{
			c[i]=x;
			return 1;
		}
	}
	return 0;
}
void update(int u,int l,int r,int p,int w)
{
	if(p<l||p>r)return;
	xr[u]^=w;
	if(l==r)return;
	int mid=l+r>>1;
	update(u<<1,l,mid,p,w);
	update(u<<1|1,mid+1,r,p,w);
}
int query(int u,int l,int r,int L,int R)
{
	if(r<L||l>R)return 0;
	if(L<=l&&r<=R)return xr[u];
	int mid=l+r>>1;
	return query(u<<1,l,mid,L,R)^query(u<<1|1,mid+1,r,L,R);
}
int main()
{
	#ifndef ONLINE_JUDGE
	freopen("sword.in","r",stdin);
	freopen("sword.out","w",stdout);
	#endif
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	cin>>n>>q;
	for(int i=1;i<=n;i++)cin>>a[i];
	for(int i=1,u,v;i<n;i++)
	{
		cin>>u>>v;
		g[u].push_back(v);
		g[v].push_back(u);
	}
	dfs(1,0);
	for(int i=1,u,v,w,f;i<=q;i++)
	{
		cin>>op>>u>>v;f=1;
		if(op=="Update")
		{
			cin>>w;
			update(1,1,n,dfn[u],w);
			update(1,1,n,dfn[v],w);
			a[lca(u,v)]^=w;
		}
		else
		{
			w=lca(u,v);
			memset(c,0,sizeof(c));
			if(dep[u]+dep[v]-2*dep[w]>29)
			{
				cout<<"YES\n";
				continue;
			}
			while(u!=w){(f&=insert(a[u]^query(1,1,n,dfn[u],lst[u])));if(!f)break;u=fa[u][0];}
			while(v!=w){(f&=insert(a[v]^query(1,1,n,dfn[v],lst[v])));if(!f)break;v=fa[v][0];}
			if(f)f&=insert(a[w]^query(1,1,n,dfn[w],lst[w]));
			cout<<(f?"NO\n":"YES\n");
		}
	}
}
```
