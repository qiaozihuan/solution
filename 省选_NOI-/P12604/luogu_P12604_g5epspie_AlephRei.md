一开始疑惑什么时候开发出来查询任意两点最短路的科技，然后发现不一定是简单路。一方面想到了最大异或路径，但是感觉没那么适配。

对于路径 $x_1\to x_2\to \cdots\to x_K$，设 $a_i$ 是路径上 $x_i\to x_{i+1}$ 边的权值，则答案可以表示成 $(\sum (2k_i+1)a_i)\bmod z$，其中 $k_i$ 是任意整数（因为取模，可以为负）。先不考虑取模，由于裴蜀定理，$\sum 2k_ia_i$ 的值可以取遍 $2\gcd_{i=1}^{K-1}\{a_i\}$ 的所有倍数。

设**所有**边权 $w$ 的 $\gcd$ 为 $D$。我们考虑答案的**下界**，我们证明无论取哪个路径都可以通过在不变 $(\sum a_i)\bmod z$ 的情况下，把所有的边权 $w$ 都纳入 $a_i$，考虑对原来的路径扩展，譬如 $u$ 是路径上的点，$v$ 是和 $u$ 相邻的点（不必不在路径上），加入 $z$ 个 $(u,v)$ 和 $(v,u)$。由于图连通知道是可以的。

我们知道 $D|\sum a_i$，若 $\frac{\sum a_i}{D}$ 可以是偶数，则答案就是 $0$，否则答案必须是 $D$ 的奇数倍 $\bmod z$，也就是 $D\bmod \gcd(2D,z)$。为了判定 $\frac{\sum a_i}{D}$ 能否是偶数，考虑 $w$ 变成 $\frac{w}{D}\bmod 2$，对于 $w=0$ 的 $(u,v)$，把 $(u,v)$ 缩成一个点。即询问 $x$ 到 $y$ 是否能有偶数条边。当且仅当新图是二分图，且 $x,y$ 不同部分时**不**可以。

注意特判 $D=0$ 也就是所有边都是 $0$，答案显然是 $0$。

Code：

```cpp
#include<bits/stdc++.h>
#include<ext/pb_ds/assoc_container.hpp>
#include<ext/pb_ds/tree_policy.hpp>
#include<ext/pb_ds/hash_policy.hpp>
using namespace std;
using namespace __gnu_pbds;
#define ll long long
#define ull unsigned ll
#define db double
#define ldb long db
#define mp make_pair
#define fi first
#define se second
#define pii pair<int,int>
#define pbI push_back
#define inf 1000000000
#define mdI int mid=(l+r)>>1
#define lowbit(x) ((x)&(-(x)))
#define ppc(x) __builtin_popcount(x)
#define rep(a,b,c) for(signed a=b;a<=c;a++)
#define vep(a,b,c) for(signed a=b;a>=c;a--)
#define gint __int128_t
#define MOD 998244353
#define MAXN 1000010
#define gc() getchar()
int qread(){
    char o=gc();int f=1,x=0;
    for(;!isdigit(o);o=gc())if(o=='-')f=-1;
    for(;isdigit(o);o=gc())x=x*10+o-'0';
    return f*x;
}
void chmi(int &x,int y){x=min(x,y);}
void chmx(int &x,int y){x=max(x,y);}
void chmd(int &x,ll y){x=x+y;if(x>=MOD)x-=MOD;}
ll qp(gint a,ll b=MOD-2,ll p=MOD){gint rs=1;while(b){if(b&1)rs=rs*a%p;a=a*a%p;b>>=1;}return rs;}
int FL;
void zini(){FL=clock();}
void zeit(){cerr<<(clock()-FL)*1.0/CLOCKS_PER_SEC<<endl;}
bool FLA;
int n,m,q,D;
int U[MAXN],V[MAXN],W[MAXN],fa[MAXN];
int getfa(int x){if(fa[x]==x)return x;return fa[x]=getfa(fa[x]);}
bool can;int col[MAXN];
vector<int>vec[MAXN];
void dfs(int u,int c){
	if(col[u]){if(c!=col[u])can=0;return;}col[u]=c;
	for(auto v:vec[u])dfs(v,c^3);
}
bool FLB;
void Ready(int T,int subtask_id){
	cerr<<((&FLB)-(&FLA))/1024.0/1024<<endl;
}
void Set(int N,int M,int Q,vector<int>u,vector<int>v,vector<int>w){
	rep(i,1,n)col[i]=0,vec[i].clear();
	n=N,m=M,q=Q;
	D=0;
	rep(i,1,m){
		U[i]=u[i-1],V[i]=v[i-1],W[i]=w[i-1];
		D=__gcd(D,W[i]);
	}
	if(D){
		rep(i,1,n)fa[i]=i;
		rep(i,1,m){
			W[i]/=D;
			if(!(W[i]&1)){
				fa[getfa(U[i])]=getfa(V[i]);
			}
		}
		can=1;
		rep(i,1,m){
			if(W[i]&1){
				vec[getfa(U[i])].pbI(getfa(V[i]));
				vec[getfa(V[i])].pbI(getfa(U[i]));
			}
		}
		dfs(getfa(1),1);
	}
}
int Go(int x,int y,int z){
	if(!D||!can||col[getfa(x)]==col[getfa(y)]){return 0;}
	else{return D%__gcd(2*D,z);}
}
```
