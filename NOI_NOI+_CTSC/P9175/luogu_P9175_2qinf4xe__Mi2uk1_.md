询问相当于我们要让路径上的最小值最大，考虑整体二分。

先对所有速度离散化，设当前二分中点为 $mid$，我们要把所有升级前最大速度小于 $mid$ 的边全部升级，然后对于每一个询问，检查 $u,v$ 到中所有需要升级的边的代价之和是否超过此询问限制的最大花费。这个东西可以树上差分一下，设当前 $u$ 到根上所有需要升级的边代价之和为 $d_u$，则询问的代价和为 $d_u+d_v-2\times d_{\operatorname{lca(u,v)}}$。并且如果存在升级后扔小于当前二分中点的边就直接返回非法。

接下来考虑如何维护 $d$ 数组。由于每次加入一条边的贡献时修改形如一个子树加，所以可以用树状数组维护。

但是注意二分到 $mid$ 时所有小于等于 $mid$ 的修改都需要被执行，所以我们可以，处理完修改后先递归右子树（$mid+1\sim R$），然后撤销 $L\sim mid$ 的贡献再递归左子树（$L\sim mid$）。

视 $n,q$ 同阶，总复杂度 $O(n\log^2 n)$。

[AC record](https://www.luogu.com.cn/record/269235566)

```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define ull unsigned long long
#define pii pair<int,int>
#define pll pair<long long,long long>
#define i28 __int128 
#define INF (int)(1e9)
#define fir first
#define sec second
#define pb push_back
#define eb emplace_back

const int N=1e5+9,M=5e5+9;
const int MOD=998244353,base=251;
const double eps=1e-8;
inline void chkmax(int &x,int y){x=x<y?y:x;}
inline void chkmin(int &x,int y){x=x<y?x:y;}
inline void chkmax(ll &x,ll y){x=x<y?y:x;}
inline void chkmin(ll &x,ll y){x=x<y?x:y;}
inline int lowbit(int x){return x&(-x);}
int qpow(int a,int b,int p){
    int ret=1;
    while(b){
        if(b&1) ret=1ll*ret*a%p;
        a=1ll*a*a%p;
        b>>=1;
    }
    return ret; 
}

int n,q,up;
vector<tuple<int,int,int,int> > G[N];
// v lstv nxtv cost
int dep[N],mi[N][29],dfn[N],idx,siz[N];
int get(int u,int v){return dep[u]<dep[v]?u:v;} 
void dfs(int u,int fa){
	mi[dfn[u]=++idx][0]=fa;
	dep[u]=dep[fa]+1;
	siz[u]=1;
	for(auto y:G[u]){
		int v=get<0>(y);
		if(v==fa) continue;
		dfs(v,u);
		siz[u]+=siz[v];
	}
}
int lca(int u,int v){
	if(u==v) return u;
	if(dfn[u]>dfn[v]) swap(u,v);
	int j=__lg(dfn[v]-(dfn[u]+1)+1);
	return get(mi[dfn[u]+1][j],mi[dfn[v]-(1<<j)+1][j]); 
} 
int a[N],b[N],ans[N]; 
ll e[N]; 
ll d[N],pd[N]; 
void modify(int u,ll val){
	for(;u<=n;u+=lowbit(u))
		d[u]+=val; 
} 
ll query(int u){
	ll ret=0;
	for(;u;u-=lowbit(u))
		ret+=d[u];
	return ret;
}
void modifyp(int u,ll val){
	for(;u<=n;u+=lowbit(u))
		pd[u]+=val; 
} 
ll queryp(int u){
	ll ret=0;
	for(;u;u-=lowbit(u))
		ret+=pd[u];
	return ret;
}

int lsh[N<<1],tot;
vector<tuple<int,int,ll> > df[N<<1],pf[N<<1];
// L R coef
void solve(vector<int> v,int l,int r){
	if(v.empty()) return ; 
	if(l==r){
		int mid=l+r>>1;
		for(int i=l;i<=mid;++i){
			for(auto y:df[i]){
				int L=get<0>(y),R=get<1>(y);
				ll val=get<2>(y);
				modify(L,val);
				modify(R+1,-val);
			}
		} 
		for(int i=l;i<=mid;++i){
			for(auto y:pf[i]){
				int L=get<0>(y),R=get<1>(y);
				ll val=get<2>(y);
				modifyp(L,val);
				modifyp(R+1,-val);
			}
		} 
		
		for(auto id:v){
			int pp=lca(a[id],b[id]); 
			ll uu=query(dfn[a[id]])+query(dfn[b[id]])
				  -2*query(dfn[pp]);
			ll vv=queryp(dfn[a[id]])+queryp(dfn[b[id]])
			  	  -2*queryp(dfn[pp]);
			if(uu<=e[id] && !vv) chkmax(ans[id],l);
		} 
		for(int i=l;i<=mid;++i){
			for(auto y:df[i]){
				int L=get<0>(y),R=get<1>(y);
				ll val=get<2>(y);
				modify(L,-val);
				modify(R+1,val);
			}
		}
		for(int i=l;i<=mid;++i){
			for(auto y:pf[i]){
				int L=get<0>(y),R=get<1>(y);
				ll val=get<2>(y);
				modifyp(L,-val);
				modifyp(R+1,val);
			}
		} 
		return ;
	}; 
	vector<int> L,R;
	int mid=l+r>>1;
	for(int i=l;i<=mid;++i){
		for(auto y:df[i]){
			int L=get<0>(y),R=get<1>(y);
			ll val=get<2>(y);
			modify(L,val);
			modify(R+1,-val);
		}
	} 
	for(int i=l;i<=mid;++i){
		for(auto y:pf[i]){
			int L=get<0>(y),R=get<1>(y);
			ll val=get<2>(y);
			modifyp(L,val);
			modifyp(R+1,-val);
		}
	} 
	
	for(auto id:v){
		int pp=lca(a[id],b[id]); 
		ll uu=query(dfn[a[id]])+query(dfn[b[id]])
			  -2*query(dfn[pp]);
		ll vv=queryp(dfn[a[id]])+queryp(dfn[b[id]])
			  -2*queryp(dfn[pp]);
		if(uu<=e[id] && !vv){
			R.pb(id);
			chkmax(ans[id],mid); 
		}
		else L.pb(id);
	} 
	solve(R,mid+1,r);
	for(int i=l;i<=mid;++i){
		for(auto y:df[i]){
			int L=get<0>(y),R=get<1>(y);
			ll val=get<2>(y);
			modify(L,-val);
			modify(R+1,val);
		}
	}
	for(int i=l;i<=mid;++i){
		for(auto y:pf[i]){
			int L=get<0>(y),R=get<1>(y);
			ll val=get<2>(y);
			modifyp(L,-val);
			modifyp(R+1,val);
		}
	} 
	solve(L,l,mid);
}
void Mian(){
	cin>>n;
	for(int i=1;i<n;++i){
		int u,v,a,c,b; cin>>u>>v>>a>>c>>b;
		G[u].pb(make_tuple(v,a,b,c));
		G[v].pb(make_tuple(u,a,b,c));
		chkmax(up,b); 
		lsh[++tot]=a; lsh[++tot]=b;
	}
	dfs(1,0);
	for(int j=1;j<=19;++j)
		for(int i=1;i+(1<<j)-1<=n;++i)
			mi[i][j]=get(mi[i][j-1],mi[i+(1<<(j-1))][j-1]);
	sort(lsh+1,lsh+tot+1);
	tot=unique(lsh+1,lsh+tot+1)-lsh-1;
	for(int u=1;u<n;++u){
		for(auto y:G[u]){
			int v=get<0>(y),lstv=get<1>(y),nxtv=get<2>(y),cost=get<3>(y); 
			if(dep[v]<dep[u]) continue; 
			lstv=lower_bound(lsh+1,lsh+tot+1,lstv)-lsh;
			nxtv=lower_bound(lsh+1,lsh+tot+1,nxtv)-lsh;
			df[lstv+1].pb(make_tuple(dfn[v],dfn[v]+siz[v]-1,cost));
			df[nxtv+1].pb(make_tuple(dfn[v],dfn[v]+siz[v]-1,-cost));
			pf[nxtv+1].pb(make_tuple(dfn[v],dfn[v]+siz[v]-1,1));  
		} 
	}
	cin>>q;
	for(int i=1;i<=q;++i) cin>>a[i]>>b[i]>>e[i];
	vector<int> tmp; for(int i=1;i<=q;++i) tmp.pb(i); 
	solve(tmp,1,tot);
	for(int i=1;i<=q;++i) cout<<lsh[ans[i]]<<'\n';
}
void Mianclr(){
	
}
signed main(){
    ios::sync_with_stdio(false);
    cin.tie(0); cout.tie(0);
	
	//freopen("P5047_1.in","r",stdin);
	//freopen("P5047_1.op","w",stdout);
	
    int c,T=1; //cin>>T;
    while(T--){
    	Mian();
		Mianclr(); 
	}
}
```
