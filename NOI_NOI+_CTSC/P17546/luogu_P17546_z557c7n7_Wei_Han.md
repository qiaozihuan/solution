> $n$ 个物品有代价 $a_i,b_i$，可以以任意顺序选择物品，每次选择的代价是 $a_i$ 或者已经选择的 $b_i$ 之和加上当前 $b_i$，求选完所有物品的最小代价。
>
> $1 \le n \le 2\times 10^5$。

upd：感谢 @oymz 指正若干笔误。

参考了已有题解 /bx。

首先显然把所有 $b_i$ 放到前面选是最优的，并且 $b_i$ 是按照升序选的，所以我们按照 $b_i$ 从大到小排序后进行 dp。

不难设计 $f_{i,j}$ 表示前 $i$ 个位置选了 $j$ 个 $b$ 的方案，我们可以初始默认所有位置都选 $a_i$，每次选一个 $b_i$ 再撤销 $a_i$ 的贡献，即：

$$f_{i,j} \gets \min (f_{i-1,j},f_{i-1,j-1} + jb_i - a_i)$$

复杂度 $O(n^2)$。

发现这个 dp 的优化手段很有限，经过打表可以猜测这个有凸性，把第一维省略，记其差分 $d_j = f_j - f_{j-1}$，那么 $f_{j-1} + jb_i - a_i$ 更优说明：

$$d_j - jb_i > -a_i$$

而如果 $f$ 存在凸性，就有 $d_{j+1} \ge d_{j}$，但是这个还不够强，其实我们能够说明，有：

$$d_{j+1} - d_j \ge b_i$$

由于 $b_i$ 递减，不难归纳说明这个事情，那么，我就可以知道一定有 $d_j - jb_i$ 递增，二分找到第一个 $d_j - jb_i > -a_i$ 的位置 $p$，再插入 $pb_i - a_i$，给后缀所有位置 $+b_i$ 即可，可以用平衡树维护，复杂度 $O(n\log n)$。

感觉这个性质还是很难观察到，jiangly 讲了一点比较有道理的推导过程。考虑如果没有 $jb_i$ 这一项，那么就相当于 $f$ 每次和 $\{0,-a_i\}$ 这个序列做闵和，这个显然是凸的。

下面令 $a=a_i,b=b_i$。

考虑 $f'_i = \min (f_i,f_{i-1}-a)$ 的形式，我们构造 $g_i = f_i + h_i$，要求仍然有 $g'_i = \min (g_i,g_{i-1}-a)$，所以就有：

$$g'_i = \min(g_i,g_{i-1} - a) \to f'_i = \min (f_i,g_{i-1}-h_i-a) \to f'_i = \min (f_i,f_{i-1} + h_{i-1} - h_{i}-a)$$

那么我们能发现，现在只需要要求 $h_{i-1} - h_i = ib$ 即可，构造一下可以发现，这里 $h_i = -b\binom{i+1}{2}$，因为这里 $b$ 是逐渐减小的，每次 $f$ 都应该加上 $\binom{i+1}{2}$ 的若干倍，所以还是凸的。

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
#define pdi pair<ll,ll>
#define mem(aa,bb) memset(aa,bb,sizeof(aa))
#define fo(a,i,b) for(int i = (a) ; i <= (b) ; ++ i )
#define Fo(a,i,b) for(int i = (a) ; i >= (b) ; -- i )
#define pb push_back
#define reg register
#define eb emplace_back
#define bct __builtin_popcount
#define mk make_pair
#define IT iterator
#define all(x) x.begin(),x.end()
#define lbd lower_bound
#define ubd upper_bound
#define lowbit(x) (x&(-x))
#define gb(x,i) ((x>>i)&1)
#define IOS ios::sync_with_stdio(false),cin.tie(0),cout.tie(0)
//#pragma GCC optimize(2)
using namespace std;

typedef int64_t i64;
typedef uint32_t u32;
typedef uint64_t u64;
typedef __int128_t i128;
typedef __uint128_t u128;
typedef double db;

// typedef int ll;
typedef long long ll;
// typedef __int128 ll;

// #define getchar getchar_unlocked
// #define putchar putchar_unlocked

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
template <class T> inline bool ckmn(T &a,T b){return a>b?a=b,1:0;}
template <class T> inline bool ckmx(T &a,T b){return a<b?a=b,1:0;}
template <class T, class ...A> inline void read(T &x,A &...a){read(x);read(a...);}
template <class T, class ...A> inline bool ckmn(T &x,T y,A &...a){return ckmn(x,y)|ckmn(x,a...);}
template <class T, class ...A> inline bool ckmx(T &x,T y,A &...a){return ckmx(x,y)|ckmx(x,a...);}

const ll NN=1e6+5,mod=1e9+7;
ll Pre[NN],Inv[NN];
inline ll qpow(ll a,ll b){return !b?1ll:qpow(1ll*a*a%mod,b>>1ll)*((b&1ll)?a:1ll)%mod;}
inline ll C(ll n,ll m){return (n<m||n<0||m<0)?0ll:Pre[n]*Inv[m]%mod*Inv[n-m]%mod;}
inline void InitC(ll n){Pre[0]=1;fo(1,i,n) Pre[i]=Pre[i-1]*i%mod;Inv[n]=qpow(Pre[n],mod-2);Fo(n-1,i,1) Inv[i]=Inv[i+1]*(i+1)%mod;Inv[0]=1;}

const ll N=1e6+5,M=2e4+5;
ll n,root,cnt,sum;pii a[N];mt19937 rnd(chrono::steady_clock::now().time_since_epoch().count());
struct FHQTreap{ll l,r,sum,lz,siz,val;}t[N];
#define rt t[x]
#define ls t[t[x].l]
#define rs t[t[x].r]
inline void ps(ll x){rt.siz=ls.siz+rs.siz+1;}
inline void mdf(ll x,ll k){if(x) rt.sum+=k,rt.lz+=k;}
inline void pd(ll x){if(rt.lz) mdf(rt.l,rt.lz),mdf(rt.r,rt.lz),rt.lz=0;}
inline void sp(ll x,ll k,ll &u,ll &v){if(!x) return u=v=0,void();pd(x);if(ls.siz+1<=k) u=x,sp(rt.r,k-ls.siz-1,t[u].r,v);else v=x,sp(rt.l,k,u,t[v].l);ps(x);}
inline ll mrg(ll x,ll y){if(!x||!y) return x|y;pd(x),pd(y);if(t[x].val<t[y].val) return t[x].r=mrg(t[x].r,y),ps(x),x;return t[y].l=mrg(x,t[y].l),ps(y),y;}
inline ll chk(ll x,ll cnt,ll a,ll b)
{
	if(!x) return 0;pd(x);ll k=cnt+ls.siz+1;
	if(t[x].sum>k*b-a) return chk(rt.l,cnt,a,b);
	return ls.siz+1+chk(rt.r,k,a,b);
}
inline void pdall(ll x){pd(x);if(rt.l) pdall(rt.l);if(rt.r) pdall(rt.r);}
signed main(){
	read(n);fo(1,i,n) read(a[i].se),sum+=a[i].se;fo(1,i,n) read(a[i].fi);
	sort(a+1,a+1+n,greater<pii>());fo(1,i,n)
	{
		ll k=chk(root,0,a[i].se,a[i].fi),x,y;sp(root,k,x,y);
		t[++cnt]={0,0,(k+1)*a[i].fi-a[i].se,0,1,rnd()},mdf(y,a[i].fi),root=mrg(mrg(x,cnt),y);
	}pdall(root);fo(1,i,cnt) if(t[i].sum<0) sum+=t[i].sum;wr(sum),pr;
	

    return 0;
}
```

:::
