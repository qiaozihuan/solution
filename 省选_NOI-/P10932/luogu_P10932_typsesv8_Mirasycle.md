仙人掌两点距离板子题。

仙人掌分为点仙人掌和边仙人掌，分别代表每个点/每条边都属于至多一个简单环之中。其中所有的点仙人掌都是边仙人掌。

对于边仙人掌常用的处理手段是建立圆方树。对于点仙人掌可以简单点，我们求一遍点双就行了，每个点双的内部都是一个环或者孤立点。

我们对于每个环都建立一个方点，环上的所有点作为圆点呈菊花状连向方点。和广义圆方树的区别，就是广义圆方树是圆方相间，而圆方树则是圆圆之间可以连边的，方方之间无边。

这里用 tarjan 边双来求圆方树，问题是一个边双内可能有多个简单环，所以需要一些方法处理。

首先是圆圆之间的边。

显然每个边双都有一个"根"节点，也就是那个 $low_v> dfn_u$ 的点 $v$，注意不是 $u$。遇到这种 $(u,v)$ 的时候要连上两个圆点之间的边 $(u,v,w)$。

然后是对于一个环建立方点连边。

一般求边双，就是不经过割边而将联通块内的所有点都加入边双，不过这里需要处理多个环的问题，我们记录进入边，从 $u$ 点开始寻找以该点为根的边双，我们找其儿子 $v$，满足 $dfn_v>dfn_u$ 且进入 $v$ 的边不是 $(u,v)$，进行回溯，直到再次回到 $u$ 点，我们就找到了一个环。

找到环之后就可以建立圆方树了，新建一个方点，把所有环上点连上去即可。

下面需要解决设计边权的问题

我们需要对于圆方树上的边设计边权。按照上文中的方法找到环之后，将方点记为 $c$，对于边 $(u,c)$ 其权值为 $0$，对于其余环上点 $x$，$(c,x)$ 其边权为 $(u,x)$ 之间的最短距离，由于是环上行走最短距离所以就是正反两种距离取 $\min$。

对于 $(u,v)$ 距离就是先求一个在圆方树上的 $\rm LCA$，如果该点为圆点那就直接是树上两点距离。如果是方点需要找到环上的两个进入点，然后顺反距离取 $\min$。进入点就是倍增 lca 的过程中最后两个点。


```cpp
#include<bits/stdc++.h>
#define pb emplace_back
#define fi first
#define se second
#define mp make_pair
using namespace std;
typedef long long ll;
const int maxn=2e4+10;
const int maxlog=16;
void cmax(int &x,int y){ x=x>y?x:y; }
void cmin(int &x,int y){ x=x<y?x:y; }
vector<pair<int,int> > G[maxn]; vector<pair<int,ll> > E[maxn]; 
int pa[maxlog][maxn],n,m,q,ID,tot=0;
int dfn[maxn],low[maxn],from[maxn],fw[maxn];
ll s[maxn],dis[maxn],sc[maxn]; int dep[maxn];
void build(int x,int y,int z){
	ll sum=z;
	for(int u=y;u!=x;u=from[u]){ s[u]=sum; sum+=fw[u]; }
	E[x].pb(++ID,0); s[x]=sc[x]=sum;
	for(int u=y;u!=x;u=from[u])
		E[ID].pb(u,min(s[u],sum-s[u])),sc[u]=sum;
}
void tarjan(int u,int fa){
	dfn[u]=low[u]=++tot;
	for(auto z:G[u]){
		int v=z.fi,w=z.se;
		if(!dfn[v]){
			from[v]=u; fw[v]=w; tarjan(v,u);
			low[u]=min(low[u],low[v]);
			if(low[v]>dfn[u]) E[u].pb(v,w);
		}else if(v!=fa) low[u]=min(low[u],dfn[v]);
	}
	for(auto z:G[u]){
		int v=z.fi,w=z.se;
		if(dfn[v]>dfn[u]&&from[v]!=u) build(u,v,w);
	}
}
void dfs(int u,int fa){
	pa[0][u]=fa; dep[u]=dep[fa]+1;
	for(int k=1;k<maxlog;k++) pa[k][u]=pa[k-1][pa[k-1][u]];
	for(auto z:E[u]){
		int v=z.fi; ll w=z.se;
		if(v==fa) continue;
		dis[v]=dis[u]+w; dfs(v,u);
	}
}
int A,B;
int lca(int u,int v){
	if(dep[u]<dep[v]) swap(u,v);
	for(int k=0;k<=15;k++)
		if((dep[u]-dep[v])>>k&1) u=pa[k][u];
	if(u==v) return u;
	for(int k=15;k>=0;k--)
		if(pa[k][u]!=pa[k][v]) u=pa[k][u],v=pa[k][v];
	A=u; B=v; return pa[0][u];
}
int main(){
	ios::sync_with_stdio(false); cin.tie(0); cout.tie(0);
	cin>>n>>m>>q; ID=n;
	for(int i=1;i<=m;i++){
		int u,v,w; cin>>u>>v>>w;
		G[u].pb(v,w); G[v].pb(u,w);
	}
	tarjan(1,0); dfs(1,0);
	for(int i=1;i<=q;i++){
		int u,v; cin>>u>>v;
		int L=lca(u,v);
		if(L<=n) cout<<dis[u]+dis[v]-2*dis[L]<<"\n";
		else{
			ll d1=abs(s[A]-s[B]); d1=min(d1,sc[A]-d1);
			cout<<dis[u]+dis[v]-dis[A]-dis[B]+d1<<"\n";
		}
	}
	return 0;
}
```
