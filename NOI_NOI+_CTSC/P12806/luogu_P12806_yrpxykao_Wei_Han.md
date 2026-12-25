> 三维空间中在 $z=0$ 处初始有若干点 $(x_i,y_i)$，这些点之间有 $m$ 条边，当两点距离始终 $\le l_i$ 时会保留，否则将断开，现在有 $k$ 次操作，每次会抬升或降低某一个点的 $z$ 坐标，有 $q$ 次询问，询问两个点第一次不联通是什么时候。
>
> $1 \le n,m,k,q \le 5\times 10^5$。保证图是平面图。

维护邻域信息可以考虑给边定向变成类树状物。

断边问连通性显然很困难，考虑倒着做，如果求出每条边第一次断开的时间，把询问挂在点上，在做最小生成树过程中启发式合并就可以回答询问了。

所以我们现在只需要求出每条边第一次断开的时间，这个肯定要按顺序做，相当于每次对一个点更新邻域信息。

图邻域有点困难了，考虑如果是一棵树怎么做。一个经典的 trick 是，暴力更新父亲信息，整体维护儿子信息。

放到本题，考虑对一个点，求出其父亲可行的高度区间，高度在区间内可以保证边不断，每次更新父亲高度时暴力修改非法区间即可，由于每条边只会被断一次，所以复杂度 $O(n\log n)$。

对于父亲就更新区间即可，所以复杂度可以做到 $O(n\log n)$。

发现这个做法放到图上并不冲突，我们可以给边定向，暴力维护这个点所有入边上的父亲的区间，查询出边指向的儿子有哪些不合法，所以复杂度只和每个点出边个数相关。

根据无向图三元环计数的经典结论，我们可以按出度排序后给每条边重定向，使得每个点的入度在 $O(\sqrt n)$ 量级，现在暴力即可做到 $O(n\sqrt n\log n)$。

但是本题还有图是平面图的性质，根据欧拉定理可以证明，平面图上至少有一个度 $\le 5$ 的点，所以我们可以从度数最小的点开始，把他的边全部定向为出边，然后这些边删掉继续做一样的过程，因为删掉一个点显然还是平面图，这个性质是一直满足的，所以一定存在一种定向方式，每个的点入度不超过 $5$。

所以复杂度就可以做到 $O(n\log n)$，只是代码难度可能比较高，但是给每个操作稍微封装一下还是挺好写的。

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

// #define getchar getchar_unlocked
// #define putchar putchar_unlocked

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
ll n;
struct Point
{
    ll x,y,z;
    Point(ll _x=0,ll _y=0,ll _z=0){x=_x,y=_y,z=_z;}
};
inline i128 dis(const Point &a,const Point &b){return (i128)(b.x-a.x)*(b.x-a.x)+(i128)(b.y-a.y)*(b.y-a.y)+(i128)(b.z-a.z)*(b.z-a.z);}
inline void solve()
{
    ll n,m,k,q,u,v,w;read(n);vector<Point> p(n+1);fo(1,i,n) read(p[i].x,p[i].y);
    vector<vector<ll>> g(n+1),fa(n+1),son(n+1);vector<ll> deg(n+1,0);set<pii> _1;
    read(m);vector<ll> U(m+1,0),V(m+1,0),W(m+1,0),D(m+1,0),vis(m+1,0);map<pii,pii> mp;
    fo(1,i,m)
    {
        read(u,v,w),w*=w,g[u].pb(i),g[v].pb(i),U[i]=u,V[i]=v,W[i]=w,deg[u]++,deg[v]++;
        ll del=w-((p[u].x-p[v].x)*(p[u].x-p[v].x)+(p[u].y-p[v].y)*(p[u].y-p[v].y));
        ll d=sqrtl((long double)del);while((d+1)*(d+1)<=del) ++d;while(d*d>del) --d;D[i]=d;
    }
    fo(1,i,n) _1.insert(mk(deg[i],i));while(_1.size())
    {
        ll x=_1.begin()->se,y,w;_1.erase(_1.begin());
        for(ll i:g[x]) if(!vis[i]) y=(U[i]==x?V[i]:U[i]),w=W[i],
            fa[x].pb(i),son[y].pb(i),vis[i]=1,_1.erase(mk(deg[y],y)),--deg[y],_1.insert(mk(deg[y],y));
    }vector<set<array<ll,3>>> vec0(n+1),vec1(n+1);// 按 l 排序，按 r 排序
    read(k);vector<ll> tim(m+1,k+1);
    auto rebuild = [&](ll y,ll x,ll w,ll d) -> void
    {//重构父亲
        if(mp.count(mk(y,x)))
        {
            ll l=mp[mk(y,x)].fi,r=mp[mk(y,x)].se;mp.erase(mk(y,x));
            vec0[y].erase({l,r,x}),vec1[y].erase({r,l,x});
        }Point _x=p[x],_y=Point(p[y].x,p[y].y,0);ll L=p[x].z-d,R=p[x].z+d;
        mp[mk(y,x)]=mk(L,R),vec0[y].insert({L,R,x}),vec1[y].insert({R,L,x});
    };
    auto erasefa = [&](ll x,ll yban) -> void
    {
        ll y,w;vector<ll> _vec;for(ll i:fa[x]) 
            y=(U[i]==x?V[i]:U[i]),w=W[i],y!=yban?_vec.pb(i),1:1;
        fa[x]=move(_vec);
    };
    auto chk = [&](ll x,ll nwtim) -> void
    {
        ll y,w;if(!vec0[x].size()) return;vector<ll> ban;
        auto it=prev(vec0[x].end());while((*it)[0]>p[x].z)
        {
            ll l=(*it)[0],r=(*it)[1],id=(*it)[2];ban.pb(id);
            vec0[x].erase({l,r,id}),vec1[x].erase({r,l,id});
            if(!vec0[x].size()) break;it=prev(vec0[x].end());
        }
        if(vec1[x].size())
        {
            it=vec1[x].begin();
            while((*it)[0]<p[x].z)
            {
                ll r=(*it)[0],l=(*it)[1],id=(*it)[2];ban.pb(id);
                vec0[x].erase({l,r,id}),vec1[x].erase({r,l,id});
                if(!vec1[x].size()) break;it=vec1[x].begin();
            }
        }for(ll _x:ban) for(ll i:fa[_x]) 
            y=(U[i]==_x?V[i]:U[i]),w=W[i],y==x?tim[i]=nwtim:1;
        for(ll y:ban) erasefa(y,x);
    };
    ll x,y,h;fo(1,x,n) for(ll i:fa[x]) y=(U[i]==x?V[i]:U[i]),w=W[i],rebuild(y,x,w,D[i]);
    fo(1,j,k)
    {
        read(x,h),p[x].z+=h;vector<ll> _fa=fa[x];for(ll i:_fa) 
            y=(U[i]==x?V[i]:U[i]),w=W[i],rebuild(y,x,w,D[i]),chk(y,j);
        chk(x,j);
    }vector<array<ll,3>> E;fo(1,i,m) E.pb({tim[i],U[i],V[i]});sort(all(E),greater<array<ll,3>>());
    vector<ll> f(n+1,0);iota(all(f),0);vector<vector<array<ll,3>>> Q(n+1);
    read(q);fo(1,i,q) read(u,v),Q[u].pb({u,v,i}),Q[v].pb({u,v,i});vector<ll> ans(q+1,0);
    auto Find = [&](auto &&self,ll x) -> ll{return f[x]==x?x:f[x]=self(self,f[x]);};
    for(auto [w,u,v]:E)
    {
        u=Find(Find,u),v=Find(Find,v);if(u==v) continue;if(Q[u].size()>Q[v].size()) swap(u,v);
        for(auto [x,y,id]:Q[u]) if((Find(Find,x)==u&&Find(Find,y)==v)||(Find(Find,y)==u&&Find(Find,x)==v))
            if(ans[id]==0) ans[id]=w;
        for(auto [x,y,id]:Q[u]) if(Find(Find,x)!=Find(Find,y)) Q[v].pb({x,y,id});
        vector<array<ll,3>>().swap(Q[u]),f[u]=v;
    }fo(1,i,q) wr(ans[i]>k?-1:ans[i]),pr;
}
bool ED;
signed main(){
    ll T;read(T);while(T--) solve();
    
    cerr << "Time: " << (double)clock()/CLOCKS_PER_SEC << "s\n";
    cerr << "Memory: " << abs(&ST - &ED) / 1024.0 / 1024.0 << " MB\n";
    return 0;
}
```

:::
