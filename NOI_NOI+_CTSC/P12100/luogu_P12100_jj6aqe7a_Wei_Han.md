> 给定一张带权有向图，记一张最短路 DAG 中的一条边 $(u,v,w)$ 必须满足 $dis(u,n) = dis(v,n) + w$，记最短路 DAG 中每个点选择一条出边为"最短预设"，求最多可以有多少边不按照"最短预设"任意走，且不会走到无法到达 $n$ 的点，求出这个最大值，最大值为 $+\infty$ 的话输出 $n$。
> 
> $1 \le n,m \le 10^5$。

yixiuge777 说这是好题。

注意到题意等价于求点在最短路 DAG 中最多随机游走几步可以不走到非法点。

记点的“标号”为其答案，那么所有 $1$ 不可达的点标号为 $-1$，$n$ 的标号为 $+\infty$，那么不存在标号为 $-1$ 的点答案无限大，$1$ 初始不可达答案为 $-1$。

考虑反推，观察 $0$ 号点的形态，显然直接与 $-1$ 相连的是 $0$ 号点，进一步地，如果一个点在最短路 DAG 上所有子节点都是 $0$ 号点，那么他只能是 $0$ 号点。因此，我们能发现，$0$ 号点的充要条件是所有最短路径上至少有一个点直接指向 $-1$ 号点。

推广这个事情，发现可以从 $k$ 号点推广到 $k+1$ 号点，具体地，我们分为两个步骤：

1. 原图上直接指向 $k$ 号点的是 $k+1$ 号点。
2. 最短路 DAG 上所有子节点都是 $k+1$ 号点的是 $k+1$ 号点。

能够发现这样是正确的，因为每次是从小编号推到大编号，随机游走走到的最坏情况肯定是最短路 DAG 上标号最小的子节点 $+1$，如果所有子节点都是 $k$ 那就不需要随机游走强行走到最小点了，标号自然为 $k$。

因此，我们只需要建出最短路 DAG，然后在反图按照上述步骤跑出所有点标号即可，最后如果 $1$ 点未达那答案就是 $+\infty$。

复杂度 $O((n+m)\log m)$。

:::info[代码]

```cpp
#include <bits/stdc++.h>
#define INF 0x3f3f3f3f3f3f3f3f
#define inf 0x3f3f3f3f
#define pr putchar(10)
#define fi first
#define se second
#define pp putchar(' ')
#define pii pair<ll,ll>
#define tri tuple<ll,ll,ll>
#define gt(k,x) (get<k>(x))
#define pdi pair<double,ll>
#define mem(aa,bb) memset(aa,bb,sizeof(aa))
#define fo(a,i,b) for(ll i = (a) ; i <= (b) ; ++ i )
#define Fo(a,i,b) for(ll i = (a) ; i >= (b) ; -- i )
#define pb push_back
#define reg register
#define eb emplace_back
#define bct __builtin_popcount 
#define mk make_pair
#define IT iterator
#define all(x) x.begin(),x.end()
#define lbd lower_bound
#define ubd upper_bound
#define lowbit(x) ((x)&(-(x)))
#define gb(x,i) (((x)>>i)&1)
#define IOS ios::sync_with_stdio(false),cin.tie(0),cout.tie(0)
#define deb(a...) [&](auto...b){char s[]=" , ,"#a;strtok(s,",");((cerr<<strtok(0,",")<<"="<<b<<"; "),...)<<endl;}(__LINE__,a)
//#pragma GCC optimize(2)
using namespace std;
bool ST;

typedef long long i64;
typedef unsigned int u32;
typedef unsigned long long u64;
typedef unsigned long long ull;
typedef __int128 i128;
typedef __uint128_t u128;
typedef double db;

// typedef int ll;
typedef long long ll;
// typedef __int128 ll;

#define getchar getchar_unlocked
#define putchar putchar_unlocked

const ll mod=1e9+7;
template <class T> inline bool ckmn(T &a,T b){return a>b?a=b,1:0;}
template <class T> inline bool ckmx(T &a,T b){return a<b?a=b,1:0;}
template <class T> inline void _A(T &x,T y){x=(x+y>=mod?x+y-mod:x+y);}
template <class T> inline void _M(T &x,T y){x=1ll*x*y%mod;}
template <class T> inline T A_(T x,T y){return (x+y>=mod?x+y-mod:x+y);}
template <class T> inline T M_(T x,T y){return 1ll*x*y%mod;}
template <class T> inline void read(T &s)
{
   s=0;reg int f=1;reg char c=getchar();while(!isdigit(c)){if(c=='-')f=-1;c=getchar();}
   while(isdigit(c))s=(s<<3)+(s<<1)+(c^48),c=getchar();s*=f;return;
}
template <class T> inline void wr(T x)
{
   if(x<0)putchar('-'),x=-x;int buf[21],top=0;while(x)buf[++top]=x%10,x/=10;
   if(!top)buf[++top]=0;while(top)putchar(buf[top--]^'0');return;
}
template <class T, class ...A> inline void read(T &x,A &...a){read(x);read(a...);}
template <class T, class ...A> inline bool ckmn(T &x,T y,A ...a){return ckmn(x,y)|ckmn(x,a...);}
template <class T, class ...A> inline bool ckmx(T &x,T y,A ...a){return ckmx(x,y)|ckmx(x,a...);}
template <class T, class ...A> inline void _A(T &x,T y,A ...a){_A(x,y),_A(x,a...);}
template <class T, class ...A> inline void _M(T &x,T y,A ...a){_M(x,y),_M(x,a...);}
template <class T, class ...A> inline T A_(T x,T y,A ...a){return A_(A_(x,y),a...);}
template <class T, class ...A> inline T M_(T x,T y,A ...a){return M_(M_(x,y),a...);}

const ll _N=1e6+5;ll Pre[_N],Inv[_N];
inline ll qpow(ll a,ll b){return !b?1ll:M_(1ll*qpow(M_(a,a),b>>1ll),((b&1ll)?a:1ll));}
inline ll C(ll n,ll m){return (n<m||n<0||m<0)?0ll:M_(Pre[n],Inv[m],Inv[n-m]);}
inline void InitC(ll n){Pre[0]=1;fo(1,i,n) Pre[i]=M_(Pre[i-1],i);Inv[n]=qpow(Pre[n],mod-2);Fo(n-1,i,1) Inv[i]=M_(Inv[i+1],(i+1));Inv[0]=1;}

const ll N=1e6+5,M=1e5+5;
ll n,m,u,v,w,vis[N],dis[N],deg[N];vector<pii> g[N];vector<ll> G[N];vector<tuple<ll,ll,ll>> E;
inline void solve()
{
    read(n,m);fo(1,i,m) read(u,v,w),g[v].pb(mk(u,w)),E.pb({u,v,w});
    fo(1,i,n) dis[i]=INF;priority_queue<pii,vector<pii>,greater<pii>> pq;
    dis[n]=0,pq.push(mk(0,n));while(pq.size())
    {
        ll w=pq.top().fi,x=pq.top().se;pq.pop();if(vis[x]) continue;vis[x]=1;
        for(auto [y,w]:g[x]) if(dis[y]>dis[x]+w) dis[y]=dis[x]+w,pq.push(mk(dis[y],y));
    }
    for(auto [u,v,w]:E) if(dis[u]==dis[v]+w) G[v].pb(u),deg[u]++;fo(1,i,n) vis[i]=n+1;
    queue<ll> q;vector<ll> pos,_pos;fo(1,i,n) if(dis[i]==INF) vis[i]=-1,pos.pb(i);vis[n]=n;
    if(vis[1]==-1) return wr(-1),pr,void();if(!pos.size()) return wr(n),pr,void();ll k=-1;while(pos.size())
    {
        for(ll i:pos) if(i==1) return wr(k),pr,void();
        for(ll x:pos) for(auto [y,w]:g[x]) if(vis[y]==n+1) vis[y]=vis[x]+1,_pos.pb(y),q.push(y);pos.clear();
        while(q.size()){ll x=q.front();q.pop();for(ll y:G[x]) ((!--deg[y]&&vis[y]==n+1)?vis[y]=vis[x],_pos.pb(y),q.push(y),1:1);}
        ++k,swap(pos,_pos),_pos.clear();
    }wr(n),pr;
}
inline void cls(){fo(0,i,n+1) vis[i]=dis[i]=deg[i]=0,g[i].clear(),G[i].clear();E.clear();}
bool ED;
signed main(){
    ll T=1;while(T--) solve(),cls();
    
    cerr << "Time: " << (double)clock()/CLOCKS_PER_SEC << "s\n";
    cerr << "Memory: " << abs(&ST - &ED) / 1024.0 / 1024.0 << " MB\n";
    return 0;
}
``````

:::
