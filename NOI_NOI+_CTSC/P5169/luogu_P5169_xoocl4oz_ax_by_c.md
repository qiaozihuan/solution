拉出生成树，设前缀异或和 $s$，则 $(u,v)$ 可凑出 $s_u\oplus s_v\oplus w$，其中 $w$ 为单个非树边对应环权值和的线性基可凑出的任意数。

使用 FWT 求出 $f_x=\sum[s_u\oplus s_v=x]$，然后暴力把线性基里面每个数卷进去即可。

时间复杂度 $O(n+m+q+V\log V)$。

:::success[点击查看参考代码]
```cpp
#include<bits/stdc++.h>
#define TIME chrono::duration_cast<chrono::milliseconds>(chrono::high_resolution_clock::now().time_since_epoch()).count()
#define rep(i,l,r) for(int qwp=(r),i=(l);i<=qwp;i++)
#define per(i,r,l) for(int qwp=(l),i=(r);i>=qwp;i--)
#define pb push_back
using namespace std;
namespace ax_by_c{
typedef long long ll;
typedef pair<int,int> pii;
constexpr ll mod=998244353;
constexpr ll I2=499122177;
constexpr int N=1e5+5;
constexpr int V=(1<<18)+5;
constexpr int LV=18;
inline int frint(){int n=0;char c=getchar();while(c<'0'||'9'<c)c=getchar();while('0'<=c&&c<='9')n=n*10+c-48,c=getchar();return n;}
void wrll(ll x){if(x>9)wrll(x/10);putchar(x%10+48);}
struct DSU{
    struct node{int fa,sz;}a[N];
    inline void Init(int n){rep(i,1,n)a[i]={i,1};}
    int find(int x){return (a[x].fa==x)?(x):(a[x].fa=find(a[x].fa));}
    inline bool meg(int x,int y){
        if((x=find(x))==(y=find(y)))return 0;if(a[x].sz<a[y].sz)swap(x,y);
        a[y].fa=x,a[x].sz+=a[y].sz;return 1;
    }
}dsu;
struct DS1{
    int a[LV];
    inline void ins(int x){per(i,LV-1,0)if(x&(1<<i)){if(!a[i])return (void)(a[i]=x);else x^=a[i];}}
}qwq;
inline void FWT(int n,ll *a){
    rep(k,0,n-1)for(int i=0;i<(1<<n);i+=(1<<(k+1)))rep(j,0,(1<<k)-1){
        ll p=a[i|j],q=a[i|j|(1<<k)];
        a[i|j]=(p+q)%mod,a[i|j|(1<<k)]=(p-q+mod)%mod;
    }
}
inline void IFWT(int n,ll *a){
    rep(k,0,n-1)for(int i=0;i<(1<<n);i+=(1<<(k+1)))rep(j,0,(1<<k)-1){
        ll p=a[i|j],q=a[i|j|(1<<k)];
        a[i|j]=(p+q)*I2%mod,a[i|j|(1<<k)]=(p-q+mod)*I2%mod;
    }
}
int n,m,q;
vector<pii>g[N];vector<pair<pii,int> >es;
int xs[N];void dfs(int u,int fa){for(auto e:g[u])if(e.first!=fa)xs[e.first]=xs[u]^e.second,dfs(e.first,u);}
ll f[V],ff[V];
void main(){
    n=frint(),m=frint(),q=frint();
    dsu.Init(n);rep(_,1,m){int u,v,w;u=frint(),v=frint(),w=frint();if(dsu.meg(u,v))g[u].pb({v,w}),g[v].pb({u,w});else es.pb({{u,v},w});}
    dfs(1,0);for(auto it:es)qwq.ins(xs[it.first.first]^xs[it.first.second]^it.second);
    rep(i,1,n)f[xs[i]]++;FWT(18,f);rep(i,0,(1<<18)-1)f[i]=f[i]*f[i]%mod;IFWT(18,f);
    rep(k,0,LV-1)if(qwq.a[k]){
        rep(i,0,(1<<18)-1)ff[i]+=f[i],ff[i^qwq.a[k]]+=f[i];
        rep(i,0,(1<<18)-1)f[i]=ff[i]%mod,ff[i]=0;
    }
    rep(_,1,q){int x;x=frint(),wrll(f[x]),putchar('\n');}
}
}
int main(){
    auto _Tst=TIME;
    ax_by_c::main();
    auto _Ted=TIME;
    cerr<<"\nTIME:"<<_Ted-_Tst<<'\n';
    return 0;
}
/*
ulimit -s 524288
g++ -O2 -std=c++14 -static A.cpp -o A.exe
g++ -O2 -std=c++14 -fsanitize=address,leak,undefined A.cpp -o A.exe
./A.exe
*/
```
:::
