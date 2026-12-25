如果 CSP-S T4 这个难度那我得乐开花了哥们。

首先看到排序网络问题就有一步经典转化：$\forall x$，构建一个新序列 $b_i$，将 $a_i\ge x$ 的 $i$ 对应的 $b_i$ 设为 $1$，将 $a_i<x$ 的 $i$ 对应的 $b_i$ 设为 $0$，那么一个正整数序列 $a$ 合法当且仅当对于所有 $x$，01 序列 $b$ 合法。

那么现在我们考虑从小到大扫描 $x$，考察 $b$ 的变化过程，是从初始全 $0$ 的一个序列，到某个值的时候将对应的若干个位置变成 $1$，最终变成一个全 $1$ 序列。那么这样就有一个很简单的 $\mathcal O(V2^nn+2^nm)$ 做法：预处理出每个 $b$ 序列是否合法（直接带进去跑一遍），再将 $b$ 序列作为状态进行状压 dp，每次转移做一个高维前缀和。

但是我们发现对于一个序列 $a$，只有在 $a$ 中出现过的值的转移是有意义的，剩下的转移都是不改变状态的。那么我们可以记录变化的次数并强制每次转移至少加入一个二进制位。最终假设有 $c$ 次变化，就有一个 $\binom{V}{c}$ 的系数。时间复杂度 $\mathcal O(2^nn^2+2^nm)$，可以通过。

```cpp
#include<bits/stdc++.h>
typedef long long ll;
typedef long double ld;
typedef unsigned long long ull;
#define pii pair<ll,ll>
#define rep(i,a,b) for(ll i=(a);i<=(b);++i)
#define per(i,a,b) for(ll i=(a);i>=(b);--i)
using namespace std;
bool Mbe;
ll read(){
    ll x=0,f=1;char ch=getchar();
    while(ch<'0'||ch>'9'){if(ch=='-')f=-1;ch=getchar();}
    while(ch>='0'&&ch<='9'){x=x*10+ch-'0';ch=getchar();}
    return x*f;
}
void write(ll x){
    if(x<0)putchar('-'),x=-x;
    if(x>9)write(x/10);
    putchar(x%10+'0');
}
const ll Mod=1e9+7;
ll n,V,m,A[509],B[509],dp[20][(1<<18)+5],f[(1<<18)+5];
bool valid[(1<<18)+5];
ll pw(ll x,ll p){
    ll res=1;
    while(p){
        if(p&1)res=res*x%Mod;
        x=x*x%Mod,p>>=1;
    }
    return res;
}
ll C(ll x,ll y){
    if(x<y||y<0)return 0;
    ll res=1;
    per(i,x,x-y+1)res=res*i%Mod;
    per(i,y,1)res=res*pw(i,Mod-2)%Mod;
    return res;
}
bool Med;
int main(){
    cerr<<fabs(&Med-&Mbe)/1048576.0<<"MB\n";
    n=read(),V=read(),m=read();
    rep(i,1,m)A[i]=read(),B[i]=read();
    rep(i,0,(1<<n)-1){
        ll s=i,pc=n-__builtin_popcount(i);
        rep(j,1,m){
            ll a=A[j],b=B[j];
            if((s>>(a-1))&1){
                if(!((s>>(b-1)&1)))s^=(1<<(a-1))^(1<<(b-1));
            }
        }
        valid[i]=1;
        rep(j,0,n-1){
            if(j<pc){
                if((s>>j)&1)valid[i]=0;
            }
            else {
                if(!((s>>j)&1))valid[i]=0;
            }
        }
    }
    dp[0][0]=1;
    rep(i,1,n){
        rep(j,0,(1<<n)-1)f[j]=dp[i-1][j];
        rep(j,0,n-1){
            rep(k,0,(1<<n)-1){
                if((k>>j)&1)f[k]=(f[k]+f[k^(1<<j)])%Mod;
            }
        }
        rep(j,0,(1<<n)-1){
            if(valid[j])dp[i][j]=(f[j]-dp[i-1][j]+Mod)%Mod;
            else dp[i][j]=0;
        }
    }
    ll ans=0;
    rep(i,1,n)ans=(ans+C(V,i)*dp[i][(1<<n)-1])%Mod;
    write(ans);
    cerr<<"\n"<<clock()*1.0/CLOCKS_PER_SEC*1000<<"ms\n";
    return 0;
}
```
