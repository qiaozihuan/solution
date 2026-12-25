每次折半值域，设当前最大值为 $V$，先递归处理 $a_i\le \frac V2$ 的答案，得到 $f_x$ 表示以 $x$ 结尾的序列数量。

假设有 $m$ 个数在 $(\frac V2,V]$ 内，那么 $x$ 会在这 $m$ 个数中进行若干次翻倍，直到 $x\in(\frac V2,V]$。发现这样做有个好处是，当 $x\le \frac V2$ 时 $x< a_i$，所以只需考虑跨越 $\frac V2$ 那一次。

求出 $g_{i,x}$ 表示经过 $i$ 次翻倍变成 $x$ 的方案，也就是对 $f$ 做 $i$ 次迪利克雷前缀和。对每个 $x$ 求出最小的 $p$ 使得 $a_p\ge x$，那么只有在 $p$ 之后才能变成 $x$。新的答案形如 $f'_x=\sum g_{i,x}(\binom mi-\binom pi)$。

总复杂度 $O(V\log V\log \log V)$，通过一些小优化可轻松拿下最优解。

```cpp
#include<set>
#include<map>
#include<queue>
#include<ctime>
#include<cstdio>
#include<vector>
#include<cassert>
#include<cstring>
#include<algorithm>
#define fi first
#define se second
#define ep emplace
#define ll long long
#define eb emplace_back
#define pii pair<int,int>
#define rg(x) x.begin(),x.end()
#define pc(x) __builtin_popcount(x)
#define rep(i,a,b) for(int i=a;i<=(b);++i)
#define per(i,a,b) for(int i=a;i>=(b);--i)
#define debug(...) fprintf(stderr,__VA_ARGS__)
#define FIO(FILE) freopen(FILE".in","r",stdin),freopen(FILE".out","w",stdout)
using namespace std;
bool __st;
inline int read(){
    char ch=getchar();int f=1,x=0;
    while(ch<'0'||ch>'9'){if(ch=='-') f=-1;ch=getchar();}
    while(ch>='0'&&ch<='9'){x=(x<<3)+(x<<1)+(ch^48);ch=getchar();}
    return x*f;
}
const int N=1e6+10,mod=998244353;
int n,V,a[N],b[N],p[N],cnt,vis[N];ll fac[N],inv[N];
#define vec vector<ll>
ll qp(ll a,ll b){
    ll r=1;
    for(;b;b>>=1,a=a*a%mod)
        if(b&1) r=r*a%mod;
    return r;
}
ll C(ll n,ll m){return n>=m?fac[n]*inv[m]%mod*inv[n-m]%mod:0;}
void ad(ll &x,ll y){((x+=y)>=mod)&&(x-=mod);}
vec slv(int m){
    if(!m){
        vec a(V+1);a[1]=1;
        return a;
    }
    int mx=a[m],k=0;
    rep(i,1,m)if(a[i]>mx/2){k=i-1;break;}
    rep(i,1,mx) b[i]=0;
    rep(i,k+1,m)per(j,a[i],1){
        if(b[j]) break;
        b[j]=i;
    }
    vec a=slv(k);
    vec res=a,vt;
    rep(i,1,mx) vt.eb(i);
    rep(x,1,m-k){
        vec c=a,vv;
        rep(j,1,cnt){
            if(p[j]>mx) break;
            for(int i:vt){
                if((ll)i*p[j]>mx) break;
                ad(c[i*p[j]],c[i]);
            }
        }
        for(int i:vt){
            ad(c[i],mod-a[i]);
            if(c[i]) vv.eb(i);
        }
        vt.swap(vv);
        if(vt.empty()) break;
        a.swap(c);
        for(int i:vt)if(m-k>=x)
            ad(res[i],a[i]*(C(m-k,x)+mod-C(b[i]-1-k,x))%mod);
    }
    return res;
}
void misaka(int _ID){
    n=read();
    rep(i,1,n) a[i]=read(),V=max(V,a[i]);
    per(i,n-1,1) a[i]=min(a[i],a[i+1]);
    fac[0]=1;
    rep(i,1,n) fac[i]=fac[i-1]*i%mod;
    inv[n]=qp(fac[n],mod-2);
    per(i,n-1,0) inv[i]=inv[i+1]*(i+1)%mod;
    rep(i,2,V){
        if(!vis[i]) p[++cnt]=i;
        rep(j,1,cnt){
            if(i*p[j]>V) break;
            vis[i*p[j]]=1;
            if(i%p[j]==0) break;
        }
    }
    vec a=slv(n);
    ll ans=0;
    rep(i,1,V) ad(ans,a[i]);
    printf("%lld",ans);
}
bool __ed;
signed main(){
    #ifdef LOCAL_MSK
    atexit([](){
    debug("\n%.3lfs  ",(double)clock()/CLOCKS_PER_SEC);
    debug("%.3lfMB\n",abs(&__st-&__ed)/1024./1024);});
    #endif
    
    int T=1;
    rep(i,1,T) misaka(i);
    return 0;
}
```
