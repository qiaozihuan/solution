## 思路
发现用 bfs 序维护若干个区间迁移到若干个点上并不容易，而维护一个点可能从哪些点转移来是容易的。   
考虑一个比较智慧的做法，假设一个点迁移若干次后到达深度为 $x$ 的点 $y$，这个点是可以唯一确定的。而对于这个点 $y$，哪些点在若干次迁移后到达深度为 $x$ 的点是点 $y$ 也是好确定的，就是它的子树。  
然后就可以做了，我们对每个深度，维护每个点迁移到这个深度的数量，以 dfn 序为下标，方便子树查询。每次从深度 $a$ 迁移到深度 $b$ 就是把深度 $b$ 对应的线段树合并到深度 $a$ 上，然后清空。查询就是查这个点深度对应的线段树中这个点的子树和。迁入就是在这个点深度对应的线段树上单点加。   
看起来可能会有点绕，结合代码会比较好理解。  
## 代码
```cpp
#include <iostream>
#include <vector>
#define ll long long
#define R(a,b,c) for(ll a=b;a<=c;a++)
#define E(a,b,c) for(ll a=b;a>=c;a--)
using namespace std;
ll a[2000025];
vector<int> g[2000025];
ll dfn[2000025];
ll rnk[2000025];
ll fa[2000025];
ll cnt=0;
ll sz[2000025];
ll dep[2000025];
void dfs(ll u){
	dfn[u]=++cnt;
	rnk[cnt]=u;
	sz[u]=1;
	for(auto v:g[u]){
		if(v==fa[u])continue;
		fa[v]=u;
		dep[v]=dep[u]+1;
		dfs(v);
		sz[u]+=sz[v];
	}
}
ll cntt=0;
ll ls[2000025*32];
ll rs[2000025*32];
ll sum[2000025*32];
ll rt[2000025];
void ins(ll l,ll r,ll v,ll k,ll p){
	if(l==r){
		sum[p]+=k;
		return;
	}
	ll mid=l+r>>1;
	if(v<=mid){
		if(ls[p])ins(l,mid,v,k,ls[p]);
		else {
			ls[p]=++cntt;
			ins(l,mid,v,k,ls[p]);
		}
	}
	else{
		if(rs[p])ins(mid+1,r,v,k,rs[p]);
		else {
			rs[p]=++cntt;
			ins(mid+1,r,v,k,rs[p]);
		}
	}
	sum[p]=sum[ls[p]]+sum[rs[p]];
}
ll query(ll l,ll r,ll s,ll t,ll p){
	if(!p)return 0;
	if(s<=l&&r<=t)return sum[p];
	ll mid=l+r>>1;
	ll ss=0;
	if(s<=mid)ss+=query(l,mid,s,t,ls[p]);
	if(t>mid) ss+=query(mid+1,r,s,t,rs[p]);
	return ss;
}
ll merge(ll a,ll b,ll l,ll r){
    if (!a) return b;
    if (!b) return a;
    if (l == r) {
        sum[a]+=sum[b];
        return a;
    }
    ll mid = l+r>>1;
    ls[a] = merge(ls[a], ls[b], l, mid);
    rs[a] = merge(rs[a], rs[b], mid + 1, r);
    sum[a]=sum[ls[a]]+sum[rs[a]];
    return a;
} 
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	ll n;
	cin>>n;
	R(i,2,n){
		ll f;
		cin>>f;
		g[i].push_back(f);
		g[f].push_back(i);
	}
	R(i,1,n)cin>>a[i];
	dep[1]=1;
	dfs(1);
	R(i,1,n)rt[i]=i;
	cntt=n+1;
	R(i,1,n){
		ins(1,n,dfn[i],a[i],rt[dep[i]]);
	} 
	ll q;
	cin>>q;
	while(q--){
		ll op;
		cin>>op;
		if(!(op-1)){
			ll x,y;
			cin>>y>>x;
			x++;
			y++;
//			cout<<query(1,n,2,3,3)<<"\n";
			rt[x]=merge(rt[x],rt[y],1,n);
			rt[y]=++cntt;
//			cout<<query(1,n,dfn[x],3,rt[x])<<"\n"; 
		} 
		if(!(op-2)){
			ll v,w;
			cin>>v>>w;
			ins(1,n,dfn[v],w,rt[dep[v]]);
		}
		if(!(op-3)){
			ll u;
			cin>>u;
			cout<<query(1,n,dfn[u],dfn[u]+sz[u]-1,rt[dep[u]])<<"\n";
		}
//		R(i,1,n)cout<<query(1,n,dfn[i],dfn[i],rt[dep[i]])<<" ";
//		cout<<"\n";
	}
	return 0;
}
```
