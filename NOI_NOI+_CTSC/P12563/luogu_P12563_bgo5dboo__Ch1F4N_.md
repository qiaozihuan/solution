考察对于一棵树如何计算答案。

我们发现对于权值最大的点，如果不立刻将其与周围的点合并，后面的操作中周围的点权值只会变小，再合并就不优了，所以一定是每次把权值最大的点和其周围权值最大的点合并。

我们需要一个更好的统计贡献方式以快速支持修改与计算一个子树的答案。

由于贡献式带了一个绝对值，考虑枚举 $k$ 然后把值按照是否 $\leq k$ 映射到 $0,1$ 上计算答案，不难发现这样是正确的，因为可以任意决定相同数内部的合并方式，同时我们发现贡献就是 $1$ 的连通块数量，当然要排除全部是 $1$ 的所有情况，考虑用点边容斥计算连通块数量，于是需要一个线段树维护子树 $\min$，用树状数组维护点和边对其祖先的贡献，对于每个点开个平衡树维护儿子边贡献即可，时间复杂度 $O((n+q) \log n)$。


```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int maxn = 2e5+114;
vector<int> E[maxn];
int fa[maxn];
int a[maxn];
int sz[maxn];
int L[maxn],R[maxn],dfncnt;
int node[maxn];
void dfs(int u){
	L[u]=++dfncnt;
	node[dfncnt]=u;
	for(int v:E[u]){
		dfs(v);
	}
	R[u]=dfncnt;
}
int tr[maxn<<2];
void pushup(int cur){
	tr[cur]=min(tr[cur<<1],tr[cur<<1|1]); 
}
void upd(int cur,int lt,int rt,int pos){
	if(lt==rt){
		tr[cur]=a[node[lt]];
		return ;
	}
	int mid=(lt+rt)>>1;
	if(pos<=mid) upd(cur<<1,lt,mid,pos);
	else upd(cur<<1|1,mid+1,rt,pos);
	pushup(cur);
}
int askmin(int cur,int lt,int rt,int l,int r){
	if(r<lt||rt<l) return 1e9;
	if(l<=lt&&rt<=r) return tr[cur];
	int mid=(lt+rt)>>1;
	return min(askmin(cur<<1,lt,mid,l,r),askmin(cur<<1|1,mid+1,rt,l,r));
}
struct FHQ{
	int rk,val;
	int cnt,sum;
	int ls,rs;
	FHQ(){
		rk=val=cnt=sum=ls=rs=0;
	}
}treap[maxn<<1];
void update(int cur){
	if(cur==0) return ;
	treap[cur].cnt=treap[treap[cur].ls].cnt+treap[treap[cur].rs].cnt+1;
	treap[cur].sum=treap[treap[cur].ls].sum+treap[treap[cur].rs].sum+treap[cur].val;
}
int merge(int u,int v){
	if(u==0||v==0) return u+v;
	if(treap[u].rk>treap[v].rk){
		treap[u].rs=merge(treap[u].rs,v);
		update(u);
		return u;
	}else{
		treap[v].ls=merge(u,treap[v].ls);
		update(v);
		return v;	
	}
	return -1;
}
void split(int cur,int &l,int &r,int k){//<=k -> l
	if(cur==0){
		l=r=0;
		return ;
	}
	if(treap[cur].val<=k){
		l=cur;
		split(treap[l].rs,treap[l].rs,r,k);
		update(l);
	}else{
		r=cur;
		split(treap[r].ls,l,treap[r].ls,k);
		update(r);
	}
}
int root[maxn],tot;
int ask(int u){
	int x=0,y=0;
	split(root[u],x,y,a[u]);
	int res=treap[x].sum+treap[y].cnt*a[u];
	root[u]=merge(x,y);
	return a[u]-res;
}
mt19937 rd(time(0));
void ins(int u,int c){
	tot++;
	treap[tot].rk=rd();
	treap[tot].val=treap[tot].sum=c;
	treap[tot].cnt=1;
	int x=0,y=0;
	split(root[u],x,y,c);
	root[u]=merge(x,merge(tot,y));
}
void del(int u,int c){
	int x=0,y=0,z=0;
	split(root[u],x,y,c-1);
	split(y,y,z,c);
	y=merge(treap[y].ls,treap[y].rs);
	root[u]=merge(x,merge(y,z));
}
int n,q;
int bit[maxn];
void add(int u,int c){
	u=L[u];
	while(u<=n) bit[u]+=c,u+=u&(-u);
} 
int solve(int u){
	int x=R[u],res=0;
	while(x>0) res+=bit[x],x-=(x&(-x));
	x=L[u]-1;
	while(x>0) res-=bit[x],x-=(x&(-x));
	return res;
} 
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin>>n;
	for(int i=1;i<=n;i++) cin>>a[i];
	for(int i=2;i<=n;i++){
		cin>>fa[i];
		E[fa[i]].push_back(i);
	}
	dfs(1);
	for(int i=2;i<=n;i++){
		ins(fa[i],a[i]);
	}
	for(int i=1;i<=n;i++) upd(1,1,n,L[i]);
	for(int i=1;i<=n;i++) add(i,ask(i));
	cin>>q;
	while(q--){
		int opt;
		cin>>opt;
		if(opt==1){
			int x,y;
			cin>>x>>y;
			add(x,-ask(x));
			if(fa[x]!=0) add(fa[x],-ask(fa[x])),del(fa[x],a[x]);
			a[x]=y;
			upd(1,1,n,L[x]);
			if(fa[x]!=0) ins(fa[x],a[x]),add(fa[x],ask(fa[x]));
			add(x,ask(x));
		}else{
			int x;
			cin>>x;
			cout<<solve(x)-askmin(1,1,n,L[x],R[x])<<"\n";
		}
	}
	return 0;
}
```
