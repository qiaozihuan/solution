## 思路
首先我们需要知道最小生成树的一个性质：任意一条非树边的边权一定大于等于两个端点树上经过的所有边。

考虑这道题：要求字典序最小，那么一定是贪心从前往后给每条边赋尽量小的权值。

那么我们分类讨论枚举到的边：

* 该边为树边：直接给它赋当前最小的权值。

* 该边为非树边：先将它的两端点在树上经过的所有未赋值边赋值后再给它赋当前最小的权值（树上的赋值与上一点类似，按照编号从小到大即可）。

## 优化
直接暴力枚举是 $O(nm)$ 的，显然不行，考虑优化。

因为每一条树边只会赋值一次，因此我们完全可以先处理出所有的树边是直接赋值还是在那一条非树边中赋值。

由于非树边赋值是一条路径，我们自然可以想到树剖，那么问题就变成了给路径上的边赋值，求每条边所赋的值中的最小值（也就是最先被哪条非树边遍历到）。

复杂度 $O(m\log^2 n)$，但非树边实际只有 $(m-n)$ 条，跑得很快。

## 代码
``` cpp
#include<bits/stdc++.h>
using namespace std;
const int N=5e5+10;
#define mid ((l+r)>>1)
#define ls (p<<1)
#define rs (p<<1|1)
#define lson ls,l,mid
#define rson rs,mid+1,r
int col[N],cnt,tot,n,m,fa[N],dep[N],top[N],dfn[N],tim,siz[N],son[N];
int mn[N<<2],tag[N<<2];
vector<int> s[N];
struct edge{int u,v,c;}e[N];
vector<int> g[N];
void dfs1(int u,int f){
	fa[u]=f,dep[u]=dep[f]+1,siz[u]=1,son[u]=0;
	for(auto v:g[u]){
		if(v==f) continue;
		dfs1(v,u);
		siz[u]+=siz[v];
		if(siz[son[u]]<siz[v]) son[u]=v;
	}
}
void dfs2(int u,int t){
	top[u]=t,dfn[u]=++tim;
	if(son[u]) dfs2(son[u],t);
	for(auto v:g[u]){
		if(v==fa[u]||v==son[u]) continue;
		dfs2(v,v);
	}
}
void add(int p,int v){
	mn[p]=min(mn[p],v);
	tag[p]=min(tag[p],v);	
}
void pushup(int p){mn[p]=min(mn[ls],mn[rs]);}
void pushdown(int p){
	if(tag[p]!=1e9){
		add(ls,tag[p]),add(rs,tag[p]);
		tag[p]=1e9;
	}
}
void update(int p,int l,int r,int L,int R,int v){
	if(L>R) return;
	if(L<=l&&r<=R){add(p,v);return;}
	pushdown(p);
	if(L<=mid) update(lson,L,R,v);
	if(R>mid) update(rson,L,R,v);
	pushup(p);
}
int query(int p,int l,int r,int x){
	if(l==r) return mn[p];
	pushdown(p);
	if(x<=mid) return query(lson,x);
	else return query(rson,x);
}
void build(int p,int l,int r){
	mn[p]=tag[p]=1e9;
	if(l==r) return;
	build(lson),build(rson);
}
void modify(int x,int y,int v){
	while(top[x]!=top[y]){
		if(dep[top[x]]<dep[top[y]]) swap(x,y);
		update(1,1,n,dfn[top[x]],dfn[x],v);
		x=fa[top[x]];
	}
	if(dep[x]>dep[y]) swap(x,y);
	update(1,1,n,dfn[x]+1,dfn[y],v);
}
int main(){
	cin>>n>>m;
	for(int i=1;i<=m;i++){cin>>e[i].u>>e[i].v;e[i].c=0;}
	for(int i=1;i<n;i++){
		int x;cin>>x;e[x].c=1;
		g[e[x].u].push_back(e[x].v),g[e[x].v].push_back(e[x].u);
	}
	dfs1(1,0);
	dfs2(1,1);
	build(1,1,n);
	for(int i=1;i<=m;i++) if(!e[i].c) modify(e[i].u,e[i].v,i);
	for(int i=1;i<=m;i++){
		if(e[i].c){
			if(dep[e[i].u]<dep[e[i].v]) swap(e[i].u,e[i].v);
			int x=query(1,1,n,dfn[e[i].u]);
			if(x!=1e9) s[x].push_back(i);
		}	
	}
	for(int i=1;i<=m;i++){
		if(e[i].c){if(!col[i]) col[i]=++tot;}
		else{
			for(auto v:s[i]) if(!col[v]) col[v]=++tot;
			col[i]=++tot;
		}
	}
	for(int i=1;i<=m;i++) cout<<col[i]<<" ";
	return 0;
}
```
