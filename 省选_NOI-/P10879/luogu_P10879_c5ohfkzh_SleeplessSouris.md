如何刻画一条路径？对于一条路径 $u\to v$，我们不妨效仿暴力 LCA，每次让编号较大的那个点向上跳。

用 dp 来记录这个过程。设 $f_{u,v}(u>v)$ 表示从初始路径跳到 $u\to v$ 这条路径的概率，那么转移就是 $f_{u,v}\cdot \frac{1}{r_u-l_u+1} \to f_{p,v}(p\in [l_u,r_u])$。注意转移到的 $(p,v)$ 如果满足 $p<v$ 需要交换一下 $p,v$。

这样就可以做到 $\mathcal O(n^3m)$ 了。发现可以用前缀和优化，这样就是 $\mathcal O(n^2m)$ 了。

实际上由于期望的线性性，我们根本没必要把 $m$ 条路径分别 dp，直接把对应的 $w$ 记在 $dp_{u,v}$ 上，做一遍转移就行了。时间复杂度 $\mathcal O(n^2+m)$。我认为这是好题，出题人很牛。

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
const ll N=5009,Mod=998244353;
ll pw(ll x,ll p){
    ll res=1;
    while(p){
        if(p&1)res=res*x%Mod;
        x=x*x%Mod,p>>=1;
    }
    return res;
}
ll n,m,L[N],R[N],dp[N][N],row[N][N],col[N][N],ans[N];
ll fac[N],ifac[N],inv[N];
bool Med;
int main(){
    cerr<<fabs(&Med-&Mbe)/1048576.0<<"MB\n";
    n=read();
    rep(i,2,n)L[i]=read(),R[i]=read();
    m=read();
    while(m--){
        ll x=read(),y=read(),w=read();
        if(x==y)continue;
        if(x<y)swap(x,y);
        dp[x][y]=(dp[x][y]+w)%Mod;
    }
    fac[0]=1;
    rep(i,1,n)fac[i]=fac[i-1]*i%Mod;
    ifac[n]=pw(fac[n],Mod-2);
    per(i,n-1,0)ifac[i]=ifac[i+1]*(i+1)%Mod;
    rep(i,1,n)inv[i]=ifac[i]*fac[i-1]%Mod;
    per(j,n,1){
        per(i,n,j){
            row[i][j]=(row[i][j]+row[i][j+1])%Mod;
            col[i][j]=(col[i][j]+col[i+1][j])%Mod;
            dp[i][j]=(dp[i][j]+row[i][j]+col[i][j])%Mod;
            ans[i]=(ans[i]+dp[i][j])%Mod;
            ll coef=dp[i][j]*inv[R[i]-L[i]+1]%Mod;
            if(L[i]>j){
                col[R[i]][j]=(col[R[i]][j]+coef)%Mod;
                col[L[i]-1][j]=(col[L[i]-1][j]-coef+Mod)%Mod;
            }
            else if(R[i]<j){
                row[j][R[i]]=(row[j][R[i]]+coef)%Mod;
                row[j][L[i]-1]=(row[j][L[i]-1]-coef+Mod)%Mod;
            }
            else {
                col[R[i]][j]=(col[R[i]][j]+coef)%Mod;
                col[j][j]=(col[j][j]-coef+Mod)%Mod;
                row[j][j-1]=(row[j][j-1]+coef)%Mod;
                row[j][L[i]-1]=(row[j][L[i]-1]-coef+Mod)%Mod;
            }
        }
    }
    rep(i,2,n)write(ans[i]),putchar(' ');
    cerr<<"\n"<<clock()*1.0/CLOCKS_PER_SEC*1000<<"ms\n";
    return 0;
}
```
