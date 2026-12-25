Boruvka 求最小生成树板子。

考虑每轮求解连通块连向其他连通块的最小权边时，可以用一个线段树维护区间最小次小不同颜色的权值，再用这个线段树把 $x$ 贡献到 $[l,r]$ 上再去 pushdown，对于每个点也处理出最小次小不同颜色的权值，然后就可以对每个连通块确定连出的边，并查集维护下连通块合并即可做到 $O((n+m) \log^2 n)$。


```cpp
#include<bits/stdc++.h>
using namespace std;
//#define lowbit(x) (x&(-x))
//#define bp push_back
//#define sz size
//#define cl clear
const int inf = 1e9+114;
const int maxn = 1e5+114;
int vis[maxn];
struct node{
	pair<int,int> mi,cmi;//(val,col)
	node(){
		mi=make_pair(inf,maxn-14);
		cmi=make_pair(inf,maxn-14);
	}
	node operator+(node x){
		node res=node();
		vector< pair<int,int> > vec;
		if(x.mi.first!=inf) vec.push_back(x.mi);
		if(x.cmi.first!=inf) vec.push_back(x.cmi);
		if(mi.first!=inf) vec.push_back(mi);
		if(cmi.first!=inf) vec.push_back(cmi);
		sort(vec.begin(),vec.end());
		for(pair<int,int> x:vec){
			if(vis[x.second]==0){
				vis[x.second]=1;
				if(res.mi==make_pair(inf,maxn-14)) res.mi=x;
				else if(res.cmi==make_pair(inf,maxn-14)) res.cmi=x;
			}
		}
		for(pair<int,int> x:vec){
			vis[x.second]=0;
		}
		return res;
	}
}tr[maxn<<2];
int fa[maxn],p[maxn];
pair<int,int> to[maxn];
int id[maxn];
int n,m;
int x[maxn],l[maxn],r[maxn];
int found(int u){
	return fa[u]=(fa[u]==u?u:found(fa[u]));
}
const int warma = 17;
void build(int cur,int lt,int rt){
	if(lt==rt){
		id[lt]=cur;
		tr[cur]=node();
		tr[cur].mi=make_pair(p[lt],found(lt));
		return ;
	}
	int mid=(lt+rt)>>1;
	build(cur<<1,lt,mid);
	build(cur<<1|1,mid+1,rt);
	tr[cur]=tr[cur<<1]+tr[cur<<1|1];
}
node ask(int cur,int lt,int rt,int l,int r){
	if(r<lt||rt<l) return node();
	if(l<=lt&&rt<=r) return tr[cur];
	int mid=(lt+rt)>>1;
	return (ask(cur<<1,lt,mid,l,r)+ask(cur<<1|1,mid+1,rt,l,r));
}
void clear(int cur,int lt,int rt){
	tr[cur]=node();
	if(lt==rt) return ;
	int mid=(lt+rt)>>1;
	clear(cur<<1,lt,mid);
	clear(cur<<1|1,mid+1,rt);
}
void add(int cur,int lt,int rt,int l,int r,node c){
	if(r<lt||rt<l) return ;
	if(l<=lt&&rt<=r){
		tr[cur]=tr[cur]+c;
		return ;
	}
	int mid=(lt+rt)>>1;
	add(cur<<1,lt,mid,l,r,c);
	add(cur<<1|1,mid+1,rt,l,r,c);
}
void pushdown(int cur,int lt,int rt){
	if(lt==rt) return ;
	tr[cur<<1]=tr[cur<<1]+tr[cur];
	tr[cur<<1|1]=tr[cur<<1|1]+tr[cur];
	int mid=(lt+rt)>>1;
	pushdown(cur<<1,lt,mid);
	pushdown(cur<<1|1,mid+1,rt);
}
long long ans;
void work(){
	for(int i=1;i<=n;i++) to[i]=make_pair(inf,inf);
	build(1,1,n);
	for(int i=1;i<=m;i++){
		node res=ask(1,1,n,l[i],r[i]);
		res.mi.first+=p[x[i]],res.cmi.first+=p[x[i]];
		if(res.mi.second!=found(x[i])) to[found(x[i])]=min(to[found(x[i])],res.mi);
		else to[found(x[i])]=min(to[found(x[i])],res.cmi);	
	}
	clear(1,1,n);
	for(int i=1;i<=m;i++){
		node c=node();
		c.mi.first=p[x[i]],c.mi.second=found(x[i]);
		add(1,1,n,l[i],r[i],c);
	}
	pushdown(1,1,n);
	for(int i=1;i<=n;i++){
		node res=tr[id[i]];
		res.mi.first+=p[i],res.cmi.first+=p[i];
		if(res.mi.second!=found(i)) to[found(i)]=min(to[found(i)],res.mi);
		else to[found(i)]=min(to[found(i)],res.cmi);
	}
	for(int i=1;i<=n;i++){
		if(found(i)==i){
			int val=to[i].first,col=to[i].second;
			if(col<=n&&found(col)!=found(i)){
				ans+=val;
				fa[found(i)]=found(col);
			}
		}
	}
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin>>n>>m;
	for(int i=1;i<=n;i++) fa[i]=i;
	for(int i=1;i<=n;i++) cin>>p[i];
	for(int i=1;i<=m;i++) cin>>x[i]>>l[i]>>r[i];
	for(int i=1;i<=warma;i++) work();
	cout<<ans<<'\n'; 
	return 0;
}
```
