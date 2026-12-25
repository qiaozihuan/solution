考虑最简单的，如果按照每块的高度排序依次放，显然可能被一个 Z 字左边卡一个比 Z 最低比 Z 低的或者最低比 Z 高的，就假掉了。

考虑稍微简单的情况，如果所有块都是简单的上下关系，我们只需要确定出一个拿取的顺序即可，按照同一列的上下关系建出图来跑拓扑即可。

发现两个块可能会有嵌套的情况，刚才的做法是可以拓展的，跑完拓扑之后我们按题意模拟的过程可以等价于，让刚才拓扑的边带边权，边权为上下距离差，跑最短路，得到的就是所有点最大的下落距离。

现在发现嵌套已经影响不到了，因为同一边可以被边权区分，跑最短路就可以得到先卡住的块了，复杂度 $O(nm\log nm)$。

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
ll n,m,cnt,dep[N],fa[N],L[N],R[N],U[N],D[N],vis[N],dis[N];string s[N];vector<ll> id[N];vector<pii> g[N];
inline ll Find(ll x){return fa[x]==x?x:fa[x]=Find(fa[x]);}
inline void Link(ll x,ll y){x=Find(x),y=Find(y);if(x!=y) fa[x]=y;}
bool ED;
signed main(){
    IOS;cin>>n>>m;fo(1,i,n) cin>>s[i],s[i]=' '+s[i]+' ',id[i].resize(m+2,0);s[0].resize(m+2,' '),s[n+1].resize(m+2,' ');
    fo(1,i,n) fo(1,j,m) if(s[i][j]=='#') id[i][j]=++cnt,fa[cnt]=cnt;
    fo(1,i,n) fo(1,j,m) if(s[i][j]=='#')
    {
        if(s[i][j-1]=='#') Link(id[i][j],id[i][j-1]);
        if(s[i][j+1]=='#') Link(id[i][j],id[i][j+1]);
        if(s[i-1][j]=='#') Link(id[i][j],id[i-1][j]);
        if(s[i+1][j]=='#') Link(id[i][j],id[i+1][j]);
    }
    fo(1,i,n) fo(1,j,m) if(s[i][j]=='#') id[i][j]=Find(id[i][j]);
    fo(1,j,m)
    {
        ll nw=0;fo(1,i,n) if(s[i][j]=='#')
            nw?g[id[i][j]].pb(mk(id[nw][j],i-nw-1)),1:1,nw=i;
        if(nw) g[0].pb(mk(id[nw][j],n-nw));
    }priority_queue<pii,vector<pii>,greater<pii>> pq;fo(0,i,cnt+1) dis[i]=INF;dis[0]=0;pq.push(mk(0,0));
    while(pq.size())
    {
        ll x=pq.top().se;pq.pop();if(vis[x]) continue;vis[x]=1;
        for(auto [y,w]:g[x]) if(dis[y]>dis[x]+w) dis[y]=dis[x]+w,pq.push(mk(dis[y],y));
    }
    Fo(n,i,1) fo(1,j,m) if(s[i][j]=='#') s[i][j]='.',s[i+dis[id[i][j]]][j]='#';
    fo(1,i,n){fo(1,j,m) cout << s[i][j];cout << '\n';}
    cerr << "Time: " << (double)clock()/CLOCKS_PER_SEC << "s\n";
    cerr << "Memory: " << abs(&ST - &ED) / 1024.0 / 1024.0 << " MB\n";
    return 0;
}
``````

:::
