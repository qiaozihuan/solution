考虑 $\gcd$ 的性质非常好，令 $\gcd$ 变化的最多只有 $\log V$ 个点，于是我们摁着做应该可以暴力做到三个或者四个老哥，瓶颈应该在 $\log^2$ 个变化区间还要线段树二分。

但是这太难写了，因为是单点修改，考虑分治，每次只处理跨中点的区间，显然我们只需要处理左区间的后缀 $\gcd$ 和右区间的前缀 $\gcd$，而本质不同的 $\gcd$ 只有 $\log V$ 个，于是直接做可以做到空间线性时间 $O(n\log n)$，带上单点修改只需要把分治变成线段树，存一下每个节点的前后缀 $\gcd$ 即可，空间 $O(n\log V)$，时间复杂度 $O(n\log n\log V)$。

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

typedef int ll;
// typedef long long ll;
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
ll n,q,a[N],op,l,r;
struct SGT
{
    ll l,r;i64 sum;vector<pii> pre,suf;
    SGT(){l=r=sum=0,pre.clear(),suf.clear();}
}tree[N<<2];
#define rt tree[root]
#define ls tree[root<<1]
#define rs tree[root<<1|1]
inline SGT mrg(SGT L,SGT R)
{
    SGT _;_.sum=L.sum+R.sum,_.l=L.l,_.r=R.r;
    ll nw=0,len=0;for(auto [x,k]:L.suf) len+=k;
    for(auto [x,k]:R.pre)
    {
        while(nw<L.suf.size()&&__gcd(x,L.suf[nw].fi)==1) len-=L.suf[nw].se,++nw;
        _.sum+=1ll*len*k;
    }
    for(auto [x,k]:L.pre) _.pre.pb(mk(x,k));
    for(auto [x,k]:R.pre)
    {
        if(__gcd(x,_.pre.back().fi)==_.pre.back().fi) _.pre.back().se+=k;
        else _.pre.pb(mk(__gcd(x,_.pre.back().fi),k));
    }
    reverse(all(R.suf)),reverse(all(L.suf));
    for(auto [x,k]:R.suf) _.suf.pb(mk(x,k));
    for(auto [x,k]:L.suf)
    {
        if(__gcd(x,_.suf.back().fi)==_.suf.back().fi) _.suf.back().se+=k;
        else _.suf.pb(mk(__gcd(x,_.suf.back().fi),k));
    }reverse(all(_.suf));return _;
}
inline void pushup(ll root){rt=mrg(ls,rs);}
inline void build(ll root,ll l,ll r){rt.l=l,rt.r=r;if(l==r) return rt.pre.pb(mk(a[l],1)),rt.suf.pb(mk(a[l],1)),rt.sum=(a[l]!=1),void();ll mid=l+r>>1;build(root<<1,l,mid),build(root<<1|1,mid+1,r);pushup(root);}
inline void upd(ll root,ll x,ll k){ll l=rt.l,r=rt.r;if(l==r) return rt.pre.clear(),rt.suf.clear(),rt.pre.pb(mk(k,1)),rt.suf.pb(mk(k,1)),rt.sum=(k!=1),void();ll mid=l+r>>1;if(x<=mid) upd(root<<1,x,k);else upd(root<<1|1,x,k);pushup(root);}
inline SGT qry(ll root,ll x,ll y){ll l=rt.l,r=rt.r;if(x<=l&&y>=r) return rt;ll mid=l+r>>1;if(x>mid) return qry(root<<1|1,x,y);if(y<=mid) return qry(root<<1,x,y);return mrg(qry(root<<1,x,y),qry(root<<1|1,x,y));}
bool ED;
signed main(){
    read(n,q);fo(1,i,n) read(a[i]);build(1,1,n);
    fo(1,i,q) read(op,l,r),(op==1?upd(1,l,r),1:(wr(qry(1,l,r).sum),pr,1));
    
    cerr << "Time: " << (double)clock()/CLOCKS_PER_SEC << "s\n";
    cerr << "Memory: " << abs(&ST - &ED) / 1024.0 / 1024.0 << " MB\n";
    return 0;
}
``````

:::
