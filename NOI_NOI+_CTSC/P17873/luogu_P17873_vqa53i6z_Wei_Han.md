令 $p_i$ 表示前缀和数组，那么答案等价于 $\frac{p_i - p_j}{i-j}$，不难发现这是斜率形式，考虑将每个点当做 $(p_i,i)$ 处理。

相当于我们要对每个点找到前后 $k$ 个点组成的凸包上到这个点的斜率最大值，凸包删点是困难的，考虑分治。

对于分治区间 $[l,r]$，对 $(mid,r]$ 每个位置查询 $[l,mid]$ 中距离不超过 $k$ 的点组成的凸包，反着扫右边动态给左边凸包加点即可。

求左区间答案同理。对左边维护右边的上凸包，对右边维护左边的下凸包，每次在凸包上二分找斜率最大点即可。从两侧到中间的限制显然越来越小，要对左右分别做一下前后缀 $\max$。

场上凸包基本没写对几个地方都过样例了，实现细节比较多，复杂度 $O(n\log^2 n)$。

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
// typedef long long ll;
typedef __int128 ll;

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
   if(x<0)putchar('-'),x=-x;int buf[51],top=0;while(x)buf[++top]=x%10,x/=10;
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

const ll N=1e6+5,M=1e5+5;
ll n,k,a[N];pii st[N];
struct Frac
{
    ll x,y;
    Frac(ll _x=-INF,ll _y=1){x=_x,y=_y;}
    inline bool operator >(const Frac &b)const
    {
        return (i128)x*b.y>(i128)b.x*y;
    }
    inline bool operator <(const Frac &b)const
    {
        return (i128)x*b.y<(i128)b.x*y;
    }
}ans[N],_ans[N];
inline void sol(ll l,ll r)
{
    if(l==r) return;ll mid=l+r>>1;sol(l,mid),sol(mid+1,r);
    ll L=max(l-1,mid-k),R=mid-1,top=0;fo(l-1,i,r+1) _ans[i]=Frac();
    fo(L,i,mid-1)
    {
        while(R<min(r,i+k))
        {
            ++R;while(top>=2&&i128(st[top].se-st[top-1].se)*(R-st[top].fi)<=
                              i128(a[R]-st[top].se)*(st[top].fi-st[top-1].fi)) 
                --top;
            st[++top]=mk(R,a[R]);
        }if(!top) continue;ll _l=1,_r=top;
        while(_l<_r)
        {
            ll mid=_l+_r>>1;
            if(i128(st[mid].se-a[i])*(st[mid+1].fi-i)<=(st[mid+1].se-a[i])*(st[mid].fi-i))
                _l=mid+1;else _r=mid;
        }_ans[i]=Frac(st[_l].se-a[i],st[_l].fi-i);
    }Frac res;fo(L,i,mid) i>=l?ckmx(ans[i],res):1,i<=mid-1?ckmx(res,_ans[i]):1;
    top=0,L=mid;Fo(r,i,mid)
    {
        while(L>max(l-1,i-k))
        {
            --L;while(top>=2&&
                    i128(st[top].se-a[L])*(st[top-1].fi-st[top].fi)>=
                    i128(st[top-1].se-st[top].se)*(st[top].fi-L)) 
                --top;
            st[++top]=mk(L,a[L]);
        }if(!top) continue;ll _l=1,_r=top;
        while(_l<_r)
        {
            ll mid=_l+_r>>1;
            if(i128(a[i]-st[mid].se)*(i-st[mid+1].fi)<=i128(a[i]-st[mid+1].se)*(i-st[mid].fi)) 
                _l=mid+1;else _r=mid;
        }_ans[i]=Frac(a[i]-st[_l].se,i-st[_l].fi);
    }res=Frac();Fo(r,i,mid+1) ckmx(res,_ans[i]),ckmx(ans[i],res);
}
bool ED;
signed main(){
    read(n,k);fo(1,i,n) read(a[i]),ans[i]=Frac(a[i],1),a[i]+=a[i-1];
    sol(1,n);fo(1,i,n) k=__gcd(ans[i].x<0?-ans[i].x:ans[i].x,ans[i].y),wr(ans[i].x/k),putchar('/'),wr(ans[i].y/k),pr;
    
    cerr << "Time: " << (double)clock()/CLOCKS_PER_SEC << "s\n";
    cerr << "Memory: " << abs(&ST - &ED) / 1024.0 / 1024.0 << " MB\n";
    return 0;
}
```

:::
