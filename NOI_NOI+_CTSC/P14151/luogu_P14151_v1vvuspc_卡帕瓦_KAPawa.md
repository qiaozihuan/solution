原神题？原题。

## 一.题目大意

给出一张无向图，请你求出删去每条边后 $1\rightsquigarrow n$ 的最短路长度。

## 二.思路简析

看上去像一道比较典的题。

以下为方便书写，设 $P_{u\to v}$ 为 $u$ 到 $v$ 的最短路径。

首先考虑删去那些边会让最短路变长。~~幼儿园小朋友~~都知道，只有删去原来$P_{1\to n}$ 上的某条边才会使最短路发生变化。

但是直接删除一条边的话无法快速计算出新的最短路长度。所以我们换个思路：强制经过某条边，再看看删去哪条边之后会经过这条边。

首先，假设我们 **强制经过** $(u\to v)$ 这条边。那么不难想到最短路为 $P_{1\to u}\xrightarrow{u\to v} P_{v\to n}$。

那么删去哪些边会使得 **有可能** 经过这条边呢？

我们发现要经过 $(u\to v)$ 这条边，就要经过 $P_{1\to u}$ 和 $P_{v\to n}$。那么如果删去 $P_{1\to u}$ 和 $P_{1\to n}$ 上重合的某条边，就不可能经过这条边（或者说，经过这条边就一定不优）。$P_{v\to n}$ 同理。

所以要经过 $(u\to v)$ 这条边，一定是删去了 $P_{1\to n}$ 与 $P_{1\to u}$ 和 $P_{1\to v}$ 的 **不重合部分** 的某条边。

这题做到这一步，不难想到可以用 BFS 来求出所有 $P_{1\to i}$ 与 $P_{1\to n}$ 的重合部分。$P_{i\to 1}$ 和 $P_{n\to 1}$ 同理。不过这个东西还有一个不用动脑子的求法：从 $1$ 出发的 **最短路树** 上 $i$ 与 $n$ 的最近公共祖先（LCA）到 $1$ 的简单路径。另一边同理。

接下来继续思考。$P_{1\to n}$ 与 $P_{1\to u}$ 和 $P_{1\to v}$ 的不重合部分一定是几条 **连续的边**。考虑这个性质有什么帮助。

有了这个性质，我们就可以用一个数据结构维护删去第 $i$ 条边后的最短路长度了。要求支持区间最小值，线段树很简单。

然后就做完了啊，把刚才的那些思考都拼起来，就得到了一个很明确的思路：

1. 预处理出从 $1$ 出发和从 $n$ 出发到所有点的最短路长度，分别记为 $dis_{1,i},dis_{n,i}$。
2. 预处理从 $1$ 出发和从 $n$ 出发的最短路树，分别记为 $T_1,T_n$。预处理 LCA。
3. 遍历每条不在 $P_{1\to n}$ 上的边，假设这条边是 $(u\to v)$。求出 $T_1$ 上 $u$ 与 $n$ 的 LCA 和 $T_n$ 上 $v$ 与 $1$ 的 LCA，分别记为 $l(u),l(v)$。
4. 用 $dis_{1,u}+w(u\to v)+dis_{n,v}$ 更新 $l(u)\to l(v)$ 上所有边的答案。
5. 遍历每条边，若它在 $P_{1,n}$ 上，输出线段树里的值，否则输出 $dis_{1,n}$。

还有几个特别需要注意的点：

1. 边是无向的，所以 $(u\to v)$ 和 $(v\to u)$ 都要纳入考虑。
2. 如果无论删去哪条边都不会使最短路发生变化，此时可以删去任意一条边。

:::success[代码]
```cpp
#include<bits/stdc++.h>
#define ll int
#define LL long long
using namespace std;
const ll N=3e5+10,M=3e5+10;
const LL inf=5e16;

ll n,m,u[M],v[M],w[M],from[N],cnt;
priority_queue<pair<LL,ll> > q;
vector<tuple<ll,ll,ll> > e[N];
bool vis[N],is[M];
LL dis[2][N];

struct link{
	
	vector<ll> g[N];
	ll fa[N],dep[N],sz[N],top[N],hson[N],T;
	
	inline void dfs1(ll u){
		
		dep[u]=dep[fa[u]]+1;
		sz[u]=1;
		
		for(auto v:g[u]) dfs1(v),sz[u]+=sz[v],hson[u]=(sz[v]>sz[hson[u]]?v:hson[u]);
		return;
	}
	
	inline void dfs2(ll u,ll tp){
		
		top[u]=tp;
		
		if(!hson[u]) return;
		dfs2(hson[u],tp);
		
		for(auto v:g[u]) if(v!=hson[u]) dfs2(v,v);
		return;
	}
	
	inline void init(){
		
		memset(hson,0,sizeof hson);
		for(int i=1;i<=n;i++) if(fa[i]) g[fa[i]].push_back(i);
		return;
	}
	
	inline ll lca(ll x,ll y){
		
		while(top[x]!=top[y]){
			
			if(dep[top[x]]<dep[top[y]]) swap(x,y);
			x=fa[top[x]];
		}
		
		return dep[x]<dep[y]?x:y;
	}
	
}T1,Tn;

inline void dijkstra(ll s,LL *dis,ll *fa){
	
	for(int i=1;i<=n;i++) dis[i]=inf,vis[i]=false,from[i]=0;
	dis[s]=0,q.push({0,s});
	
	while(!q.empty()){
		
		ll u=q.top().second;q.pop();
		
		if(vis[u]) continue;
		vis[u]=true;
		
		for(auto [v,w,id]:e[u]) if(dis[u]+w<dis[v]) dis[v]=dis[u]+w,fa[v]=u,from[v]=id,q.push({-dis[v],v});
	}
	
	return;
}

ll tot,l[N],r[N];

inline void getlink(){
	
	vector<ll> res;
	for(int i=n;i;i=T1.fa[i]) res.push_back(i),is[from[i]]=true;
	
	reverse(res.begin(),res.end());
	
	for(int i=1;i<(int)res.size();i++) r[res[i-1]]=l[res[i]]=++tot;
	r[n]=tot+1;
	
	return;
}

struct sgt{
	
	LL tr[N<<2],ans[N];
	
	#define ls p<<1
	#define rs p<<1|1
	
	inline void build(ll p,ll l,ll r){
		
		tr[p]=inf;
		if(l==r) return;
		
		ll mid=(l+r)>>1;
		build(ls,l,mid),build(rs,mid+1,r);
		return;
	}
	
	inline void work(ll p,LL k){return tr[p]=min(tr[p],k),void();}
	
	inline void push_down(ll p){return work(ls,tr[p]),work(rs,tr[p]);}
	
	inline void update(ll ln,ll rn,ll p,ll l,ll r,LL k){
		
		if(l>=ln&&r<=rn) return tr[p]=min(tr[p],k),void();
		
		ll mid=(l+r)>>1;
		if(mid>=ln) update(ln,rn,ls,l,mid,k);
		if(mid<rn) update(ln,rn,rs,mid+1,r,k);
		
		return;
	}
	
	inline void getans(ll p,ll l,ll r){
		
		if(l==r) return ans[l]=tr[p],void();
		
		push_down(p);
		
		ll mid=(l+r)>>1;
		getans(ls,l,mid),getans(rs,mid+1,r);
		return;
	}
}T;

int main(){
	
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	
	cin>>n>>m;
	for(int i=1;i<=m;i++){
		
		cin>>u[i]>>v[i]>>w[i];
		
		e[u[i]].push_back({v[i],w[i],i});
		e[v[i]].push_back({u[i],w[i],i});
	}
	
	dijkstra(n,dis[1],Tn.fa),dijkstra(1,dis[0],T1.fa);
	
	T1.init(),T1.dfs1(1),T1.dfs2(1,1);
	Tn.init(),Tn.dfs1(n),Tn.dfs2(n,n);
	
	getlink();
	
	if(tot==0){
		
		for(int i=1;i<=m;i++){
			
			if(dis[0][n]>=inf) cout<<"T_T\n";
			else cout<<dis[0][n]<<'\n';
		}
		
		return 0;
	}
	
	T.build(1,1,tot);
	
	for(int i=1;i<=m;i++){
		
		if(is[i]) continue;
		
		ll x=T1.lca(u[i],n),y=Tn.lca(v[i],1);
		if(r[x]<=l[y]) T.update(r[x],l[y],1,1,tot,dis[0][u[i]]+dis[1][v[i]]+w[i]);
		
		swap(u[i],v[i]);
		
		x=T1.lca(u[i],n),y=Tn.lca(v[i],1);
		if(r[x]<=l[y]) T.update(r[x],l[y],1,1,tot,dis[0][u[i]]+dis[1][v[i]]+w[i]);
	}
	
	T.getans(1,1,tot);
	
	for(int i=1;i<=m;i++){
		
		if(is[i]){
			
			LL res=0;
			if(r[u[i]]==l[v[i]]) res=T.ans[r[u[i]]];
			else res=T.ans[l[u[i]]];
			
			if(res>=inf) cout<<"T_T\n";
			else cout<<res<<'\n';
		}
		else{
			
			if(dis[0][n]>=inf) cout<<"T_T\n";
			else cout<<dis[0][n]<<'\n';
		}
	}
	
	return 0;
}
```
:::

我觉得这种重工业题我粘了代码也不一定能看懂喵。建议大家有兴趣的还是自己写比较好，因为这题的某些信息可能不止一种求法。
