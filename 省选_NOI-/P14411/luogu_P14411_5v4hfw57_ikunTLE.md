### 思路

首先按照题意建图，不难发现建成的图一定是一个森林。

令未铺设路面边权为 $0$，已铺设路面边权为 $1$。

用并查集维护连通性，并对于所有操作 1 中不连通的点相连，其边权为 $1$；若两点已经相连，则将路径上的点全部修改为 $0$，用树链剖分加线段树维护即可。

对于操作 2，数边权为 $0$ 的边的个数即可。

### AC CODE

```cpp
#include<bits/stdc++.h>
using namespace std;
int read(){int x=0;char f=1,ch=getchar();while(ch<'0'||ch>'9'){if(ch=='-')f=-1;ch=getchar();}while(ch>='0'&&ch<='9')x=x*10+ch-'0',ch=getchar();return x*f;}
const int N=1e5+10,Q=3e5+10;
int cnt,a[N],dep[N],siz[N],fa[N],son[N],top[N],dfn[N],pre[N],_fa[N];
bool f[Q],vis[Q];
vector<int>vc[N];
struct Query{
	int t,u,v;
}q[Q];
void _init(){
	for(int i=0;i<N;++i)
		_fa[i]=i;
	return;
}
int _find(int x){
	if(x==_fa[x])
		return x;
	_fa[x]=_find(_fa[x]);
	return _fa[x];
}
void _merge(int x,int y){
	int xx=_find(x),yy=_find(y);
	if(xx!=yy)
		_fa[xx]=yy;
	return;
}
void dfs1(int u,int f){
	dep[u]=dep[f]+1,siz[u]=1,fa[u]=f;
	for(auto v:vc[u])
		if(v!=f){
			dfs1(v,u);
			siz[u]+=siz[v];
			if(siz[v]>siz[son[u]])
				son[u]=v;
		}
	return;
}
void dfs2(int u,int tp){
	top[u]=tp,dfn[u]=++cnt,pre[cnt]=u;
	if(son[u])
		dfs2(son[u],tp);
	for(auto v:vc[u])
		if(v!=fa[u]&&v!=son[u])
			dfs2(v,v);
	return;
}
struct seg{
	int l,r,val;
	char tag;
}tr[N*4];
void pushup(int u){
	tr[u].val=tr[u*2].val+tr[u*2+1].val;
	return;
}
void pushdown(int u){
	if(tr[u].tag!=-1){
		tr[u*2].val=(tr[u*2].r-tr[u*2].l+1)*tr[u].tag;
		tr[u*2+1].val=(tr[u*2+1].r-tr[u*2+1].l+1)*tr[u].tag;
		tr[u*2].tag=tr[u*2+1].tag=tr[u].tag;
		tr[u].tag=-1;
	}
	return;
}
void build(int u,int l,int r){
	tr[u]={l,r,0,-1};
	if(l==r){
		tr[u].val=1;
		return;
	}
	int mid=(l+r)>>1;
	build(u*2,l,mid);
	build(u*2+1,mid+1,r);
	pushup(u);
	return;
}
void modify(int u,int l,int r,int k){
	if(l<=tr[u].l&&r>=tr[u].r){
		tr[u].val=(tr[u].r-tr[u].l+1)*k;
		tr[u].tag=k;
		return;
	}
	pushdown(u);
	int mid=(tr[u].l+tr[u].r)>>1;
	if(l<=mid)
		modify(u*2,l,r,k);
	if(r>mid)
		modify(u*2+1,l,r,k);
	pushup(u);
	return;
}
int query(int u,int l,int r){
	if(l<=tr[u].l&&r>=tr[u].r)
		return tr[u].val;
	pushdown(u);
	int mid=(tr[u].l+tr[u].r)>>1,res=0;
	if(l<=mid)
		res=query(u*2,l,r);
	if(r>mid)
		res+=query(u*2+1,l,r);
	return res;
}
void update(int u,int v,int k){
	while(top[u]!=top[v]){
		if(dep[top[u]]<dep[top[v]])
			swap(u,v);
		modify(1,dfn[top[u]],dfn[u],k);
		u=fa[top[u]];
	}
	if(dep[u]>dep[v])
		swap(u,v);
	modify(1,dfn[u]+1,dfn[v],k);
	return;
}
int ask(int u,int v){
	int sum=0;
	while(top[u]!=top[v]){
		if(dep[top[u]]<dep[top[v]])
			swap(u,v);
		sum+=query(1,dfn[top[u]],dfn[u]);
		u=fa[top[u]];
	}
	if(dep[u]>dep[v])
		swap(u,v);
	sum+=query(1,dfn[u]+1,dfn[v]);
	return sum;
}
int main(){
	_init();
	int n=read(),Q=read();
	for(int i=1;i<=Q;++i){
		q[i]={read(),read(),read()};
		if(q[i].t==1&&_find(q[i].u)!=_find(q[i].v)){
			_merge(q[i].u,q[i].v);
			vc[q[i].u].push_back(q[i].v);
			vc[q[i].v].push_back(q[i].u);
			f[i]=true;
		}
		else if(q[i].t==2&&_find(q[i].u)!=_find(q[i].v))
			vis[i]=true;
	}
	for(int i=1;i<=n;++i)
		if(!siz[i])
			dfs1(i,i),dfs2(i,i);
	build(1,1,n);
	for(int i=1;i<=Q;++i)
		if(q[i].t==1)
			update(q[i].u,q[i].v,f[i]);
		else if(vis[i])
			printf("-1\n");
		else printf("%d\n",ask(q[i].u,q[i].v));
	return 0;
}
```
