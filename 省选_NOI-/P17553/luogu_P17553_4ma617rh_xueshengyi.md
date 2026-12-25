不难发现，对于 $A$ 中的边 $e=(p,c)$，记 $c$ 的子树的 $dfs$ 序区间为 $[L,R]$，在 $B$ 中的边 $f$ 满足在 $c\rightarrow p$ 的路径上，且 $f$ 两端满足一个点在 $[L,R]$ 中，另一个在 $[L,R]$ 外时合法。寻找跨出边即可。

将 $c\rightarrow p$ 拆成 $c\rightarrow lca$ 和  $lca\rightarrow p$ ，倍增往上跳即可，维护一下最大与最小值。往下跳的时候二分即可。

时间复杂度 $O(n\log^2 n)$。

```cpp
#include <bits/stdc++.h>
using namespace std;

#define For(i,x,y,...) for(int i=(x),##__VA_ARGS__;i<=(y);++i)
#define foR(i,x,y,...) for(int i=(x),##__VA_ARGS__;i>=(y);--i)
#define Rep(i,x,y,...) for(int i=(x),##__VA_ARGS__;i<(y);++i)
#define endl '\n'
typedef long long ll;
#define fi first
#define se second
#define PII pair<int,int>
#define me(s,x) memset(s,x,sizeof s)
#define pb emplace_back
#define inf 0x3f3f3f3f

#define LOCAL
template<typename T>ostream&operator<<(ostream&os,const vector<T>&v)
{
	os<<"[";
	for(int i=0;i<v.size();++i){os<<v[i];if(i!=v.size()-1)os<<", ";}
	os<<"]";
	return os;
}
template<typename T>ostream&operator<<(ostream&os,const set<T>&s){
	os<<"{";bool first=1;
	for(const auto&x:s){if(!first)os<<", ";os<<x;first=0;}
	os<<"}";
	return os;
}
template<typename K,typename V>ostream&operator<<(ostream&os,const map<K,V>&m){
	os<<"{";bool first=1;
	for(const auto&p:m){if(!first)os<<", ";os<<p.fi<<":"<<p.se;first=0;}
	os<<"}";
	return os;
}
template<typename A,typename B>ostream&operator<<(ostream&os,const pair<A,B>&p){
	return os<<"("<<p.fi<<", "<<p.se<<")";
}
#ifdef LOCAL
#define debug(...) cerr<<"["<<#__VA_ARGS__<<"]:",debug_out(__VA_ARGS__)
void debug_out(){cerr<<endl;}
template<typename Head,typename... Tail>
void debug_out(Head H,Tail... T){
	cerr<<" "<<H;
	debug_out(T...);
}
#else
#define debug(...) 42
#endif

template<typename T=int>T read(){T x;cin>>x;return x;}
const int mod=1e9+7;
struct mint{
	int x;mint(int x=0):x(x<0?x+mod:x<mod?x:x-mod){}
	mint(ll y){y%=mod,x=y<0?y+mod:y;}
	mint& operator += (const mint &y){x=x+y.x<mod?x+y.x:x+y.x-mod;return *this;}
	mint& operator -= (const mint &y){x=x<y.x?x-y.x+mod:x-y.x;return *this;}
	mint& operator *= (const mint &y){x=1ll*x*y.x%mod;return *this;}
	friend mint operator + (mint x,const mint &y){return x+=y;}
	friend mint operator - (mint x,const mint &y){return x-=y;}
	friend mint operator * (mint x,const mint &y){return x*=y;}
};mint Pow(mint x,ll y=mod-2){mint z(1);for(;y;y>>=1,x*=x)if(y&1)z*=x;return z;}
mint fPow(mint x,ll y){mint z(1);for(;y;y>>=1,x*=x)if(y&1)z*=x;return z;}
const int N=2e5+5;
vector<int> ea[N];
vector<PII> eb[N];
struct edgeedge{int u,v;}edge[N];
int dfn[N],lst[N],fa[N],fae[N],dep[N],fA[N];
int f[20][N],mx[20][N],mn[20][N];
int n,tim;
inline void dfsa(int u,int fa){
	fA[u]=fa;
	dfn[u]=++tim;
	for(auto v:ea[u]){
		if(v==fa) continue;
		dfsa(v,u);
	}
	lst[u]=tim;
}
inline void dfsb(int u,int faa,int de){
	dep[u]=de;
	fa[u]=faa;
	for(auto [v,id]:eb[u]){
		if(v==faa) continue;
		fae[v]=id;
		dfsb(v,u,de+1);
	}
}
inline int LCA(int x,int y){
	if(dep[x]<dep[y]) swap(x,y);
	foR(i,19,0) if(dep[f[i][x]]>=dep[y]) x=f[i][x];
	if(x==y) return x;
	foR(i,19,0) if(f[i][x]!=f[i][y]) x=f[i][x],y=f[i][y];
	return f[0][x];
}
inline int anc(int x,int s){
	foR(i,19,0) if(s&(1<<i)) x=f[i][x];
	return x;
}
inline PII doit(int u,int s){
	int mnx=INT_MAX,mxx=-INT_MAX;
	foR(i,19,0){
		if(s&(1<<i)){
			mnx=min(mnx,mn[i][u]);
			mxx=max(mxx,mx[i][u]);
			u=f[i][u];
		}
	}
	return {mnx,mxx};
}
void MAIN(){
	cin>>n;
	Rep(i,1,n,u,v){
		cin>>u>>v;
		edge[i]={u,v};
		ea[u].pb(v),ea[v].pb(u);
	}
	Rep(i,1,n,u,v){
		cin>>u>>v;
		eb[u].pb(v,i),eb[v].pb(u,i);
	}
	dfsa(1,0),dfsb(1,0,1);
	For(i,1,n) f[0][i]=fa[i],mx[0][i]=mn[0][i]=dfn[i];
	For(i,1,19)For(j,1,n) f[i][j]=f[i-1][f[i-1][j]];
	For(i,1,19)For(j,1,n) mx[i][j]=max(mx[i-1][j],mx[i-1][f[i-1][j]]),mn[i][j]=min(mn[i-1][j],mn[i-1][f[i-1][j]]);
	Rep(i,1,n){
		int p,c;
		if(fA[edge[i].u]==edge[i].v) p=edge[i].v,c=edge[i].u;
		else p=edge[i].u,c=edge[i].v;
		int l=dfn[c],r=lst[c];
		int lca=LCA(c,p);
		int v=c;
		foR(t,19,0){
			int v2=f[t][v];
			if(v2==0||dep[v2]<dep[lca]) continue;
			int L=min(mn[t][v],dfn[v2]);
			int R=max(mx[t][v],dfn[v2]);
			if(L>=l&&R<=r) v=v2;
		}
		if(v!=lca){
			cout<<fae[v]<<endl;
		}else{
			int lo=0,hi=dep[p]-dep[lca],res=0;
			while(lo<=hi){
				int mid=lo+hi>>1;
				int u=anc(p,dep[p]-dep[lca]-mid);
				auto [mnx,mxx]=doit(u,mid+1);
				if(mnx>=l&&mxx<=r){
					lo=mid+1;
					res=mid;
				}
				else hi=mid-1;
			}
			cout<<fae[anc(p,dep[p]-dep[lca]-res-1)]<<endl;
		}
	}
}signed main(){
	ios::sync_with_stdio(0),cin.tie(nullptr),cout.tie(nullptr);
	int t=1;while(t--){
		MAIN();
	}
	return 0;
}
```
