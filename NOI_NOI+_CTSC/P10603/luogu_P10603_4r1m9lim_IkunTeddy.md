# 题目大意

带修树上邻域问题，优先考虑点分树。

在修改和查询爬点分祖先链查询或更新即可。由于查询的信息是一个区间信息，所以线段树维护即可。

思路比较简单，代码注意一下细节即可。

时间复杂度 $O(n\log^2{n})$。

# Code

```cpp
#include<bits/stdc++.h>
using namespace std;
//
const int maxn=2e5+10;
int n,m;
struct Edge{
	int v,next;
}edge[maxn<<1];
int head[maxn],tot;
void add_edge(int u,int v){
	edge[++tot].v=v;
	edge[tot].next=head[u];
	head[u]=tot;
}
int fa[maxn],dfn[maxn],dep[maxn],Log[maxn],st[maxn][20];
void dfs(int u,int f){
	fa[u]=f;
	dep[u]=dep[fa[u]]+1;
	dfn[u]=++dfn[0];
	for(int i=head[u];i;i=edge[i].next){
		int v=edge[i].v;
		if(v==fa[u])continue ;
		dfs(v,u);
	}
}
int get(int x,int y){return dfn[x]<dfn[y]?x:y;}
void init_ST(){
	Log[0]=-1;
	for(int i=1;i<=n;i++)Log[i]=Log[i>>1]+1;
	for(int i=1;i<=n;i++)st[dfn[i]][0]=fa[i];
	for(int j=1;j<=Log[n];j++){
		for(int i=1;i+(1<<j)-1<=n;i++){
			st[i][j]=get(st[i][j-1],st[i+(1<<j-1)][j-1]);
		}
	}
}
int LCA(int x,int y){
	if(x==y)return x;
	if(dfn[x]>dfn[y])swap(x,y);
	int l=dfn[x]+1,r=dfn[y],k=Log[r-l+1];
	return get(st[l][k],st[r-(1<<k)+1][k]);
}
int dist(int x,int y){return dep[x]+dep[y]-2*dep[LCA(x,y)];}
//
int rt,sz[maxn],mxsz[maxn],vis[maxn];
void findrt(int u,int fa,int all){
	sz[u]=1,mxsz[u]=0;
	for(int i=head[u];i;i=edge[i].next){
		int v=edge[i].v;
		if(v==fa||vis[v])continue ;
		findrt(v,u,all);
		mxsz[u]=max(mxsz[u],sz[v]);
		sz[u]+=sz[v];
	}
	mxsz[u]=max(mxsz[u],all-sz[u]);
	if(mxsz[u]<mxsz[rt])rt=u;
}
void build(int u){
	vis[u]=1;
	for(int i=head[u];i;i=edge[i].next){
		int v=edge[i].v;
		if(vis[v])continue ;
		rt=0;
		findrt(v,0,sz[v]);
		fa[rt]=u;
		build(rt);
	}
}
//
struct node{
	int ls,rs;
	int s;
}tree[maxn*60];
int rt1[maxn],rt2[maxn],nodecnt;
void pushup(int v){
	tree[v].s=tree[tree[v].ls].s+tree[tree[v].rs].s;
}
void update(int &v,int l,int r,int x,int k){
	if(x<l||x>r)return ;
	if(!v)v=++nodecnt;
	if(l==r){
		tree[v].s+=k;
		return ;
	}
	int mid=(l+r)>>1;
	if(x<=mid)update(tree[v].ls,l,mid,x,k);
	else update(tree[v].rs,mid+1,r,x,k);
	pushup(v);
}
int ask(int v,int l,int r,int L,int R){
	if(l>R||r<L)return 0;
	if(l>=L&&r<=R)return tree[v].s;
	int mid=(l+r)>>1,res=0;
	if(L<=mid)res+=ask(tree[v].ls,l,mid,L,R);
	if(R>mid)res+=ask(tree[v].rs,mid+1,r,L,R);
	return res;
}
//
void update(int i,int d,int k){
	for(int x=i;x;x=fa[x]){
		update(rt1[x],0,n,d-dist(i,x),k);
		if(fa[x])update(rt2[x],0,n,d-dist(i,fa[x]),k);
	}
}
int ask(int i){
	int res=tree[rt1[i]].s;
	for(int lst=i,x=fa[i];x;lst=x,x=fa[x]){
		res+=ask(rt1[x],0,n,dist(i,x),n);
		res-=ask(rt2[lst],0,n,dist(i,x),n);
	}
	return res;
}
int main(){
	cin>>n>>m;
	for(int i=1;i<n;i++){
		int u,v;
		cin>>u>>v;
		add_edge(u,v);
		add_edge(v,u);
	}
	dfs(1,0);
	init_ST();
	for(int i=1;i<=n;i++)fa[i]=0;
	mxsz[rt=0]=n+1;
	findrt(1,0,n);
	build(rt);
	while(m--){
		char op;
		int x,d,k;
		cin>>op>>x;
		if(op=='Q'){
			cout<<ask(x)<<'\n';
		}else{
			cin>>d>>k;
			update(x,d,k);
		}
	}
	
	return 0;
}
```
