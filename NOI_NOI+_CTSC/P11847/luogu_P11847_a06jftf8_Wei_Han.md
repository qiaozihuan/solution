> 长 $n$ 的序列，选 $0$ 有 $a_i$ 的贡献，选 $1$ 有 $-b_i$ 的贡献，A 可以选择一个子集，初始全部为 $0$，对于 $k \in [0,n]$，求出 B 选择 $k$ 个数使得变成 $1$ 后代价最小的情况下，A 初始的最优选择能带来的代价最大值。
>
> $1 \le n \le 2\times 10^5,1 \le V \le 10^9$。

显然把 $0 \to 1$ 的代价是贡献减去 $a_i + b_i$，所以把序列按照 $a_i + b_i$ 降序排列后，B 会选择前 $k$ 个翻转。

因此我们有一个暴力做法，对每个 $k$，枚举分界点 $p$，使得 B 选择的 $k$ 个翻转点都 $\le p$，显然后面的所有点 A 都选，所以只需要维护前缀 $b$ 的前 $k$ 小值，主席树即可，复杂度 $O(n^2\log n)$。

观察一下，能发现这个东西有决策单调性，具体地，记 $p_k$ 是 $k$ 的最优选点，如果存在 $p_{k+1} < p_k$，显然 $p_k$ 和 $p_{k+1}$ 在各自的方案中是必选的，而在 $p_{k+1}$ 的方案中没有 $p_k$，而且把 $p_{k+1}$ 中的任意一个点换掉都是更劣的，把 $p_k$ 中的任意一个点换掉也是更劣的，显然这两个矛盾，所以存在决策单调性。

直接上决策单调性分治即可，复杂度 $O(n\log^2 n)$。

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

const ll N=2e5+5,M=1e5+5;
ll n,m,q,ans[N],p[N],suf[N],rot[N],cnt;pii a[N];vector<ll> vec;
struct SGT{ll l,r,sum,cnt;}tree[N<<5];
#define rt tree[root]
#define ls tree[tree[root].l]
#define rs tree[tree[root].r]
inline void upd(ll &root,ll las,ll l,ll r,ll x,ll k)
{
    root=++cnt,rt=tree[las],rt.sum+=k,rt.cnt++;if(l==r)return;
    ll mid=l+r>>1;if(x<=mid) upd(rt.l,tree[las].l,l,mid,x,k);else upd(rt.r,tree[las].r,mid+1,r,x,k);
}
inline ll qry(ll root,ll l,ll r,ll k)
{
    if(l==r) return min(rt.cnt,k)*vec[l-1];ll mid=l+r>>1;
    if(ls.cnt>=k) return qry(rt.l,l,mid,k);return ls.sum+qry(rt.r,mid+1,r,k-ls.cnt);
}
inline ll calc(ll x,ll k){if(x<k) return -INF;return suf[x+1]-qry(rot[x],1,m,k);}
inline void sol(ll l,ll r,ll sl,ll sr)
{
    ll mid=l+r>>1,p=max(sl,mid),val;ans[mid]=-INF;
    fo(max(sl,mid),i,sr) if((val=calc(i,mid))>ans[mid]) ans[mid]=val,p=i;
    if(l<mid) sol(l,mid-1,sl,p);if(r>mid) sol(mid+1,r,p,sr);
}
bool ED;
signed main(){
    read(n,q);vec.pb(0);fo(1,i,n) read(a[i].fi,a[i].se),vec.pb(a[i].se);
    sort(all(vec)),vec.erase(unique(all(vec)),vec.end());m=vec.size();
    sort(a+1,a+1+n,[&](pii i,pii j){return i.fi+i.se>j.fi+j.se;});
    fo(1,i,n) upd(rot[i],rot[i-1],1,m,lbd(all(vec),a[i].se)-vec.begin()+1,a[i].se);
    Fo(n,i,1) suf[i]=suf[i+1]+a[i].fi;sol(0,n,0,n);fo(1,i,q) read(m),wr(ans[m]),pr;

    cerr << "Time: " << (double)clock()/CLOCKS_PER_SEC << "s\n";
    cerr << "Memory: " << abs(&ST - &ED) / 1024.0 / 1024.0 << " MB\n";
    return 0;
}
```

:::
