从 [blog](https://www.cnblogs.com/Wei-Han-Fei/p/18806972) 搬来的。

参考文章：

[DP 优化方法大杂烩 I. by Alex_Wei](https://www.cnblogs.com/alex-wei/p/DP_Involution.html)

[DP 优化方法大杂烩 II. by Alex_Wei](https://www.cnblogs.com/alex-wei/p/DP_optimization_method_II.html)

[DP 的决策单调性优化总结 by command_block](https://www.luogu.me/article/vx7a76on)

[oiwiki](https://oi-wiki.org/dp/opt/quadrangle/#%E7%AE%80%E5%8C%96-larsch-%E7%AE%97%E6%B3%95)

## 决策单调性：分治

常用于 2D/1D 的 dp 优化，而且要求一维是层数，而且必须是相邻层数之间的转移。

决策单调性是一个很优秀的性质，我们有许多方法来优化具有决策单调性的 dp，而决策单调性一般是体现在 1D 维度上的，设 $f_i$ 表示当前层，$g_i$ 表示上一层，那么对于 $f_i$ 从 $g_{p_i}$ 转移，则有如果 $j>i$，那么 $p_j \ge p_i$。

### 四边形不等式

对于一个 1D/1D 的 dp 来说，其转移式子一般可以写为 $f_i = f_j + w(i,j)$，如果 $w(i,j)$ 满足**四边形不等式**，那么 $f$ 具有决策单调性。

**四边形不等式**，即**包含劣于相交**，假设我们要最小化 $f$，那么 $w(i,j)$ 需对于任意 $a < b < c < d$，满足 $w(a,d) + w(b,c) \le w(a,c) + w(b,d)$，因为这个不等式可以被刻画为平面上一个平行四边形，于是被称为四边形不等式。

然后我们来证明为什么 $w(l,r)$ 满足四边形不等式，则 $f$ 具有决策单调性，考虑反证法，假设存在 $p_j < p_i < i < j$，因为 $p$ 是最小的决策点，此时要代价最小，那么有：

$$f_{p_j} + w(p_j,i) \ge f_{p_i} + w(p_i,i)$$

$$f_{p_i} + w(p_i,j) \ge f_{p_j} + w(p_j,j)$$

两式相加可以得到：

$$w(p_j,i) + w(p_i,j) \ge w(p_i,i) + w(p_j,j)$$

由于此时满足四边形不等式，所以有 $w(p_j,i) + w(p_i,j) \le w(p_j,j) + w(p_i,i)$，对于 $w(p_j,i) + w(p_i,j) < w(p_j,j) + w(p_i,i)$，与上式矛盾，对于 $w(p_j,i) + w(p_i,j) = w(p_j,j) + w(p_i,i)$，由于此时 $p_i = p_j$，与 $p_i$ 的最小性矛盾，假设不成立，证毕。

其实大多数时候都只是猜测满足四边形不等式的。

### 算法简介

然后来说如何根据决策单调性分治优化 dp。

因为相邻两层之间的转移是满足决策单调性的，于是我们可以每次选取区间中点 $m$ 并暴力求出 $m$ 的答案及最优决策点 $p_m$，注意需满足 $p_m \le m$，然后递归处理 $[l,m)$ 和 $(m,r]$，用 $p_m$ 来缩小每个区间的决策范围，类似整体二分的思路。

对于 $[l,m)$，其决策范围为 $[pl,p_m]$，对于 $(m,r]$，其决策范围为 $[p_m,pr]$，这样递归只有 $O(\log n)$ 层，每层只需要便利 $O(n)$ 次，所以复杂度 $O(n\log n)$。

$k$ 层的话就暴力记录上一层答案，然后再跑一遍分治即可，复杂度 $O(nk\log n)$。

### 贡献难算

有些时候，$w(l,r)$ 我们不好 $O(1)$ 快速计算，但是我们可以快速将 $w(l,r)$ 推到 $w(l-1,r)$ 或者 $w(l,r+1)$，一次扩展时间为 $O(t)$，那么决策单调性依旧可以做到 $O(nt\log n)$，即端点的移动总次数只有 $O(n\log n)$，类比莫队的查询，每一次暴力移动左右端点。

考虑分析这个复杂度：

- 对于右端点，它是区间中点，所以只会是从 $l$ 走到 $m$，或者从 $r$ 走到 $m$，只会有 $O(n)$ 次移动。

- 对于左端点，它是每一次的决策点，在进入 $[l,m)$ 和 $(m,r]$ 中时，移动次数是 $pr-pl$ 级别的，也只有 $O(n)$。

于是，指针的总移动次数只有 $O(n\log n)$，总复杂度只有 $O(nv\log n)$。

### 动态计算

注意到上述我们解决是形如分为至少或恰好 $k$ 段的问题，复杂度为 $O(nk\log n)$。

如果不对段数做限制呢，我们可以二分队列做到 $O(n\log n)$，那如果贡献难算呢，因为二分队列的复杂度依赖于贡献的随机访问，我们需要另寻一种办法。

这种做法叫做 [简化 LARSCH 算法](https://oi-wiki.org/dp/opt/quadrangle/#%E7%AE%80%E5%8C%96-larsch-%E7%AE%97%E6%B3%95)，原始的 LARSCH 算法可以在 $O(n)$ 的时间内解决决策单调性 dp 问题。

为了处理移动访问的贡献，我们仍然采用分治，记 $i$ 在 $[1,j)$ 的决策点为 $p_j(i)$，最优决策点为 $p(i)$，处理区间 $(l,r]$ 时，我们已知仅考虑 $[1,l]$ 时 $[1,l]$ 和 $r$ 的决策点与最优值，算法流程如下：

1. 决策 $(l,r]$ 中点在只考虑 $[1,l]$ 时的最优决策点，具体地，枚举 $[p(l),p_l(r)]$ 更新 $mid$ 的最优决策点。

2. 递归进入 $(l,mid]$ 的子问题。

3. 决策 $r$ 在只考虑 $[1,mid]$ 时的最优决策点，具体地，枚举 $[l,mid]$ 更新 $r$ 的最优决策点。

4. 递归进入 $(mid,r]$ 的子问题。

关于正确性，能够证明对于某个前缀 $[1,l]$ 原问题仍然有决策单调性，即 $p(l) = p_l(l) \le p_l(mid) \le p_r(r)$。

关于时间复杂度，对于区间 $[l,r]$，能够发现我们暴力枚举了区间 $[p(l),p_r(l)]$ 和 $[l,mid]$，因为决策单调性，决策树上同一层中每个点只会被访问一次，复杂度 $O(n\log n)$。

对于贡献难算，我们类似之前的做法，用莫队式的移动处理，但是这里要注意，不能使用一个莫队同时维护 $1,3$ 两步，否则单次的复杂度会退化成  $[p(l),mid]$ 的长度，这个显然可以被卡到 $O(n^2)$，因此我们需要两个莫队分别维护两个的贡献，复杂度为 $O(n\log n)$。

#### [P17210 【模板】半在线决策单调性](https://www.luogu.com.cn/problem/P17210)

> 给定序列 $a,b$，区间 $[l,r]$ 的代价 $w(l,r) = b_r + \sum \frac{c_i(c_i+1)}{2}$，其中 $c$ 为每种数的出现次数，求把序列划分为任意段的最小代价。
>
> $1 \le n \le 5\times 10^5$。

区间代价中的 $b_r$ 看做常量，剩下的出现数的次数的平方显然是有四边形不等式的，考虑决策单调性，因为是划分任意段，需要动态更新，贡献也不好求，考虑简化 LARSCH 算法，直接套用做法即可，复杂度 $O(n\log n)$。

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
ll n,a[N],b[N],f[N],p[N];
struct Data
{
    ll vis[N],L=1,R,ans;
    inline void add(ll x){ans+=vis[a[x]],++vis[a[x]];}
    inline void del(ll x){--vis[a[x]],ans-=vis[a[x]];}
    inline ll w(ll x,ll y)
    {
        while(L>x) add(--L);
        while(R<y) add(++R);
        while(L<x) del(L++);
        while(R>y) del(R--);
        return ans+b[y];
    }
}q1,q2;
inline void solve(ll l,ll r)
{
    if(l==r) return;ll mid=l+r>>1;
    fo(p[l-1],i,p[r]) if(f[mid]>f[i]+q1.w(i+1,mid)) f[mid]=f[i]+q1.w(i+1,mid),p[mid]=i;
    solve(l,mid);
    fo(l,i,mid) if(f[r]>f[i]+q2.w(i+1,r)) f[r]=f[i]+q2.w(i+1,r),p[r]=i;
    solve(mid+1,r);
}
bool ED;
signed main(){
    read(n);fo(1,i,n) read(a[i]);fo(1,i,n) read(b[i]);
    fo(1,i,n) f[i]=q1.w(1,i);solve(1,n);fo(1,i,n) wr(f[i]),pp;pr;
    
    cerr << "Time: " << (double)clock()/CLOCKS_PER_SEC << "s\n";
    cerr << "Memory: " << abs(&ST - &ED) / 1024.0 / 1024.0 << " MB\n";
    return 0;
}
``````

:::
