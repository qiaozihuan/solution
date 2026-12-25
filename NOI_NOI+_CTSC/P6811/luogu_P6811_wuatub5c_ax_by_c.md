考虑该序列的子序列自动机，显然有 $f_0=1,f_i=\sum_{j=i-m}^{i-1}f_j=f_{i-1}-f_{i-m-1}$，答案即为 $\sum f$。

考虑其前缀和，有 $s_0=1,s_i=2s_{i-1}-s_{i-m-1}$，答案即为 $s_n$。

考虑组合意义，从 $n$ 开始往前跳 $1$ 步有 $2$ 的权值，往前跳 $m+1$ 步有 $-1$ 的权值，求跳到 $0$ 的所有路径的权值乘积的和。

枚举跳 $m+1$ 步的次数 $i$，则答案为 $\sum_{i=0}^{\lfloor\frac{n}{m+1}\rfloor}(-1)^i2^{n-(m+1)i}\binom{n-mi}{i}$，可以 $O(\frac{n}{m+1})$ 计算。

直接预处理所有 $m$ 的答案，时间复杂度调和级数 $O(n\ln n)$。

:::success[点击查看参考代码]
```cpp
#include<bits/stdc++.h>
#define rep(i,l,r) for(int i=(l),qwp=(r);i<=qwp;i++)
#define per(i,r,l) for(int i=(r),qwp=(l);i>=qwp;i--)
#define repll(i,l,r) for(ll i=(l),qwp=(r);i<=qwp;i++)
#define perll(i,r,l) for(ll i=(r),qwp=(l);i>=qwp;i--)
#define pb push_back
#define ins insert
#define clr clear
#define ers(S,X) (S).erase((S).find((X)))
#define uset unordered_set
#define umap unordered_map
#define mset multiset
#define pct __builtin_popcountll
using namespace std;
namespace ax_by_c{
typedef unsigned long long ull;
typedef long long ll;
typedef long double db;
constexpr ll mod=1e9+7;
constexpr int N=1e6+5;
ll ksm(ll a,ll b,ll p){a=a%p;ll r=1;while(b){if(b&1)r=r*a%p;a=a*a%p,b>>=1;}return r%p;}
ll fac[N],inv[N],pw2[N];
void Init(int n){
    fac[0]=1;rep(i,1,n)fac[i]=fac[i-1]*i%mod;
    inv[n]=ksm(fac[n],mod-2,mod);per(i,n,1)inv[i-1]=inv[i]*i%mod;
    pw2[0]=1;rep(i,1,n)pw2[i]=pw2[i-1]*2%mod;
}
ll C(int n,int m){if(n<m||m<0)return 0;return fac[n]*inv[m]%mod*inv[n-m]%mod;}
int n,q;
ll ans[N];
void slv(int _csid,int _csi){
    scanf("%d%d",&n,&q);
    Init(n);
    rep(m,1,n)rep(j,0,n/(m+1)){
        if(j&1)ans[m]=(ans[m]-pw2[n-(m+1)*j]*C(n-m*j,j)%mod+mod)%mod;
        else ans[m]=(ans[m]+pw2[n-(m+1)*j]*C(n-m*j,j))%mod;
    }
    rep(_,1,q){int m;scanf("%d",&m),printf("%lld\n",ans[m]);}
}
void main(){
	// ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	int T=1,csid=-1;
	// scanf("%d",&csid);
	// scanf("%d",&T);
	// scanf("%d",&csid);
	rep(i,1,T)slv(csid,i);
}
}
int main(){string __name="";if(__name!="")freopen((__name+".in").c_str(),"r",stdin),freopen((__name+".out").c_str(),"w",stdout);ax_by_c::main();return 0;}
/*
g++ -std=c++14 -O2 -Wall -Wextra "-Wl,--stack=200000000" A.cpp -o A.exe
A.exe
*/
```
:::
