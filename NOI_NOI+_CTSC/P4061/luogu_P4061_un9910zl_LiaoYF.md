## 做法

所有从 $s$ 到 $t$ 的最短路的并集形成一个 DAG。先以 $s$ 为源点跑一遍最短路，所有满足 $dis_u+w=dis_v$，且可达 $t$ 的点在这个 DAG 上。同时，这个 DAG 上每一条 $s$ 到 $t$ 的路径都是最短路。先建出上述 DAG。

设 $S_x$ 为包含点 $x$ 的路径集合。则题目所给条件即为 $S_A\cap S_B=\varnothing$，$S_A \cup S_B$ 为所有路径的全集。

考虑哈希。给每条边赋一个随机权值 $w_i$，设一条路径的权值为 $\prod w_i$（这样是为了方便 DP 算权值和），设 $h_x$ 为包含 $x$ 的路径的权值之和，则 $h_x$ 可以简单地通过 DP 算出。

假设 $A,B$ 满足上述条件，必有 $h_A+h_B=sum$，$sum$ 是总和。否则，两个集合中的路径加起来一定不是所有的路径，有些会多算或者少算。在模大质数以及随机赋权值的情况下，路径的权值可以看作是随机的，很难恰好加起来是总和。枚举 $A$ 然后用 `map` 统计一下对应的 $B$ 的个数即可。

## 代码

```cpp
#include<bits/stdc++.h>
#define int long long
#define ll long long
#define ull unsigned long long
#define pii pair<ll,ll>
#define fi first
#define se second
#define i128 __int128
#define ALL(x) x.begin(),x.end()
#define popcount(x) __builtin_popcountll(x)
#ifdef LOCAL
#include "debug.h"
#else
#define debug(...) 42
#endif
using namespace std;
const ll INF=1e18;
const int N=50005;
const int MOD1=1e9+7,MOD2=998244353;
const int MOD=MOD1;
template<class T>
using must_int=enable_if_t<is_integral<T>::value,int>;
template<signed P>
struct modint{
    static constexpr signed mod=P;
    unsigned v;
    modint():v(0){}
    template<class T,must_int<T> =0>
    modint(T x){x%=mod;v=x<0?x+mod:x;}
    modint operator+()const{return *this;}
    modint operator-()const{modint res;res.v=v?mod-v:0;return res;}
    friend int raw(const modint&self){return self.v;}
    friend ostream& operator<<(ostream& os,const modint&self){return os<<self.v;}
    modint& operator+=(modint rhs){v+=rhs.v;if(v>=mod)v-=mod;return *this;}
    modint& operator-=(modint rhs){v-=rhs.v;if(v>=mod)v+=mod;return *this;}
    modint& operator*=(modint rhs){v=1ull*v*rhs.v%mod;return *this;}
    modint& operator/=(modint rhs){return *this*=qpow(rhs,mod-2);}
    template<class T,must_int<T> =0>
    friend modint qpow(modint a,T b){
        modint r=1;
        for(;b;b>>=1,a*=a)if(b&1)r*=a;
        return r;
    }
    friend modint operator+(modint lhs,modint rhs){return lhs+=rhs;}
    friend modint operator+(modint lhs,int rhs){return lhs+=(modint)rhs;}
    friend modint operator+(int lhs,modint rhs){return (modint)lhs+=rhs;}
    friend modint operator-(modint lhs,modint rhs){return lhs-=rhs;}
    friend modint operator-(modint lhs,int rhs){return lhs-=(modint)rhs;}
    friend modint operator-(int lhs,modint rhs){return (modint)lhs-=rhs;}
    friend modint operator*(modint lhs,modint rhs){return lhs*=rhs;}
    friend modint operator*(modint lhs,int rhs){return lhs*=(modint)rhs;}
    friend modint operator*(int lhs,modint rhs){return (modint)lhs*=rhs;}
    friend modint operator/(modint lhs,modint rhs){return lhs/=rhs;}
    friend modint operator/(modint lhs,int rhs){return lhs/=(modint)rhs;}
    friend modint operator/(int lhs,modint rhs){return (modint)lhs/=rhs;}
    bool operator==(modint rhs)const{return v==rhs.v;}
    bool operator!=(modint rhs)const{return v!=rhs.v;}
    explicit operator unsigned()const{return v;}
};
template <signed P>
string to_string(modint<P> x) { return std::to_string(x.v); }
using mint = modint<MOD>;
using mint2 = modint<MOD2>;
int n,m,s,t;
vector<pii> G[N];
vector<pii> G2[N],G3[N];
int dis[N];
bool vis[N];
int deg2[N],deg3[N];
mt19937 rnd(1);
mint f[N],g[N],h[N];
mint2 f2[N],g2[N],h2[N];
void init(){
    priority_queue<pii,vector<pii>,greater<pii>> q;
    for(int i=1;i<=n;i++){
        dis[i]=INF;
    }
    dis[s]=0;
    q.push({dis[s],s});
    while(!q.empty()){
        int u=q.top().se;
        q.pop();
        if(vis[u])continue;
        vis[u]=1;
        for(auto [v,w]:G[u]){
            if(dis[v]>dis[u]+w){
                dis[v]=dis[u]+w;
                q.push({dis[v],v});
            }
        }
    }
    if(dis[t]==INF){
        cout<<n*(n-1)/2<<"\n";
        exit(0);
    }
    for(int i=1;i<=n;i++){
        vis[i]=0;
    }
}
void solve_(){
    cin>>n>>m>>s>>t;
    for(int i=1;i<=m;i++){
        int u,v,w;
        cin>>u>>v>>w;
        G[u].push_back({v,w});
        G[v].push_back({u,w});
    }
    init();
    for(int u=1;u<=n;u++){
        for(auto [v,w]:G[u]){
            if(dis[u]+w==dis[v]){
                //debug(u,v);
                deg2[v]++;
                deg3[u]++;
                int w2=rnd();
                G2[u].push_back({v,w2});
                G3[v].push_back({u,w2});
            }
        }
    }
    queue<int> q;
    f[s]=1;
    f2[s]=1;
    q.push(s);
    while(!q.empty()){
        int u=q.front();
        q.pop();
        for(auto [v,w]:G2[u]){
            f[v]+=f[u]*w;
            f2[v]+=f2[u]*w;
            deg2[v]--;
            if(!deg2[v]){
                q.push(v);
            }
        }
    }

    while(!q.empty())q.pop();
    q.push(t);
    g[t]=1;
    g2[t]=1;
    vector<int> tmp;
    for(int i=1;i<=n;i++){
        tmp.push_back(i);
    }
    sort(ALL(tmp),[](int x,int y){return dis[x]>dis[y];});
    for(auto u:tmp){
        for(auto [v,w]:G3[u]){
            g[v]+=g[u]*w;
            g2[v]+=g2[u]*w;
        }
    }
    map<pii,int> mp;
    for(int i=1;i<=n;i++){
        h[i]=f[i]*g[i];
        h2[i]=f2[i]*g2[i];
    }
    for(int i=1;i<=n;i++){
        mp[{h[i].v,h2[i].v}]++;
    }
    int ans=0;
    for(int i=1;i<=n;i++){
        ans+=mp[{(f[t]-h[i]).v,(f2[t]-h2[i]).v}];
    }
    cout<<ans/2<<"\n";
}
signed main(){
    ios::sync_with_stdio(false);
    cin.tie(0);
    cout.tie(0);
    int testcase,multitest=0;
    if(multitest)cin>>testcase;
    else testcase=1;
    while(testcase--){
        solve_();
    }
    return 0;
}
```
