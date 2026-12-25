先建点分树，枚举 $u$ 点分树上所有祖先，找它们点分树子树内的点即可找到 $u$ 出发所有路径。

对每个点 $i$ 线段树维护它点分树子树 $dis(i,j)+a_j$ 的值。点修改变为 $dep$ 个线段树单点修改。查询直接查 $dep$ 个线段树的全局最小值。由于正权边找最短路，不用考虑数出冗余路径。

现在考虑边修改 $(u,v)$。设**原树上 $u$ 是 $v$ 父亲**，现在**从 $u,v$ 中点分树上更浅的那个**开始跳父亲，跳到的每个点 $p$，对于 $p$ 点分树子树内的 $q$，若 $p,q$ 一个在 $v$ 子树内一个不在，就满足 $p\to q$ 路径包含 $(u,v)$。

于是每棵线段树都按 $dfn$ 顺序维护，边修改就是 $dep$ 次 $dfn$ 区间加。总复杂度 $O(n\log^2n)$。

```cpp
#include<bits/stdc++.h>
using namespace std;

using ll = long long;

const int N = 1e5 + 5;

int n,m,p = 1,dp[N];
int ft[N],siz[N],P,X;
int fa[20][N],dep[N],L[N],R[N],dfn;
ll a[N],W[N],T[N];
bool vis[N];
vector<pair<int,ll>> G[N];
vector<int> G2[N];

#define lb(V,x) ranges::lower_bound(V,x) - begin(V) + 1
#define mid ((L + R) / 2)
#define id int L = 1,int R = -1
#define ID(L,R) (L + R | L != R)

struct sgt{
	int _;
	vector<ll> t;
	vector<pair<ll,int>> T0,T1;
	
	void init(int n){ _ = n,t.resize(2 * _ + 5),T0.resize(2 * _ + 5),T1.resize(2 * _ + 5); }
	
	void add(int i,ll x){ t[i] += x,T0[i].first += x,T1[i].first += x; }
	
	void psd(int L,int R){
		int i = ID(L,R),lc = ID(L,mid),rc = ID(mid + 1,R);
		if(t[i]) add(lc,t[i]),add(rc,t[i]),t[i] = 0;
	}
	
	void psu(int L,int R){
		int i = ID(L,R),lc = ID(L,mid),rc = ID(mid + 1,R);
		if(T0[lc] < T0[rc]) T0[i] = T0[lc],T1[i] = min(T1[lc],T0[rc]);
		else T0[i] = T0[rc],T1[i] = min(T1[rc],T0[lc]);
	}
	
	void chg(int p,auto v,id){
		if(R == -1) R = _;
		int i = ID(L,R);
		if(L == R) return T0[i] = v,T1[i] = make_pair(4e18,N),void();
		psd(L,R),p <= mid ? chg(p,v,L,mid) : chg(p,v,mid + 1,R),psu(L,R);
	}
	
	void upd(int l,int r,ll x,id){
		if(R == -1) R = _;
		if(l > r) return;
		int i = ID(L,R);
		if(l <= L && R <= r) return add(i,x);
		psd(L,R);
		if(l <= mid) upd(l,r,x,L,mid);
		if(r > mid) upd(l,r,x,mid + 1,R);
		psu(L,R);
	}
} t[N];

void dfs(int u,int ft){
	dep[u] = dep[fa[0][u] = ft] + 1,L[u] = ++dfn;
	for(int i = 1;i < 20;++i) fa[i][u] = fa[i - 1][fa[i - 1][u]];
	for(auto[v,w] : G[u]) if(v != ft) W[v] = w,dfs(v,u);
	R[u] = dfn;
}

int lca(int x,int y){
	if(dep[x] < dep[y]) swap(x,y);
	for(int i = 19;~i;--i) if(dep[fa[i][x]] >= dep[y]) x = fa[i][x];
	for(int i = 19;~i;--i) if(fa[i][x] != fa[i][y]) x = fa[i][x],y = fa[i][y];
	return x == y ? x : fa[0][x];
}

void add(int l,int r,ll x){
	for(;l <= n;l += l & -l) T[l] += x;
	for(++r;r <= n;r += r & -r) T[r] -= x;
}

ll qry(int p,ll s = 0){ for(;p;p &= p - 1) s += T[p]; return s; }

ll dis(int x,int y){ return qry(L[x]) + qry(L[y]) - 2ll * qry(L[lca(x,y)]); }

int size(int u,int ft,int s = 1){
	for(auto[v,w] : G[u]) if(v != ft && !vis[v]) s += size(v,u);
	return s;
}

void fnd(int u,int ft,int m){
	int x = 0; siz[u] = 1;
	for(auto[v,w] : G[u]) if(v != ft && !vis[v])
		fnd(v,u,m),siz[u] += siz[v],x = max(x,siz[v]);
	if((x = max(x,m - siz[u])) < X) X = x,P = u;
} 

void sol(int u){
	vis[u] = 1;
	for(auto[v,w] : G[u]) if(!vis[v])
		X = 2e9,fnd(v,u,size(v,u)),ft[P] = u,dp[P] = dp[u] + 1,sol(P);
}

int main(){
	scanf("%d%d",&n,&m);
	for(int i = 1;i <= n;++i) scanf("%lld",a + i);
	for(int i = 1,u,v;i < n;++i)
		scanf("%d%d%lld",&u,&v,W),G[u].emplace_back(v,W[0]),G[v].emplace_back(u,W[0]);
	dfs(1,0); X = 2e9,fnd(1,0,n),sol(P);
	for(int i = 2;i <= n;++i) add(L[i],R[i],W[i]);
	for(int i = 1;i <= n;++i)
		for(int j = i;j;j = ft[j]) G2[j].push_back(L[i]);
	for(int i = 1;i <= n;++i) ranges::sort(G2[i]),t[i].init(G2[i].size());
	for(int i = 1;i <= n;++i)
		for(int j = i;j;j = ft[j]) 
			t[j].chg(lb(G2[j],L[i]),make_pair(dis(i,j) - a[i],i));
	for(ll o,x,y,z;m--;){
		scanf("%lld%lld%lld",&o,&x,&y);
		if(o == 1){
			a[x] = y;
			for(int j = x;j;j = ft[j])
				t[j].chg(lb(G2[j],L[x]),make_pair(dis(x,j) - a[x],x));
		} else {
			scanf("%lld",&z);
			ll &w = W[fa[0][y] == x ? y : x];
			if(dp[x] < dp[y]) swap(x,y);
			for(int j = x;j;j = ft[j]){
				if(fa[0][y] == x){
					if(L[y] <= L[j] && L[j] <= R[y]){
						t[j].upd(1,lb(G2[j],L[y] + 1) - 1,z - w);
						t[j].upd(lb(G2[j],R[y]),G2[j].size(),z - w);
					} else t[j].upd(lb(G2[j],L[y]),lb(G2[j],R[y] + 1) - 1,z - w);
				} else {
					if(L[x] <= L[j] && L[j] <= R[x]){
						t[j].upd(1,lb(G2[j],L[x] + 1) - 1,z - w);
						t[j].upd(lb(G2[j],R[x]),G2[j].size(),z - w);
					} else t[j].upd(lb(G2[j],L[x]),lb(G2[j],R[x] + 1) - 1,z - w);
				}
			}
			add(L[fa[0][y] == x ? y : x],R[fa[0][y] == x ? y : x],z - w),w = z;
		}
		pair<ll,int> ans(4e18,N);
		for(int j = p;j;j = ft[j]){
			auto zzh = t[j].T0[ID(1,G2[j].size())].second == p ? t[j].T1[ID(1,G2[j].size())] : t[j].T0[ID(1,G2[j].size())];
			zzh.first += dis(p,j),ans = min(ans,zzh);
		}
		printf("%d ",p = ans.second);
	}
	return 0;
}
```
