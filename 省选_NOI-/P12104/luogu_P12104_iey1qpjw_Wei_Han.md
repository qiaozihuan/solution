> 给定一棵 $2n$ 个点的树，有 $n$ 种颜色，每个颜色的点有两个，可以进行若干次交换，每个点只能被交换一次，求最终最多有多少直接相连的同色点。
>
> $1 \le n \le 10^5$。

考虑先把树的最大匹配求出来，显然这个是上界，可以说明，我们一定能取到这个上界。

考虑一个异色二元环 $(u,v)$，记 $p_u$ 为与 $u$ 同色的点的位置：

- 如果 $p_u$ 也在一个二元环内，就交换 $p_u,v$，然后找到 $v$ 新的那个二元环的颜色 $w$，交换 $w,p_v$ 之类的，一直递归下去。
- 如果 $p_u$ 是个孤立点，我们还是交换 $p_u,v$，现在 $v$ 不能动了，所以 $p_v$ 也没用了，如果 $p_v$ 也是孤点，显然没有影响，否则我们一定可以再找到一个异色二元组 + 孤点的组合，使得 $p_v$ 在这个二元组内，将 $p_v$ 和孤点交换，然后递归做刚才的事情即可，因为有 $2n$ 个点，所以一定可以找到一个这样的组合。

这也就说明了我们这样操作一定可以达到上界，复杂度看你怎么实现了，可以做到 $O(n)$。

:::info[代码]

```cpp
#include <bits/stdc++.h>
#include <cassert>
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

typedef int ll;
// typedef long long ll;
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

const ll N=2e5+5,M=1e5+5;
ll n,u,v,col[N],mat[N],p[N];vector<ll> g[N];vector<pii> ans;set<ll> st;
inline void dfs(ll x,ll f){for(ll y:g[x]) if(y!=f) dfs(y,x);if(f&&!mat[f]&&!mat[x]) mat[f]=x,mat[x]=f;}
inline ll chk(ll x){return !mat[x]&&mat[p[x]];}
inline void SWAP(ll a,ll b)
{
    ans.pb(mk(a,b));ll c=mat[a],d=mat[b],e=p[a],f=p[b];
    if(chk(a)) st.erase(a);if(chk(e)) st.erase(e);
    if(chk(b)) st.erase(b);if(chk(f)) st.erase(f);
    swap(col[a],col[b]),p[a]=f,p[f]=a,p[b]=e,p[e]=b;
    if(chk(a)) st.insert(a);if(chk(e)) st.insert(e);
    if(chk(b)) st.insert(b);if(chk(f)) st.insert(f);
}
inline void sol(ll a)
{
    if(!mat[a]||col[a]==col[mat[a]]) return;
    ll b=mat[a],c=p[a],d=mat[c];if(d) SWAP(b,c),sol(c);
    else
    {
        SWAP(b,c);ll e=p[c];if(!mat[e]) return;assert(st.size());
        auto it=st.begin();if((*it)==c) ++it;ll f=*it;st.erase(it),SWAP(e,f),sol(e);
    }
}
inline void solve()
{
    read(n);fo(1,i,n*2) read(col[i]);fo(1,i,n*2-1) read(u,v),
        g[u].pb(v),g[v].pb(u);fo(1,i,n*2) if(g[i].size()==1){dfs(i,0);break;}
    vector<ll> vis(n+1,0);fo(1,i,n*2) if(!vis[col[i]]) vis[col[i]]=i;else p[i]=vis[col[i]],p[vis[col[i]]]=i;
    fo(1,i,n*2) if(chk(i)) st.insert(i);fo(1,i,n*2) if(mat[i]&&col[mat[i]]!=col[i]) sol(i);
    wr(ans.size()),pr;for(auto [x,y]:ans) wr(x),pp,wr(y),pr;
    fo(0,i,n*2+1) col[i]=mat[i]=p[i]=0,vector<ll>().swap(g[i]);ans.clear();st.clear();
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
