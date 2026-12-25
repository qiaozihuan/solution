训一下代码能力，本来半个小时就写完了，结果没插入最小值虚空调了半个小时，还导致放学走晚了 /fn。

比较套路的，发现我们要求的信息距离是 $(u,v)$ 链最近的点的距离，这个距离乘二加上链长就是答案。

考虑静态问题怎么做，我们可以维护每个点子树内/外距离最近的点的距离，然后线段树区间查询最小值。

其实我们并不需要额外维护子树外最小值，查询路径的时候多插一下 $\operatorname{LCA}(u,v) \to 1$ 的链上 $dep_x - 2dep_{\operatorname{LCA}(\operatorname{LCA}(u,v),x)}$ 即可，这个可以对每个点的子树额外维护一个信息，就只需要维护子树信息了。

考虑带修怎么办，我们沿用经典 trick，每个点只维护这个点和轻儿子的信息，查询链信息并就可以得到整棵树的信息了。

具体地，分类讨论染色点的位置：

![无](https://cdn.luogu.com.cn/upload/image_hosting/1uzqm0ls.webp)

蓝色点是染色点，紫色点是查询的路径，红色边是重边，最上面是根，有这几种情况：

1. 染色点跳到的重链上的点就在查询路径上，我们只需要这个点到路径的最短距离，记染色点是 $y$，路径上的点是 $x$，那么即维护 $dep_y - dep_x$ 的最小值。
2. 染色点跳到的第一个重链上的点不在查询路径上，此时我们需要的是 $dep_y - dep_x$，但是 $x$ 不是他跳上来的点。注意到此时的 $x$ 一定是我们查询路径时跳上来的那个点，只维护链 $dep_y$ 最小值，查询 $x$ 到链尾的最小值即可。
3. 染色点在 $u$ 或 $v$ 的子树内，这个同 $2$，查询到链尾的 $dep_y$ 最小值即可。
4. 染色点在 $\operatorname{LCA}$ 外面，并且直接跳到 $\operatorname{LCA}$ 到根的链上的点，我们直接维护 $dep_u - 2dep_x$ 的最小值，最后加上 $dep_{\operatorname{LCA}}$ 即可。
5. 染色点在 $\operatorname{LCA}$ 外面，但是没有直接跳到到根链上，我们还是同 $2$，要查询到链尾的 $dep_u - 2dep_x$ 的最小值。

然后就讨论完了，每个点维护轻子树 $dep_u,dep_u - dep_x,dep_u - 2dep_x$ 的最小值即可，增删拿个 ```multiset``` 维护即可，复杂度 $O(n\log^2 n)$。

代码好像写的有点冗余了。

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
   s=0;int f=1;char c=getchar();while(!isdigit(c)){if(c=='-')f=-1;c=getchar();}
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

// template<class... T> void deb_(int line, const T&... v){cerr<<"LINE "<<line<<" =";int _[]={0,(cerr<<' '<<v,0)...};(void)_;cerr<<'\n';}
// #define deb(...) deb_(__LINE__, __VA_ARGS__)

const ll _N=1e6+5;ll Pre[_N],Inv[_N];
inline ll qpow(ll a,ll b){return !b?1ll:M_(1ll*qpow(M_(a,a),b>>1ll),((b&1ll)?a:1ll));}
inline ll C(ll n,ll m){return (n<m||n<0||m<0)?0ll:M_(Pre[n],Inv[m],Inv[n-m]);}
inline void InitC(ll n){Pre[0]=1;fo(1,i,n) Pre[i]=M_(Pre[i-1],i);Inv[n]=qpow(Pre[n],mod-2);Fo(n-1,i,1) Inv[i]=M_(Inv[i+1],(i+1));Inv[0]=1;}

const ll N=2e5+5,M=1e5+5;
ll n,q,u,v,id[N],w[N],fa[N],top[N],siz[N],dep[N],son[N],ed[N],st[19][N],vis[N],cnt,opt;vector<ll> g[N];
inline ll chk(ll x,ll y){return dep[x]<dep[y]?x:y;}
inline ll LCA(ll l,ll r){if(l==r) return l;if((l=id[l])>(r=id[r])) swap(l,r);++l;ll lg=__lg(r-l+1);return chk(st[lg][l],st[lg][r-(1<<lg)+1]);}
inline ll dis(ll x,ll y){return dep[x]+dep[y]-2*dep[LCA(x,y)];}
inline void dfs1(ll x,ll f,ll d){fa[x]=f,dep[x]=d,siz[x]=1;for(ll y:g[x]) if(y!=f) dfs1(y,x,d+1),siz[x]+=siz[y],siz[y]>siz[son[x]]?son[x]=y,1:1;}
inline void dfs2(ll x,ll nt){top[x]=nt,id[x]=++cnt,ed[nt]=x,st[0][cnt]=fa[x];if(!son[x])return;dfs2(son[x],nt);for(ll y:g[x]) if(y!=fa[x]&&y!=son[x]) dfs2(y,y);}
struct SegMent
{
    multiset<ll> info[N];ll a[N];
    struct SGT{ll l,r,sum;}tree[N<<2];
    #define rt tree[root]
    #define ls tree[root<<1]
    #define rs tree[root<<1|1]
    inline void pushup(ll root){rt.sum=min(ls.sum,rs.sum);}
    inline void build(ll root,ll l,ll r){rt.sum=inf,rt.l=l,rt.r=r;if(l==r) return;ll mid=l+r>>1;build(root<<1,l,mid),build(root<<1|1,mid+1,r);}
    inline void upd(ll root,ll x,ll k){ll l=rt.l,r=rt.r;if(l==r) return rt.sum=k,void();ll mid=l+r>>1;if(x<=mid) upd(root<<1,x,k);else upd(root<<1|1,x,k);pushup(root);}
    inline ll qry(ll root,ll x,ll y){ll l=rt.l,r=rt.r;if(x<=l&&y>=r) return rt.sum;ll mid=l+r>>1,ans=inf;if(x<=mid) ans=qry(root<<1,x,y);if(y>mid) ckmn(ans,qry(root<<1|1,x,y));return ans;}
}t1,t2,t3;
inline void ins(ll x,ll u)
{
    if(!x) return;ll d;
    d=dep[u]-dep[x];t1.info[x].insert(d);if(t1.a[x]>d) t1.upd(1,id[x],d),t1.a[x]=d;
    d=dep[u];t2.info[x].insert(d);if(t2.a[x]>d) t2.upd(1,id[x],d),t2.a[x]=d;
    d=dep[u]-2*dep[x],t3.info[x].insert(d);if(t3.a[x]>d) t3.upd(1,id[x],d),t3.a[x]=d;
    ins(fa[top[x]],u);
}
inline void del(ll x,ll u)
{
    if(!x) return;ll d;
    d=dep[u]-dep[x],t1.info[x].erase(t1.info[x].lbd(d)),t1.upd(1,id[x],t1.info[x].size()?t1.a[x]=(*t1.info[x].begin()),(*t1.info[x].begin()):(t1.a[x]=inf,inf)),
    d=dep[u],t2.info[x].erase(t2.info[x].lbd(d)),t2.upd(1,id[x],t2.info[x].size()?t2.a[x]=(*t2.info[x].begin()),(*t2.info[x].begin()):(t2.a[x]=inf,inf)),
    d=dep[u]-2*dep[x],t3.info[x].erase(t3.info[x].lbd(d)),t3.upd(1,id[x],t3.info[x].size()?t3.a[x]=(*t3.info[x].begin()),(*t3.info[x].begin()):(t3.a[x]=inf,inf));
    del(fa[top[x]],u);
}
inline ll qry_chain(ll x,ll y)
{
    ll ans=inf;while(top[x]^top[y])
    {
        if(dep[top[x]]<dep[top[y]]) swap(x,y);
        ckmn(ans,t1.qry(1,id[top[x]],id[x])),
        ckmn(ans,t2.qry(1,id[x],id[ed[top[x]]])-dep[x]),x=fa[top[x]];
    }if(dep[x]<dep[y]) swap(x,y);
    ckmn(ans,t1.qry(1,id[y],id[x]),t2.qry(1,id[x],id[ed[top[x]]])-dep[x]);return ans;
}
inline ll qry(ll x,ll u)
{
    if(!x) return inf;ll res=qry(fa[top[x]],u);
    ckmn(res,t3.qry(1,id[top[x]],id[x])+dep[u],t2.qry(1,id[x],id[ed[top[x]]])+dep[u]-2*dep[x]);
    return res;
}
bool ED;
signed main(){
    read(n,q);fo(1,i,n-1) read(u,v),g[u].pb(v),g[v].pb(u);
    dfs1(1,0,1),dfs2(1,1),t1.build(1,1,n),t2.build(1,1,n),t3.build(1,1,n);fo(0,i,n+1) t1.a[i]=t2.a[i]=t3.a[i]=inf;
    fo(1,i,__lg(n)) fo(1,j,n-(1<<i)+1) st[i][j]=chk(st[i-1][j],st[i-1][j+(1<<i-1)]);
    fo(1,i,q)
    {
        ll op,u,v;read(op,u);if(op==2) read(v);
        if(op==1) opt-=vis[u],!vis[u]?ins(u,u):del(u,u),vis[u]^=1,opt+=vis[u];
        if(op==2)
        {
            if(!opt){wr(-1),pr;continue;};ll res=qry_chain(u,v),lca=LCA(u,v);
            ckmn(res,qry(lca,lca)),wr(2*res+dep[u]+dep[v]-2*dep[lca]),pr;
        }
    }

    cerr << "Time: " << (double)clock()/CLOCKS_PER_SEC << "s\n";
    cerr << "Memory: " << abs(&ST - &ED) / 1024.0 / 1024.0 << " MB\n";
    return 0;
}
```

:::
