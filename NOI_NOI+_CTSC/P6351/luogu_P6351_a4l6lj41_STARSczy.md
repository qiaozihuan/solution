交一发完全平衡二叉树的题，严格单 log。

容易想到倒着做，将删除改为加入。

当图为一棵树，那么每条边都是一条割边。当在加入一条边时，这条边的两端点的路径都要变为非割边。容易想到当 u 到 v 中的每一条边都不是割边时，即可经过两条边不相交路径。

将不被询问的边，和被询问的边按照顺序加入生成树，即当这条边是连接两个不同连通块时加入树边，权值为零，否则将路径上的所有边边权设为一。

使用双 log 树剖完全可过此题，但是由于我们模拟赛的范围是 $10^6$，所以上述做法显然不行。可以使用完全平衡二叉树求解。

```cpp
#include<bits/stdc++.h>
#include<ext/pb_ds/assoc_container.hpp>
#include<ext/pb_ds/tree_policy.hpp>
#include<ext/rope>
#define rep(i,l,r) for(int i=(l),i##end=(r);i<=i##end;++i)
#define per(i,r,l) for(int i=(r),i##end=(l);i>=i##end;--i)
#define int long long
#define double long double
#define pii pair<int,int>
#define fi first
#define se second
#define pb push_back
#define rbtree(way) tree<way,null_type,less<way>,rb_tree_tag,tree_order_statistics_node_update>
using namespace std;
using namespace __gnu_cxx;
using namespace __gnu_pbds;
const int maxn=1e5+10,maxm=1e6+10,mod=998244353,inf=1e12;

int n,m,q,tid,u[maxn],v[maxn],fl[maxn],qs1[maxn],qs2[maxn],f[maxn],ans[maxn];
int ett,rt[maxn],ls[maxn],rs[maxn],a[maxn],s[maxn],hv[maxn];
int fa[maxn],sz[maxn],lt[maxn],hs[maxn],dep[maxn];
vector<int> e[maxn];
map<pii,int> t;
char opt[maxn];

int find(int x){return f[x]==x?x:f[x]=find(f[x]);}
void dfs(int x){
	sz[x]=1;
	for(int i:e[x]) if(i!=fa[x])
		fa[i]=x,dep[i]=dep[x]+1,dfs(i),sz[x]+=sz[i],sz[i]>sz[hs[x]]?hs[x]=i:0;
}
void dfs1(int x){
	!lt[x]?lt[x]=x:0,hs[x]?lt[hs[x]]=lt[x]:0;
	for(int i:e[x]) if(i!=fa[x]) dfs1(i);
}
int build(int l,int r){
	if(l>r) return 0;
	int x=++ett;
	return hv[x]=1+hv[ls[x]=build(l,(l+r>>1)-1)]+hv[rs[x]=build((l+r>>1)+1,r)],x;
}
void tradd(int x,int l,int r){
	if(l>r||!x) return;
	if(s[x]||r-l+1==hv[x]){
		a[x]=s[x]=1;
		return;
	}
	if(r<=hv[ls[x]]) tradd(ls[x],l,r);
	else if(l>hv[ls[x]]+1) tradd(rs[x],l-hv[ls[x]]-1,r-hv[ls[x]]-1);
	else tradd(ls[x],l,hv[ls[x]]),tradd(rs[x],1,r-hv[ls[x]]-1),a[x]=1;
	s[x]=a[x]&s[ls[x]]&s[rs[x]];
}
bool trquery(int x,int l,int r){
	if(l>r||!x||s[x]) return 1;
	if(r-l+1==hv[x]) return s[x];
	if(r<=hv[ls[x]]) return trquery(ls[x],l,r);
	else if(l>hv[ls[x]]+1) return trquery(rs[x],l-hv[ls[x]]-1,r-hv[ls[x]]-1);
	return trquery(ls[x],l,hv[ls[x]])&trquery(rs[x],1,r-hv[ls[x]]-1)&a[x];
}
void add(int u,int v){
	for(;lt[u]!=lt[v];dep[lt[u]]<dep[lt[v]]?swap(u,v),0:0,
		tradd(rt[lt[u]],1,dep[u]-dep[lt[u]]+1),u=fa[lt[u]]);
	dep[u]>dep[v]?swap(u,v),0:0,tradd(rt[lt[u]],dep[u]-dep[lt[u]]+2,dep[v]-dep[lt[v]]+1);
}
bool query(int u,int v){
	for(;lt[u]!=lt[v];u=fa[lt[u]]){
		dep[lt[u]]<dep[lt[v]]?swap(u,v),0:0;
		if(!trquery(rt[lt[u]],1,dep[u]-dep[lt[u]]+1)) return 0;
	}
	return dep[u]>dep[v]?swap(u,v),0:0,trquery(rt[lt[u]],dep[u]-dep[lt[u]]+2,dep[v]-dep[lt[v]]+1);
}

signed main(){
//	freopen("graph.in","r",stdin),freopen("graph.out","w",stdout);
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	cin>>n>>m>>q,s[0]=1;
	rep(i,1,n) f[i]=i;
	rep(i,1,m) cin>>u[i]>>v[i],u[i]>v[i]?swap(u[i],v[i]),0:0,t[{u[i],v[i]}]=i;
	rep(i,1,q) cin>>opt[i]>>qs1[i]>>qs2[i],opt[i]=='Z'?
		qs1[i]>qs2[i]?swap(qs1[i],qs2[i]),0:0,fl[qs1[i]=t[{qs1[i],qs2[i]}]]=1:0;
	rep(i,1,m) !fl[i]&&find(u[i])!=find(v[i])?
		e[u[i]].pb(v[i]),e[v[i]].pb(u[i]),f[f[u[i]]]=f[v[i]]:0;
	per(i,q,1) opt[i]=='Z'&&qs1[i]?find(u[qs1[i]])!=find(v[qs1[i]])?
		f[f[u[qs1[i]]]]=f[v[qs1[i]]],e[u[qs1[i]]].pb(v[qs1[i]]),e[v[qs1[i]]].pb(u[qs1[i]]),0:0:0;
	rep(i,1,n) !fa[i]?dfs(i),dfs1(i),0:0,f[i]=i;
	rep(i,1,n) if(!hs[i]) rt[lt[i]]=build(1,dep[i]-dep[lt[i]]+1);
	rep(i,1,m) !fl[i]?find(u[i])==find(v[i])?add(u[i],v[i]),0:f[f[u[i]]]=f[v[i]]:0;
	per(i,q,1) if(opt[i]=='P') ans[i]=find(qs1[i])==find(qs2[i])&&query(qs1[i],qs2[i]);
	else qs1[i]?find(u[qs1[i]])==find(v[qs1[i]])?
		add(u[qs1[i]],v[qs1[i]]),0:f[f[u[qs1[i]]]]=f[v[qs1[i]]]:0;
	rep(i,1,q) if(opt[i]=='P') cout<<(ans[i]?"TAK\n":"NIE\n");
	return 0;
}
```
