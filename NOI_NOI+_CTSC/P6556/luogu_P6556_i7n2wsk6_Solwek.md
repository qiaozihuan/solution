神人比赛饭堂最久的一个题，最后还没调出来。

难点在于刻画连通块，显然考虑点边容斥，把连通块个数变成点数减边数。所以我们现在需要对于 $u$ 维护所有 $v$ 第二棵树上 $u$ 到 $v$ 路径在第一棵树上的点数减边数大小，点数可以在树上 dfs 的时候进行若干区间加维护，边数考虑第一棵树上每条边能贡献到的点对，发现也是若干个子树里的 $u$ 的区间加，那么直接线段树维护即可。

```cpp
#include<bits/stdc++.h> 
#define int long long
using namespace std;

const int N=100010;
vector<int>g[N],in[N],out[N];
int sz[N],dep[N],dfn[N],tim,ans,n;
int f[N][20],id[N],ex[N],ey[N]; 
void dfs1(int u,int fa){
	dep[u]=dep[fa]+1;
	f[u][0]=fa;
	for(int i=1;i<20;i++)f[u][i]=f[f[u][i-1]][i-1];
	sz[u]=1;
	dfn[u]=++tim;
	id[tim]=u;
	for(auto v:g[u]){
		if(v==fa)continue;
		dfs1(v,u);
		sz[u]+=sz[v];
	}
}
int tr[N<<2],cnt[N<<2],tag[N<<2];
void build(int l,int r,int p){
	tag[p]=0;
	if(l==r){
		tr[p]=dep[id[l]];
		cnt[p]=1;
		return;
	}
	int mid=(l+r)>>1;
	build(l,mid,p<<1);
	build(mid+1,r,p<<1|1);
	tr[p]=min(tr[p<<1],tr[p<<1|1]);
	if(tr[p<<1]==tr[p<<1|1])cnt[p]=cnt[p<<1]+cnt[p<<1|1];
	else if(tr[p<<1]<tr[p<<1|1])cnt[p]=cnt[p<<1];
	else cnt[p]=cnt[p<<1|1];
}
void updadd(int p,int v){
	tr[p]+=v;
	tag[p]+=v;
}
void pushdown(int p){
	updadd(p<<1,tag[p]);
	updadd(p<<1|1,tag[p]);
	tag[p]=0;
} 
void update(int l,int r,int p,int a,int b,int v){
	if(l>b||r<a)return;
	if(a<=l&&r<=b){
		updadd(p,v);
		return; 
	}
	pushdown(p);
	int mid=(l+r)>>1;
	update(l,mid,p<<1,a,b,v);
	update(mid+1,r,p<<1|1,a,b,v);
	tr[p]=min(tr[p<<1],tr[p<<1|1]);
	if(tr[p<<1]==tr[p<<1|1])cnt[p]=cnt[p<<1]+cnt[p<<1|1];
	else if(tr[p<<1]<tr[p<<1|1])cnt[p]=cnt[p<<1];
	else cnt[p]=cnt[p<<1|1];
}
int query(int l,int r,int p,int x){
	if(l==r)return tr[p];
	pushdown(p);
	int mid=(l+r)>>1;
	if(x<=mid)return query(l,mid,p<<1,x);
	return query(mid+1,r,p<<1|1,x);
}
void dfs2(int u,int fa){
	for(auto w:in[u]){
		int p=(w<0?1:-1),v=abs(w);
		update(1,n,1,dfn[v],dfn[v]+sz[v]-1,p);
	}
	for(auto v:out[u]){
		update(1,n,1,1,n,-1);
		update(1,n,1,dfn[v],dfn[v]+sz[v]-1,1);
	}
	if(tr[1]==1)ans+=cnt[1];
	for(auto v:g[u]){
		if(v==fa)continue;
		update(1,n,1,1,n,1);
		update(1,n,1,dfn[v],dfn[v]+sz[v]-1,-2);
		dfs2(v,u);
		update(1,n,1,1,n,-1);
		update(1,n,1,dfn[v],dfn[v]+sz[v]-1,2);
	}
	for(auto w:in[u]){
		int p=(w<0?1:-1),v=abs(w);
		update(1,n,1,dfn[v],dfn[v]+sz[v]-1,-p);
	}
	for(auto v:out[u]){
		update(1,n,1,1,n,1);
		update(1,n,1,dfn[v],dfn[v]+sz[v]-1,-1);
	}
}
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0);cout.tie(0);
	int T;
	cin>>T;
	while(T--){
		cin>>n;
		for(int i=1;i<n;i++)cin>>ex[i]>>ey[i]; 
		for(int i=1;i<n;i++){
			int u,v;
			cin>>u>>v;
			g[u].push_back(v);
			g[v].push_back(u);
		}
		tim=0;ans=0;
		dfs1(1,0);
		build(1,n,1);
		for(int i=1;i<n;i++){
			int u=ex[i],v=ey[i];
			if(dep[u]<dep[v])swap(u,v);
			if(dfn[v]<=dfn[u]&&dfn[u]<=dfn[v]+sz[v]-1){
				int x=u;
				for(int i=19;i>=0;i--){
					if(dep[f[x][i]]>dep[v])
						x=f[x][i];
				}
				out[u].push_back(x);
				update(1,n,1,dfn[u],dfn[u]+sz[u]-1,-1);
				in[x].push_back(-u);
			}else{
				in[u].push_back(v);
				in[v].push_back(u);
			}		
		}
		dfs2(1,0);
		cout<<(ans-n)/2+n<<'\n';
		for(int i=1;i<=n;i++)g[i].clear(),in[i].clear(),out[i].clear();
	}
    return 0;
}
```
