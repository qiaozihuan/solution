考虑每条链被其第一个删除点统计。

设从入度为 $0$ 的点走到 $u$ 的方案数为 $f(u)$，从 $u$ 走到出度为 $0$ 的点的方案数为 $g(u)$，从 $u$ 走到 $v$ 的方案数为 $h(u,v)$。

对于每个删除点 $v$，可能存在一些链，这些链的第一个删除点不是 $v$，我们需要减去这些方案。

对于原图上拓扑序小于 $v$ 的一个删除点 $u$，$f(v)$ 实际上包含了以 $u$ 为第一个删除点的方案数，需要减去。先从入度为 $0$ 的点走到 $u$，再从 $u$ 走到 $v$。于是根据分步计数原理，我们有
$$
l(v)=f(v)-\sum_{t_u<t_v} l(u)h(u,v)
$$
其中 $l(v)$ 为从入度为 $0$ 的点走到 $v$，且以 $v$ 为第一个删除点的方案数，$t_v$ 为 $v$ 在原图上的拓扑序。

于是不难得到
$$
ans=S-\sum l(v)g(v)
$$
其中 $S$ 为没有删除点时的链数。

实现上，我们无法每次询问跑一遍拓扑，但注意到删除点很少，于是可以按拓扑序更新每个删除点的方案数。

时间复杂度 $O(nm+qk^2)$。

```cpp
#include<iostream>
#include<algorithm>
#include<queue>
#include<array>
#include<unordered_set>
#include<set>
#if defined FIO
auto FI=freopen("1.in","r",stdin);
auto FO=freopen("1.out","w",stdout);
#endif
#if defined BUG
#define bug(x...) ({x;void();})
#else
#define bug(x...) ({})
#endif
#define LL long long
#define pb push_back
#define vec vector
#define arr array
#define SIZ(x) (int)(x).size()
#define ALL(x) begin(x),end(x)
#define RNG(x,l,r) &(x)[l],1+&(x)[r]
#define rep(i,l,r) for(int i=(l),i##_=(r);i<=i##_;i++)
#define per(i,l,r) for(int i=(l),i##_=(r);i>=i##_;i--)
#define inline inline __attribute__((always_inline))
template<class U,class V>constexpr inline void tomin(U&x,V&&y)noexcept{if(y<x)x=y;}
template<class U,class V>constexpr inline void tomax(U&x,V&&y)noexcept{if(y>x)x=y;}
struct FIN{
    static constexpr signed S_=1<<20;char B_[S_],*H_,*T_;
    #define getchar() (H_==T_&&(T_=(H_=B_)+fread(B_,1,S_,stdin),H_==T_)?EOF:*H_++)
    inline bool isspace(char m){return m==' '||m=='\n'||m=='\r';}
    inline void fin(char&m)noexcept{do{}while(isspace(m=getchar()));}
    template<class T>inline void fin(T&x)noexcept{char m=0,f=0;do if(m==45)f=1;while(m=getchar(),m<48||m>57);x=0;do x=x*10+(m^48);while(m=getchar(),m>=48&&m<=57);if(f)x=-x;}
    template<class T>inline FIN& operator>>(T&x)noexcept{fin(x);return *this;}
};
struct FOUT{
    inline void fout(char m)noexcept{putchar(m);}
    inline void fout(const char*s)noexcept{printf("%s",s);}
    template<class T>inline void fout(T x)noexcept{char d[40],l=-1;if(x<0)x=-x,putchar(45);do d[(signed)++l]=char((x%10)^48);while(x/=10);do putchar(d[(signed)l]);while(~--l);}
    template<class T>inline FOUT& operator<<(T x)noexcept{fout(x);return *this;}
};
using namespace std;namespace __{
// FIN cin; FOUT cout;
auto SYNC=cin.tie(0)->sync_with_stdio(0);

#define clear()
constexpr int N=2e3+5,M=2e4+5,P=1e9+7;
struct egeg{int pre,v;}eg1[M];int ei1=1,eh1[N];
inline void ea1(int u,int v){eg1[++ei1]={eh1[u],v};eh1[u]=ei1;}
egeg eg2[M];int ei2=1,eh2[N];
inline void ea2(int u,int v){eg2[++ei2]={eh2[u],v};eh2[u]=ei2;}
int n,m,Q,ans;
int in[N],out[N],tpn[N],tpi,npt[N];
int f[N],g[N],h[N][N];

void topo1(){
    deque<int> q;
    rep(i,1,n) if(in[i]==0) f[i]=1, q.pb(i);
    while(SIZ(q)){
        int u=q.front();
        q.pop_front();
        tpn[u]=++tpi,npt[tpi]=u;
        for(int e=eh1[u];e;e=eg1[e].pre){
            int v=eg1[e].v;
            f[v]=(f[v]+f[u])%P;
            if(--in[v]==0) q.pb(v);
        }
    }
}

void topo2(){
    deque<int> q;
    rep(i,1,n) if(out[i]==0) g[i]=1, q.pb(i), ans = (ans + f[i]) % P;
    while(SIZ(q)){
        int u=q.front();
        q.pop_front();
        for(int e=eh2[u];e;e=eg2[e].pre){
            int v=eg2[e].v;
            g[v]=(g[v]+g[u])%P;
            if(--out[v]==0) q.pb(v);
        }
    }
}

inline void topo3(int s){
    h[s][s]=1;
    rep(i,tpn[s],n){
        int u=npt[i];
        for(int e=eh1[u];e;e=eg1[e].pre){
            int v=eg1[e].v;
            h[s][v]=(h[s][v]+h[s][u])%P;
        }
    }
}

void main(){
    // signed CSE=0; for(cin>>CSE; CSE--; clear())
[&](){
    cin>>n>>m;
    rep(i,1,m){int u,v; cin>>u>>v; ea1(u,v), ea2(v,u), in[v]++, out[u]++;}
    topo1(),topo2();
    rep(i,1,n) topo3(i);
    for(cin>>Q;Q--;){
        int k; cin>>k;
        arr<int,20> c{};
        rep(i,1,k) cin>>c[i];
        sort(RNG(c,1,k),[&](int i,int j){return tpn[i]<tpn[j];});

        vec<arr<int,2>> eg;
        rep(i,1,k){
            rep(j,i+1,k){
                if(h[c[i]][c[j]]){
                    eg.pb({c[i],c[j]});
                }
            }
        }

        static int l[N];
        rep(i,1,k) l[c[i]]=f[c[i]];
        for(auto [u,v]:eg){
            l[v] = (l[v] - 1LL * l[u] * h[u][v] % P + P) % P;
        }

        int res=ans;
        rep(i,1,k) res = (res - 1LL * l[c[i]] * g[c[i]] % P + P) % P;
        cout<<res<<'\n';
    }
}();}}
signed main(){__::main();}
```
