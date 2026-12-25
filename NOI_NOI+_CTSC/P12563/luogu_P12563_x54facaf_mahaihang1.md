对于子树内权值最大的点来说，它周围的权值必然会随着合并不断减小，所以先将它与周围权值最大的合并是最优的，这样可以做到 $O(nq\log n)$。

进一步分析，每个点都会在某个时刻成为权值最大的点，若此时还有其他点，则必然会与其合并，所以这次产生的权值必然为这个点权值减去某个数，即成本的被减数之和为 $\displaystyle\sum_{p \in V} a_p -\min_{p \in V} a_p$。

同时考虑每一条边，对于权值更小的那一边，它若进行操作只会使得这条边合并时的权值变大，所以这次产生的权值必然为某个数减去权值较小的点权，即成本减数之和为 $\displaystyle\sum_{(u,v) \in E} \min(a_u,a_v)$。

因此总成本即为 $\displaystyle\sum_{p \in V} a_p -\displaystyle\sum_{(u,v) \in E} \min(a_u,a_v) -\min_{p \in V} a_p$。

对于单点修改，每个点用线段树维护与它儿子之间的连边的权值并挂到这个点上，与父亲连边修改父亲的线段树即可。

```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;
const int N=1000010,M=12000010,inf=0x3f3f3f3f3f3f3f3f,V=1e9;
int n,q,a[N],w[N],f[N],d[N],dfn[N],id[N],s[N],cnt,idx,hd[N],ver[2*N],nxt[2*N],rt[N];
struct node{
	int l,r,v,w;
	void init(int x,int y){v=x,w=y;}
	node operator +(const node &k){
		if(!l) return k;
		return (node){l,k.r,v+k.v,min(w,k.w)};
	}
}nodes[N<<2];
struct info{
	int l,r,s,c;
	info operator +(const info &k){
		return (info){0,0,s+k.s,c+k.c};
	}
}tr[M];
void build(int p,int l,int r){
	nodes[p]=(node){l,r,0,0};
	if(l==r) return (void)(nodes[p].init(w[id[l]],a[id[l]]));
	int mid=l+r>>1;
	build(p<<1,l,mid);
	build(p<<1|1,mid+1,r);
	nodes[p]=nodes[p<<1]+nodes[p<<1|1]; 
}
void update(int p,int pos,int v,int w){
	if(nodes[p].l==nodes[p].r) return nodes[p].init(v,w);
	int mid=nodes[p].l+nodes[p].r>>1;
	if(pos<=mid) update(p<<1,pos,v,w);
	else update(p<<1|1,pos,v,w);
	nodes[p]=nodes[p<<1]+nodes[p<<1|1]; 
}
node query(int p,int l,int r){
	if(nodes[p].l>=l&&nodes[p].r<=r) return nodes[p];
	int mid=nodes[p].l+nodes[p].r>>1;node k={0,0,0,inf};
	if(l<=mid) k=k+query(p<<1,l,r);
	if(r>mid) k=k+query(p<<1|1,l,r);
	return k;
}
void pushup(int p){
	tr[p].s=tr[tr[p].l].s+tr[tr[p].r].s;
	tr[p].c=tr[tr[p].l].c+tr[tr[p].r].c;
}
void upd(int &p,int l,int r,int pos,int v){
	if(!p) tr[p=++cnt]=(info){0,0,0,0};
	if(l==r) return (void)(tr[p].c+=v,tr[p].s+=pos*v);
	int mid=l+r>>1;
	if(pos<=mid) upd(tr[p].l,l,mid,pos,v);
	else upd(tr[p].r,mid+1,r,pos,v);
	pushup(p);
}
info query(int p,int l,int r,int v){
	if(l==r||!p) return tr[p]; 
	int mid=l+r>>1;
	if(v<=mid) return query(tr[p].l,l,mid,v);
	return tr[tr[p].l]+query(tr[p].r,mid+1,r,v);
}
void add(int u,int v){
	ver[++idx]=v;
	nxt[idx]=hd[u];
	hd[u]=idx;
}
void dfs(int p){
	id[dfn[p]=++idx]=p,s[p]=1;
	for(int i=hd[p];i;i=nxt[i]){
		int v=ver[i];
		dfs(v),d[p]++;
		s[p]+=s[v];
		upd(rt[p],1,V,a[v],1);
	}
	info k=query(rt[p],1,V,a[p]);
	w[p]=a[p]-k.s-(d[p]-k.c)*a[p];
}
void modify(int p){
	info k=query(rt[p],1,V,a[p]);
	w[p]=a[p]-k.s-(d[p]-k.c)*a[p]; 
	update(1,dfn[p],w[p],a[p]);
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin>>n;
	for(int i=1;i<=n;i++) cin>>a[i],w[i]=a[i];
	for(int i=2;i<=n;i++) cin>>f[i],add(f[i],i);
	idx=0,dfs(1),build(1,1,n);
	cin>>q;
	while(q--){
		int op,p,v;
		cin>>op>>p;
		if(op==1){
			cin>>v;
			if(p!=1) upd(rt[f[p]],1,V,a[p],-1),upd(rt[f[p]],1,V,v,1),modify(f[p]);
			a[p]=v,modify(p);
		}
		else{
			node k=query(1,dfn[p],dfn[p]+s[p]-1);
			cout<<k.v-k.w<<'\n';
		}
	}
	return 0;
}
```
