考虑如何判断一个序列满足条件，按照 $[a_i\le x]$ 转化为 01 序列，可以 $O(2^nm)$ 预处理出每个 01 序列是否合法。

设序列中共有 $k$ 种数，分别对应 01 序列 $S_1,\dots,S_k$，则有 $S_i\subsetneq S_{i+1}$ 且 $S_i$ 合法。

设 $f_{s,k}$ 表示 $S_k=s$ 的方案数，转移枚举 $S_{k-1}$ 可得高维前缀和形式。最终答案为 $\sum_{i}f_{U,i}\binom{V}{i}$，组合数暴力计算即可。

时间复杂度 $O(2^n(n^2+m))$。

:::success[点击查看参考代码]
```cpp
#include<bits/stdc++.h>
#define TIME chrono::duration_cast<chrono::milliseconds>(chrono::high_resolution_clock::now().time_since_epoch()).count()
#define rep(i,l,r) for(int qwp=(r),i=(l);i<=qwp;i++)
#define per(i,r,l) for(int qwp=(l),i=(r);i>=qwp;i--)
using namespace std;
namespace ax_by_c{
typedef unsigned long long ll;
constexpr ll mod=1e9+7;
constexpr int N=20;
constexpr int M=505;
constexpr int S=(1<<18)+5;
ll ksm(ll a,ll b,ll p){a%=p;ll r=1;while(b){if(b&1)r=r*a%p;a=a*a%p,b>>=1;}return r%p;}
inline ll inv(ll x){return ksm(x,mod-2,mod);}
ll BC(int n,int m){if(n<m||m<0)return 0;ll p=1,q=1;rep(i,1,m)p=p*(n-i+1)%mod,q=q*i%mod;return p*inv(q)%mod;}
inline void add(ll &x,const ll &y){x=((x+y>=mod)?(x+y-mod):(x+y));}
inline void dec(ll &x,const ll &y){x=((x<y)?(x+mod-y):(x-y));}
int n,m,k,a[M],b[M];
int msk;bool w[S];ll f[N][S];
void main(){
    scanf("%d%d%d",&n,&k,&m);rep(i,1,m)scanf("%d%d",&a[i],&b[i]),a[i]=1<<(a[i]-1),b[i]=1<<(b[i]-1);
    msk=(1<<n)-1,w[0]=1;rep(s,1,msk){int x=s;rep(i,1,m)if((x&a[i])&&!(x&b[i]))x^=a[i]^b[i];w[s]=(x+(x&(-x))-1==msk);}
    add(f[0][0],1);
    rep(i,1,n){
        rep(s,0,msk)f[i][s]=f[i-1][s];
        rep(j,0,n-1)rep(s,0,msk)if(s&(1<<j))add(f[i][s],f[i][s^(1<<j)]);
        rep(s,0,msk){dec(f[i][s],f[i-1][s]);if(!w[s])f[i][s]=0;}
    }
    ll ans=0;rep(i,0,n)add(ans,f[i][msk]*BC(k,i)%mod);printf("%lld\n",ans);
}
}
int main(){
    auto ST=TIME;
    ax_by_c::main();
    auto ED=TIME;
    cerr<<"\nTIME:"<<ED-ST<<'\n';
    return 0;
}
/*
g++ -O2 -std=c++14 -static "-Wl,--stack=1024000000" A.cpp -o A.exe
A.exe
*/
```
:::
