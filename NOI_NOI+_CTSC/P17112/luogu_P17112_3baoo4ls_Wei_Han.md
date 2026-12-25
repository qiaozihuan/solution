一个老哥怎么做啊。

考虑这种形式的操作肯定不好直接处理，从 $\gcd$ 入手，考虑将每一个点写作 $\gcd(kx+b,c)$ 的形式，显然初始 $k=b_i,b=a_i,c=0$。根据辗转相除，显然两个 $\gcd$ 是可以合并的，具体地，记其为 $\gcd(k_1x+b_1,c_1),\gcd(k_2x+b_2,c_2)$，钦定 $k_1 \ge k_2 > 0$，令 $q \gets \lfloor \frac{k1}{k2}\rfloor$，辗转相除得到 $\gcd((k_1-qk_2)x+b_1-qb_2,k_2x+b_2,c_1,c_2)$，然后继续递归下去，显然最后我们可以消掉一个带 $x$ 的项，就完成了合并过程。

因此，我们可以做到 $O(\log V)$ 合并两个 $\gcd$，注意这里我们默认 $x$ 全相同，因为每次做 $x \gets x+1$ 时，直接把 $\gcd$ 改成 $\gcd(kx+b+k,c)$ 即可，即令 $b \gets b+k$，所以 $x$ 可能只是一个占位符的作用？

区间修改上线段树就行了，复杂度 $O(n\log n\log V)$。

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
ll n,q,op,l,r,a[N],b[N];
inline ll gcd(ll x,ll y){return !y?x:gcd(y,x%y);}
struct Data
{
    ll k,b,c;Data(){k=b=c=0;}
    inline ll ans(){return abs(gcd(b,c));}
};
inline Data operator +(Data d,Data a)
{
    Data _;ll t;if(d.k>a.k) swap(d.k,a.k),swap(d.b,a.b),swap(d.c,a.c);
    while(d.k) t=a.k/d.k,a.b-=t*d.b,a.k-=d.k*t,swap(d.k,a.k),swap(d.b,a.b);
    _.c=abs(gcd(d.c,gcd(a.c,d.b)));_.k=a.k,_.b=a.b;return _;
}

struct SGT{ll l,r,lz;Data s;}tree[N<<2];
#define rt tree[root]
#define ls tree[root<<1]
#define rs tree[root<<1|1]
inline void pushup(ll root){rt.s=ls.s+rs.s;}
inline void build(ll root,ll l,ll r){rt.lz=0,rt.l=l,rt.r=r,rt.s=Data();if(l==r) return rt.s.k=b[l],rt.s.b=a[l],void();ll mid=l+r>>1;build(root<<1,l,mid),build(root<<1|1,mid+1,r),pushup(root);}
inline void mdf(ll root,ll k){rt.lz+=k,rt.s.b+=k*rt.s.k;}
inline void pd(ll root){if(rt.lz) mdf(root<<1,rt.lz),mdf(root<<1|1,rt.lz),rt.lz=0;}
inline void upd(ll root,ll x,ll y){ll l=rt.l,r=rt.r;if(x<=l&&y>=r) return mdf(root,1);ll mid=l+r>>1;pd(root);if(x<=mid) upd(root<<1,x,y);if(y>mid) upd(root<<1|1,x,y);pushup(root);}
inline Data qry(ll root,ll x,ll y){ll l=rt.l,r=rt.r;if(x<=l&&y>=r) return rt.s;ll mid=l+r>>1;pd(root);if(x>mid) return qry(root<<1|1,x,y);if(y<=mid) return qry(root<<1,x,y);Data _=qry(root<<1,x,y);if(_.ans()==1) return _;return _+qry(root<<1|1,x,y);}
inline void solve()
{
    read(n,q);fo(1,i,n) read(a[i]);fo(1,i,n) read(b[i]);build(1,1,n);
    fo(1,i,q) read(op,l,r),(op==1?upd(1,l,r),1:(wr(qry(1,l,r).ans()),pr,1));
}
bool ED;
signed main(){
    ll T;read(T);while(T--) solve();    
    
    cerr << "Time: " << (double)clock()/CLOCKS_PER_SEC << "s\n";
    cerr << "Memory: " << abs(&ST - &ED) / 1024.0 / 1024.0 << " MB\n";
    return 0;
}
``````

:::
