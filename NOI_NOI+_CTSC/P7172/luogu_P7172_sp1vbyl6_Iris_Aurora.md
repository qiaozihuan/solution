首先我们可以发现只有一个儿子的节点可以构成很多条链，我们考虑把每一条这样的链缩成一个点。

然后每一个有两个儿子的节点都会分出两条链出来，所以有两个儿子的节点不会被缩掉，并且有可能成为 $lca$，但这样的点只有 $n$ 个再加上最后一层的 $n+1$ 个节点所以最后剩下的点的个数是 $\mathcal{O}(n)$ 的，我们在缩完链的图上找 $lca$ 是 $\mathcal{O}(n\log n)$ 的。

那怎么查找每一个点所在链的编号呢，我们用可持久化线段树维护。

我们从第 $n+1$ 层开始看然后考虑每一个有两个儿子的节点（每层只有一个），设它在这一层是第 $k$ 个节点，那它会把下一层的第 $k$ 个和第 $k+1$ 个节点合并起来，然后成为一条新链的链尾元素。

于是我们在可持久化线段树上删除（修改点权为 $0$）第 $k+1$ 个节点，并将第 $k$ 个节点的链头编号记为 $num+1$（$num$ 为目前有的链的数量）。

每次查询一层的第 $k$ 个节点的链头就是查询这一层的线段树上第 $k$ 个元素。

结合代码理解更佳。

附上代码：
```c++
#include<bits/stdc++.h>
#define FL(i,a,b) for(ll i=(a);i<=(b);i++)
#define FR(i,a,b) for(ll i=(a);i>=(b);i--)
#define ll long long
using namespace std;
const ll MAXN = 5e5 + 10;
ll n,q,t,num=0;
ll a[MAXN],rt[MAXN];
ll dep[MAXN],f[20][MAXN];
ll Num[MAXN],id[MAXN];
vector<ll>G[MAXN]; 
struct Segment_Tree{
	#define ls t[x].Ls
	#define rs t[x].Rs
	ll tot=0;
	struct node{
		ll id,sum;
		ll Ls,Rs;
	}t[MAXN*20];
	void pushup(ll x){
		t[x].sum=t[ls].sum+t[rs].sum;
	}
	void build(ll &x,ll l,ll r){
		x=++tot;
		if(l==r){
			t[x].id=++num;
			t[x].sum=1;
			return ;
		}
		ll mid=(l+r)>>1;
		build(ls,l,mid);
		build(rs,mid+1,r);
		pushup(x);
	}
	void modify_sum(ll &x,ll y,ll l,ll r,ll k,ll v){
		x=++tot;
		t[x]=t[y];
		if(l==r){
			t[x].sum=v;
			return ;
		}
		ll mid=(l+r)>>1;
		if(k<=t[ls].sum) modify_sum(ls,t[y].Ls,l,mid,k,v);
		else modify_sum(rs,t[y].Rs,mid+1,r,k-t[ls].sum,v);
		pushup(x);
	}
	void modify_id(ll &x,ll y,ll l,ll r,ll k,ll v){
		x=++tot;
		t[x]=t[y];
		if(l==r){
			t[x].id=v;
			return ;
		}
		ll mid=(l+r)>>1;
		if(k<=t[ls].sum) modify_id(ls,t[y].Ls,l,mid,k,v);
		else modify_id(rs,t[y].Rs,mid+1,r,k-t[ls].sum,v);
		pushup(x);
	}
	ll query(ll x,ll l,ll r,ll k){
		if(l==r) return t[x].id;
		ll mid=(l+r)>>1;
		if(k<=t[ls].sum) return query(ls,l,mid,k);
		else return query(rs,mid+1,r,k-t[ls].sum);
	}
}T;
ll lca(ll x,ll y){
	if(dep[x]<dep[y]) swap(x,y);
	FR(i,19,0) if(dep[f[i][x]]>=dep[y]) x=f[i][x];
	if(x==y) return x;
	FR(i,19,0) if(f[i][x]!=f[i][y]) x=f[i][x],y=f[i][y];
	return f[0][x];
}
void dfs(ll u,ll fa){
	dep[u]=dep[fa]+1;
	f[0][u]=fa;
	FL(i,1,19) f[i][u]=f[i-1][f[i-1][u]];
	for(ll v:G[u]){
		if(v==fa) continue;
		dfs(v,u);
	}
}
signed main(){
	scanf("%lld%lld%lld",&n,&q,&t);
	FL(i,1,n) scanf("%lld",&a[i]);
	FL(i,1,n) Num[i]=i*(i+1)/2;
	FL(i,1,n+1) id[i]=n*(n+1)/2+i;
	T.build(rt[n+1],1,n+1);
	FR(i,n,1){
		ll pos=a[i]-i*(i-1)/2;
		id[++num]=a[i];
		T.modify_sum(rt[i],rt[i+1],1,n+1,pos+1,0);
		T.modify_id(rt[i],rt[i],1,n+1,pos,num);
		ll u=T.query(rt[i+1],1,n+1,pos),v=T.query(rt[i+1],1,n+1,pos+1);
		G[num].push_back(u);
		G[num].push_back(v);
	}
	dfs(num,0);
	ll lastans=0,mod=(n+1)*(n+2)/2;
	while(q--){
		ll u,v;
		scanf("%lld%lld",&u,&v);
		u=(u-1+t*lastans)%mod+1,v=(v-1+t*lastans)%mod+1;
		ll depu=lower_bound(Num,Num+n+1,u)-Num;
		ll depv=lower_bound(Num,Num+n+1,v)-Num;
		ll idu=T.query(rt[depu],1,n+1,u-depu*(depu-1)/2);
		ll idv=T.query(rt[depv],1,n+1,v-depv*(depv-1)/2);
		if(idu==idv){
			printf("%lld\n",lastans=((depu<depv)?u:v));
			continue;
		}
		ll Lca=lca(idu,idv);
		printf("%lld\n",lastans=((Lca==idu)?u:((Lca==idv)?v:id[Lca])));  
	}
}
```
