# [P14545 [IO 2024 #3] 安全航行](https://www.luogu.com.cn/problem/P14545)
## Description
给定一个 $n$ 个点 $m$ 条边的有边权无向连通图。  

每条边的边权范围是 $[1,10^9]$。

对于每一条边，求出如果想让这条边在一个最小生成树中，这条边的边权最大能被修改为多少。
## Solution
先拉出来一个最小生成树，然后分别考虑树边和非树边。

对于一条树边 $(u,v,w)$，一定会替换它的非树边 $(x,y,z)$ 需要满足 路径 $(u,v)$ 在路径 $(x,y)$ 上，并且 $z<w$。  
所以只要让 $w'=\min_{(u,v,w) \in path(x,y)}z$ 即可。  
直接维护每一条边的答案，初始都为 $10^9$。  
对于每一条非树边，将路径 $(x,y)$ 上的所有边对 $z$ 取 $\min$ 即可。  

对于一条非树边 $(x,y,z)$，其可以替换的树边 $(u,v,w)$ 都在路径 $(x,y)$ 上，并且需要满足 $w \geq z$。  
所以只要让 $z'=\max_{(u,v,w) \in path(x,y)}w$ 即可。  
相当于维护路径最大边权。

上面两种操作都可以用全局平衡二叉树做，复杂度 $O(m \log n)$。


显然有 $m \geq n-1$，总时间复杂度 $O(m \log m)$，空间复杂度 $O(m)$。

## Code
```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define rep(a,b,c) for(int a=(b);a<=(c);++a)
#define per(a,b,c) for(int a=(b);a>=(c);--a)
const int N=1e5+5,M=4e5+5;
int n,m;
struct edge{int u,v,w;}e[M];
int id[M];
int se[N];
int find(int x){
	return x==se[x]?x:se[x]=find(se[x]);
}
vector <pair<int,int>> g[N];
int fa[N],dep[N],sz[N],son[N];
int wt[N];
void dfs1(int u,int pr){
	fa[u]=pr;
	dep[u]=dep[pr]+1;
	sz[u]=1;
	for(auto [v,w]:g[u]) if(v!=pr){
		wt[v]=w;
		dfs1(v,u);
		sz[u]+=sz[v];
		if(sz[son[u]]<sz[v]) son[u]=v;
	}
}
struct node{
	int lson,rson;
	int mid;
	int mx,mn;
}t[N<<1];
int rt[N],tot;
#define ls t[p].lson
#define rs t[p].rson
#define mi t[p].mid
int nod[N],cnt;
int build(int l,int r){
	int p=++tot;
	t[p].mn=1e9;
	if(l==r){
		int u=nod[l];
		mi=u;
		t[p].mx=wt[u];
		return p;
	}
	int L=l,R=r;
	while(L<R){
		int mid=(L+R)>>1;
		if(2*(sz[nod[l]]-sz[nod[mid+1]])<sz[nod[l]]-sz[nod[r+1]]) L=mid+1;
		else R=mid;
	}
	if(L==r) --L;
	mi=L;
	ls=build(l,L),rs=build(L+1,r);
	t[p].mx=max(t[ls].mx,t[rs].mx);
	return p;
}
int len[N],pos[N],top[N];
void dfs2(int u){
	for(int x=u;x;x=son[x]) for(auto [y,w]:g[x]) if(y!=fa[x]&&y!=son[x]) dfs2(y);
	cnt=0;
	for(int x=u;x;x=son[x]) nod[++cnt]=x,pos[x]=cnt;
	nod[cnt+1]=0;
	int root=build(1,cnt);
	for(int x=u;x;x=son[x]) rt[x]=root,top[x]=u,len[x]=cnt;
}
void upd(int p,int pl,int pr,int l,int r,int x){
	if(l<=pl&&pr<=r){
		t[p].mn=min(t[p].mn,x);
		return;
	}
	if(l<=mi) upd(ls,pl,mi,l,r,x);
	if(r>mi) upd(rs,mi+1,pr,l,r,x);
}
int qmx(int p,int pl,int pr,int l,int r){
	if(l<=pl&&pr<=r) return t[p].mx;
	int res=0;
	if(l<=mi) res=max(res,qmx(ls,pl,mi,l,r));
	if(r>mi) res=max(res,qmx(rs,mi+1,pr,l,r));
	return res;
}
int qmn(int u){
	int p=rt[u],pl=1,pr=len[u],x=pos[u],res=1e9;
	while(pl!=pr){
		res=min(res,t[p].mn);
		x<=mi?(pr=mi,p=ls):(pl=mi+1,p=rs);
	}
	return min(res,t[p].mn);
}
void chkmn(int u,int v,int x){
	while(top[u]!=top[v]){
		if(dep[top[u]]<dep[top[v]]) swap(u,v);
		upd(rt[u],1,len[u],1,pos[u],x);
		u=fa[top[u]];
	}
	if(u!=v) upd(rt[u],1,len[u],min(pos[u],pos[v])+1,max(pos[u],pos[v]),x);
}
int pmx(int u,int v){
	int res=0;
	while(top[u]!=top[v]){
		if(dep[top[u]]<dep[top[v]]) swap(u,v);
		res=max(res,qmx(rt[u],1,len[u],1,pos[u]));
		u=fa[top[u]];
	}
	if(u!=v) res=max(res,qmx(rt[u],1,len[u],min(pos[u],pos[v])+1,max(pos[u],pos[v])));
	return res;
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin>>n>>m;
	rep(i,1,m){
		int u,v,w;
		cin>>u>>v>>w;
		e[i]={u,v,w};
		id[i]=i;
	}
	sort(id+1,id+m+1,[](int i,int j){return e[i].w<e[j].w;});
	rep(u,1,n) se[u]=u;
	rep(i,1,m){
		auto [u,v,w]=e[id[i]];
		if(find(u)==find(v)) continue;
		g[u].push_back({v,w});
		g[v].push_back({u,w});
		se[find(u)]=find(v);
	}
	dfs1(1,0);
	dfs2(1);
	rep(i,1,m){
		auto [u,v,w]=e[i];
		if(fa[u]!=v&&fa[v]!=u) chkmn(u,v,w);
	}
	rep(i,1,m){
		auto [u,v,w]=e[i];
		if(fa[u]!=v&&fa[v]!=u) cout<<pmx(u,v)<<'\n';
		else cout<<qmn(fa[u]==v?u:v)<<'\n';
	}
	return 0;
}
```
