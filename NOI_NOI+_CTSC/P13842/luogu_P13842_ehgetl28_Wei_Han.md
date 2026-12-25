> $n$ 个 argvchs，分别有攻击力 $a_i$ 和防御力 $b_i$，两个 argvchs 能分到一组当且仅当其中一个的 $a_i$ 小于另一个的防御力，求最大分组。
>
> $1 \le n \le 10^6$。

好题。

把每个 argv 看做区间 $[a_i,b_i]$，当 $a_i > b_i$ 时反过来。

那么，如果所有区间都 $a_i < b_i$ 时，显然我们只需要找到一个点使得最多的区间跨过他，换句话说，我们可以对每个区间区间 $+1$ 全局求 $\max$ 就是我们的答案。

然后考虑 $a_i > b_i$ 的情况，显然此时 $[b_i,a_i]$ 必须在所有 $[a_i,b_i]$ 的交集里面才可能会有 $1$ 的贡献，那么显然，我们不需要撤销某个 $[a_i,b_i]$ 来换 $[b_i,a_i]$，这样一定不优。

那么，现在的问题就变成，维护所有可以被插入一个 $[b_i,a_i]$ 的位置，对所有插入的 $[a_i,b_i]$ 左右端点 $+1$ 容易判断 $[b_i,a_i]$ 是不是在交集中，而当我们新插入一个 $[a_i,b_i]$ 时，之前的 $[b_i,a_i]$ 可能失效，于是我们只需要找到区间内所有 $[b_i,a_i]$ 左端点在区间外的 $[b_i,a_i]$ 右端点，记一个区间 $\min$ 每次重复修改即可。

但是我们怎么维护答案呢，区间覆盖是难以撤销的，还不能让复杂度多个 $\log$。考虑把 $[b_i,a_i]$ 的归到一个点上，因为此时 $[b_i,a_i]$ 没有来自 $[a_i,b_i]$ 的端点，所以这些点的信息都是相同，于是我们就变成了每次单点修改单点撤销，这个就很好做了。

直接写了三个线段树，常数还挺小的。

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

const ll N=2e6+5,M=1e5+5;
ll n,l,r,mx,a[N];set<ll> vec[N];
struct SGT2
{
    ll bit[N];
    inline void upd(ll i,ll k){for(;i<=n;i+=lowbit(i)) bit[i]+=k;}
    inline ll qry(ll i){ll ans=0;for(;i;i-=lowbit(i)) ans+=bit[i];return ans;}
    inline ll qry(ll l,ll r){return qry(r)-qry(l-1);}
}t2;
struct SGT3
{
    struct SGT{ll sum,fl,lz,mx;}tree[N<<2];
    #define rt tree[root]
    #define ls tree[root<<1]
    #define rs tree[root<<1|1]
    inline void pushup(ll root){rt.sum=max(ls.sum,rs.sum),rt.mx=max(ls.mx,rs.mx);}
    inline void mdf(ll root,ll k){rt.sum+=k,rt.lz+=k,rt.mx?rt.mx+=k:0;}
    inline void pd(ll root){if(rt.lz) mdf(root<<1,rt.lz),mdf(root<<1|1,rt.lz),rt.lz=0;}
    inline void upd(ll root,ll l,ll r,ll x,ll y){if(x<=l&&y>=r) return mdf(root,1);ll mid=l+r>>1;pd(root);if(x<=mid) upd(root<<1,l,mid,x,y);if(y>mid) upd(root<<1|1,mid+1,r,x,y);pushup(root);}
    inline void rev(ll root,ll l,ll r,ll x,ll k){if(l==r) return rt.fl+=k,rt.mx=(rt.sum+1)*rt.fl,void();ll mid=l+r>>1;pd(root);if(x<=mid) rev(root<<1,l,mid,x,k);else rev(root<<1|1,mid+1,r,x,k);pushup(root);}
    inline ll qry(ll root,ll l,ll r,ll x){if(l==r) return rt.mx;ll mid=l+r>>1;pd(root);if(x<=mid) return qry(root<<1,l,mid,x);return qry(root<<1|1,mid+1,r,x);}
}t3;
struct SGT4
{
    ll tree[N<<2];
    #define rt tree[root]
    #define ls tree[root<<1]
    #define rs tree[root<<1|1]
    inline void upd(ll root,ll l,ll r,ll x,ll k){if(l==r) return rt=k,void();ll mid=l+r>>1;if(x<=mid) upd(root<<1,l,mid,x,k);else upd(root<<1|1,mid+1,r,x,k);rt=min(ls,rs);}
    inline ll qry(ll root,ll l,ll r,ll x,ll y){if(x<=l&&y>=r) return rt;ll mid=l+r>>1,ans=n+1;if(x<=mid) ckmn(ans,qry(root<<1,l,mid,x,y));if(y>mid) ckmn(ans,qry(root<<1|1,mid+1,r,x,y));return ans;}
}t4;
bool ED;
signed main(){
    read(n,n),n<<=1,fill(t4.tree+1,t4.tree+n*4+1,n+1);fo(1,i,n>>1)
    {
        read(l,r);
        if(l<r)
        {
            t3.upd(1,1,n,l,r),t2.upd(l,1),t2.upd(r,1);
            ll pos;while((pos=t4.qry(1,1,n,l,r))<=l) 
                vec[a[pos]].erase(pos),!vec[a[pos]].size()?t3.rev(1,1,n,a[pos],-1),
                t4.upd(1,1,n,a[pos],n+1):t4.upd(1,1,n,a[pos],*vec[a[pos]].begin());
            ckmx(mx,t3.tree[1].mx,t3.tree[1].sum);
        }
        else if(!t2.qry(r,l)) swap(l,r),!vec[r].size()?t3.rev(1,1,n,r,1),1:1,a[l]=r,vec[r].insert(l),t4.upd(1,1,n,r,l),ckmx(mx,t3.tree[1].mx);
        wr(mx),pr;
    }
    
    cerr << "Time: " << (double)clock()/CLOCKS_PER_SEC << "s\n";
    cerr << "Memory: " << abs(&ST - &ED) / 1024.0 / 1024.0 << " MB\n";
    return 0;
}
```

:::
