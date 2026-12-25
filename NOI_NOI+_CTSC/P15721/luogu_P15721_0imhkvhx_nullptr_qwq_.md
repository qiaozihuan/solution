非常好签到题。

考虑 $1$ 是如何被消除的，显然尽量操作为 $2$ 是最优的，讨论几种情况，可以得到最终的判定：

- 存在 $1\leq p\leq n$ 使得 $\forall 1\leq i\leq p$ 满足 $[1,i]$ 连通，且 $\forall p<i\leq n$ 满足 $[i+1,n]$ 连通。

对每条边断开后形成的 $2(n-1)$ 个本质不同的子树计算所有根的拓扑序数量即可，容易换根求。对于最终答案放到极长的 $[1,i]$ 连通的 $p$ 求，枚举断开的那条边即可，注意容斥掉并非极长的情况。

时间复杂度 $\mathcal O(n^2)$。

``` cpp
#include<bits/stdc++.h>
#define bll __int128
#define ull unsigned long long
#define ll long long
#define uint unsigned
#define pb push_back
#define mkp make_pair
#define fi first
#define se second
#define inf 1000000000
#define infll 1000000000000000000ll
#define pii pair<int,int>
#define rep(i,a,b,c) for(int i=(a);i<=(b);i+=(c))
#define per(i,a,b,c) for(int i=(a);i>=(b);i-=(c))
#define F(i,a,b) for(int i=a,i##end=b;i<=i##end;i++)
#define dF(i,a,b) for(int i=a,i##end=b;i>=i##end;i--)
#define eb emplace_back
#define SZ(x) ((int)x.size())
#define all(x) x.begin(),x.end()
#define lowbit(x) ((x)&(-(x)))
using namespace std;
bool ST;
void fre(){
	// freopen("color.in","r",stdin),freopen("color.out","w",stdout);
}
template<typename T>inline void chkmax(T &x,const T &y){ x=std::max(x,y); }
template<typename T>inline void chkmin(T &x,const T &y){ x=std::min(x,y); }
const int maxn=3005,mod=998244353;
inline int qpow(int x,ll y){ int res=1;for(;y;y>>=1,x=1ull*x*x%mod)if(y&1)res=1ull*res*x%mod;return res; }
inline int add(int x,int y){ return x+y>=mod?x+y-mod:x+y; }
inline int sub(int x,int y){ return x>=y?x-y:x+mod-y; }
inline void inc(int&x,int y){ x=x+y>=mod?x+y-mod:x+y; }
inline void dec(int&x,int y){ x=x>=y?x-y:x+mod-y; }
int n,eu[maxn],ev[maxn],fac[maxn],inv[maxn];
vector<int>g[maxn],e[maxn];
int siz[maxn];
int sol(vector<pii>E){
	if(E.empty())return 1;
	F(i,1,n)e[i].clear();
	int rt=0,cnt=0;
	for(auto&[u,v]:E)e[u].push_back(v),e[v].push_back(u),rt=u;
	int res=0,val=1;
	auto dfs1=[&](auto&self,int u,int fa)->void{
		siz[u]=1,++cnt;
		for(int&v:e[u])if(v^fa)self(self,v,u),siz[u]+=siz[v];
		val=1ull*val*inv[siz[u]]%mod;
	}; dfs1(dfs1,rt,0);
	auto dfs2=[&](auto&self,int u,int fa,int x)->void{
		inc(res,x);
		for(int&v:e[u])if(v^fa)self(self,v,u,1ull*x*inv[cnt-siz[v]]%mod*siz[v]%mod);
	}; dfs2(dfs2,rt,0,val);
	res=1ull*res*fac[cnt]%mod;
	return res;
}
int f[maxn][2];
void solve(){
	cin>>n,fac[0]=1;
	F(i,1,n)fac[i]=1ull*fac[i-1]*i%mod,inv[i]=qpow(i,mod-2);
	F(i,1,n-1){
		int u,v;cin>>u>>v,eu[i]=u,ev[i]=v;
		g[u].push_back(v),g[v].push_back(u);
	}
	F(i,1,n-1){
		vector<pii>E;
		int zsy;
		auto dfs=[&](auto&self,int u,int fa)->void{
			if(fa!=zsy)E.push_back({u,fa});
			for(int&v:g[u])if(v^fa)self(self,v,u);
		};
		F(o,0,1){
			E.clear();
			if(o)zsy=eu[i],dfs(dfs,ev[i],eu[i]);
			else zsy=ev[i],dfs(dfs,eu[i],ev[i]);
			f[i][o]=sol(E);
		}
	}
	int ans=0;
	F(i,1,n-1)F(o,0,1){
		int u=o?ev[i]:eu[i],v=o?eu[i]:ev[i];
		int deg=SZ(g[v])-1;
		if(deg==0)continue;
		int val=f[i][o^1];
		if(deg==1){
			int id=0;
			F(j,1,n-1)if(i!=j){
				if(eu[j]==v||ev[j]==v)id=j;
			}
			if(eu[id]==v)dec(val,f[id][1]);
			else dec(val,f[id][0]);
		}
		val=1ull*val*f[i][o]%mod;
		inc(ans,val);
	}
	vector<pii>all;
	F(i,1,n-1)all.push_back({eu[i],ev[i]});
	inc(ans,sol(all));
	cout<<ans<<'\n';
}
bool ED;
signed main(){
	fre(),ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	int zsy=1;
	F(____,1,zsy)solve();
	cerr<<"time used: "<<(double)clock()/CLOCKS_PER_SEC<<endl;
	cerr<<"memory used: "<<abs(&ST-&ED)/1024.0/1024.0<<" MB"<<endl;
}
// g++ color.cpp -o a -std=c++14 -O2
```
