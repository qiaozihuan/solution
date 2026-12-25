先不管式子右边的 $\gcd$，先想办法求出所有生成树的边权和。一种暴力是去枚举每一条边，把它两个端点的点合并后对剩下的图做生成树计数，复杂度 $O(n^5)$。

回顾矩阵树定理，它能求出所有生成树的边权之积的和，那么我们就想办法把加法改成乘积。既然我们要对每条边都算一次必须包含它的生成树数量，那么我们把每条边的权值改成 $w_ix+1$ 这个多项式，这样拉普拉斯矩阵的行列式的一次项系数就是我们要求的东西。

于是我们只需在高斯消元的过程中在模 $x^2$ 下做多项式运算就行了。值得注意的是可能会出现常数项为 $0$ 无法求逆的情况，这时把一次项看作常数项继续消元就行。

接下来处理 $\gcd$，注意到值域不大，按照套路枚举一个 $k$，计算 $\gcd \mid k$ 的生成树的权值和再乘上莫比乌斯函数。那么复杂度为 $O(n^3\sum d(w_i))$，如果权值整除 $k$ 的边集不能使图联通的话就不计算，那么实际远远达不到这个上界。

```cpp
#include <set>
#include <map>
#include <queue>
#include <ctime>
#include <cstdio>
#include <vector>
#include <cassert>
#include <cstring>
#include <algorithm>
#define fi first
#define se second
#define ep emplace
#define MISAKA main
#define ll long long
#define eb emplace_back
#define pii pair<int,int>
#define rg(x) x.begin(),x.end()
#define pc(x) __builtin_popcount(x)
#define rep(i,a,b) for(int i=(a);i<=(b);++i)
#define _rep(i,a,b) for(int i=(a);i>=(b);--i)
#define debug(...) fprintf(stderr,__VA_ARGS__)
#define FIO(FILE) freopen(FILE".in","r",stdin),freopen(FILE".out","w",stdout)
using namespace std;
bool __st;
inline int read(){
    char c=getchar();int f=1,x=0;
    for(;c<48||c>57;c=getchar())if(c=='-') f=-1;
    for(;47<c&&c<58;c=getchar()) x=(x<<3)+(x<<1)+(c^48);
    return x*f;
}
const int N=35,mod=998244353,V=152501;
int n,m,cnt,fa[N];ll f[V+5],ans;
vector<tuple<int,int,int>> e;
int find(int x){for(;x^fa[x];x=fa[x]=fa[fa[x]]);return x;}
void mg(int x,int y){if((x=find(x))^(y=find(y)))fa[x]=y,cnt--;}
ll qp(ll a,ll b){ll r=1;for(;b;b>>=1,a=a*a%mod)if(b&1)r=r*a%mod;return r;}
struct poly{
    ll a,b;
    poly(ll x=0,ll y=0){a=x,b=y;}
    void operator+=(poly x){a=(a+x.a)%mod,b=(b+x.b)%mod;}
    friend poly operator-(poly a,poly b){return poly((a.a-b.a+mod)%mod,(a.b-b.b+mod)%mod);}
    friend poly operator-(poly a){return poly(mod-a.a,mod-a.b);}
    friend poly operator*(poly a,poly b){return poly((a.a*b.b+a.b*b.a)%mod,a.b*b.b%mod);}
    friend poly operator/(poly a,poly b){
        ll iv=qp(b.b,mod-2);
        return poly((a.a*iv+mod-a.b*b.a%mod*iv%mod*iv%mod)%mod,a.b*iv%mod);
    }
    void print(){debug("%lld %lld\n",a,b);}
};
struct mat{
    poly m[N][N];
    mat(){memset(m,0,sizeof(m));}
    poly* operator[](int x){return m[x];}
    ll det(int n){
        poly r(0,1),a[N][N];
        memcpy(a,m,sizeof(m));
        rep(i,1,n){
            int flag=1;
            if(!a[i][i].b){
                flag=0;
                rep(j,i+1,n)if(a[j][i].b)
                    {swap(a[i],a[j]),r=-r,flag=1;break;}
            }
            if(!flag&&!a[i][i].a){
                rep(j,i+1,n)if(a[j][i].a)
                    {swap(a[i],a[j]),r=-r,flag=-1;break;}
            }
            if(!flag) return 0;
            rep(j,i+1,n){
                poly t=flag==1?a[j][i]/a[i][i]:poly(0,a[j][i].a*qp(a[i][i].a,mod-2)%mod);
                rep(k,1,n) a[j][k]=a[j][k]-a[i][k]*t;
            }
        }
        rep(i,1,n) r=r*a[i][i];
        return r.a;
    }
};
void misaka(){
    n=read(),m=read();
    rep(i,1,m){
        int u=read(),v=read(),w=read();
        e.eb(u,v,w);
    }
    _rep(i,V,1){
        mat m;cnt=n;
        rep(j,1,n) fa[j]=j;
        for(auto [u,v,w]:e)if(w%i==0){
            mg(u,v);poly t(w,1);
            m[u][u]+=t,m[v][v]+=t;
            m[u][v]+=-t,m[v][u]+=-t;
        }
        if(cnt^1) continue;
        f[i]=m.det(n-1);
        for(int j=i*2;j<=V;j+=i) f[i]=(f[i]+mod-f[j])%mod;
    }
    rep(i,1,V) (ans+=f[i]*i)%=mod;
    printf("%lld",ans);
}
bool __ed;
signed MISAKA(){
    #ifdef LOCAL_MSK
    atexit([](){
    debug("\n%.3lfs ",(double)clock()/CLOCKS_PER_SEC);
    debug("%.3lfMB",abs(&__st-&__ed)/1024./1024);});
    #endif
    int T=1;
    while(T--) misaka();
    return 0;
}

```
