先将给出的相等关系缩点，按照小于边建图，得到一个内向基环树森林。但是如果是基环树，就会出现小于构成的环，于是无解。所以得到的一定是一个森林。

考虑单颗树。树形 dp，$f_u$ 表示子树 $u$ 的答案，然后对 $u$ 的子树把答案合并起来。转移时，首先显然有系数 $f_{u}\times f_{v}$，然后再乘上两个序列合并的方案数。

两个长度分别为 $x,y$ 的序列合并，如果没有新增等号，那么实际上是将 $y$ 个球放到 $x+1$ 个篮子的经典问题 $T(y,x+1)$，可以参考 [OI Wiki](https://oiwiki.com/math/combinatorics/combination/#%E9%9D%9E%E8%B4%9F%E6%95%B4%E6%95%B0%E5%92%8C%E7%9A%84%E6%95%B0%E7%9B%AE)。如果新增了 $k$ 个等号，显然这个等号前只能放恰好一个 $y$ 序列的数，放等号的方案数是 $\binom{x}{k}$，剩下 $y-k$ 个自由的数，于是再乘上 $T(y-k,x+1)$，综合一下就是 $\sum_{k=0}^x\binom{x}{k}T(y-k,x+1)$。

但是，一个序列中等号连接的极长段实际上只能算作一个数，整个序列的本质长度是这样的极长段的数量。如果要计算合并方案数，就需要得到两个序列的本质长度。于是将本质长度加入状态，状态变为 $f_{u,i}$。转移时枚举本质长度，结合上文有：

$$
f_{u,i}\times f_{v,j}\times\binom{i}{k}T(j-k,i+1)\to f'_{u,i+j-k}
$$

本质上是在做树形背包的同时枚举了一个量，复杂度在 $\mathcal{O}(n^3)$ 左右。

:::info[code]
```cpp
#include<bits/stdc++.h>
#define pb emplace_back
#define mp make_pair
using namespace std;
typedef long long ll;
typedef double db;
const ll maxn=1007,ee=1e18,p=1e9+7;
ll n,m,f[maxn][maxn],C[maxn][maxn],vis[maxn],siz[maxn],deg[maxn],g[maxn];
pair<ll,ll> E[maxn];
vector<ll> edge[maxn];
struct Dsu{
	ll fa[maxn],siz[maxn];
	void init(ll n){iota(fa+1,fa+1+n,1),fill(siz+1,siz+1+n,1);}
	ll fid(ll x){for(;x!=fa[x];x=fa[x]=fa[fa[x]]); return x;}
	bool merge(ll x,ll y){
		ll fx=fid(x),fy=fid(y);
		if(fx==fy) return 0;
		if(siz[fx]>siz[fy]) swap(fx,fy);
		fa[fx]=fy,siz[fy]+=siz[fx];
		return 1;
	}
}dsu;
void ups(ll &a,ll b){a=(a+b>=p)?(a+b-p):(a+b);}
ll T(ll n,ll m){
	return C[n+m-1][m-1];
}
void dfs(ll u){
	vis[u]=1;
	for(auto v:edge[u]){
		if(vis[v]) cout<<"0\n",exit(0);
		dfs(v);
		if(siz[u]==0){
			for(ll i=1;i<=siz[v];i++) f[u][i]=f[v][i];
			siz[u]=siz[v];
			continue;
		}
		for(ll i=1;i<=siz[u]+siz[v];i++) g[i]=0;
		for(ll i=1;i<=siz[u];i++){
			for(ll j=1;j<=siz[v];j++){
				for(ll k=0;k<=i;k++){
					ups(g[i+j-k],C[i][k]*T(j-k,i+1)%p*f[u][i]%p*f[v][j]%p);
				}
			}
		}
		siz[u]+=siz[v];
		for(ll i=1;i<=siz[u];i++) f[u][i]=g[i];
	}
	siz[u]++;
	if(siz[u]==1) f[u][1]=1;
	else{
		for(ll i=siz[u]-1;i>=1;i--) swap(f[u][i+1],f[u][i]); 
	}
}
int main(void){
    //freopen("data.in","r",stdin);
    //freopen("data.out","w",stdout);
    ios::sync_with_stdio(0);
    for(ll i=0;i<maxn;i++){
    	C[i][0]=1;
    	for(ll j=1;j<=i;j++) C[i][j]=(C[i-1][j]+C[i-1][j-1])%p;
    }
    cin>>n>>m;
    ll tm=0;
    dsu.init(n);
    char t;
    for(ll i=1,u,v;i<=m;i++){
    	cin>>u>>t>>v;
    	if(t=='=') dsu.merge(u,v);
    	else E[++tm]=mp(u,v);
    }
    for(ll i=1,x,y;i<=tm;i++){
    	x=E[i].first,y=E[i].second;
    	x=dsu.fid(x),y=dsu.fid(y);
    	if(x==y) cout<<"0\n",exit(0);
    	edge[x].pb(y),deg[y]++;
    }
    for(ll i=1;i<=n;i++)if(dsu.fid(i)==i&&!deg[i]) edge[0].pb(i);
    dfs(0);
	for(ll i=1;i<=n;i++)if(dsu.fid(i)==i&&!vis[i]) cout<<"0\n",exit(0);
	ll ans=0;
	for(ll i=1;i<=n+1;i++) ups(ans,f[0][i]);
    cout<<ans<<"\n";
    return 0;
}
```
:::
