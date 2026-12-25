> 交互题，有一个 DAG，边从编号小的连向大的，每个点有颜色，保证每条边两端颜色不同，给定了所有点的颜色，每次可以询问一个白点集合到一个黑点有没有边，或者这个黑点到一个白点集合有没有边，现在请你求出最长路。
>
> $1 \le n \le 500$，询问不能超过 $1.5\times 10^4$ 次。

显然题目要求做两类转移，白到黑和黑到白。记 $f_i$ 表示以 $i$ 结尾的最长路

白到黑是好做的，对于一个前缀来说，我们可以把所有白点拉出来，按照 $f$ 排序后二分即可，总的只需要 $O(n\log n)$ 次。

黑到白就有点困难了，但是考虑到每个白点还是会选前缀最大的黑点转移，为了消除位置重叠的影响，我们直接分治，把 $[l,mid]$ 中的所有黑点拉出来，$[mid,r]$ 中的所有白点拉出来，每个白点只会匹配一次能匹配的 $f$ 最大的黑点，将黑点按照 $f$ 排序后，找到能走到的所有白点，更新后把白点删除即可，分治树上每个白点会有 $O(\log n)$ 次查询，所以单层需要 $O(n\log n)$ 次查询，总共需要 $O(n\log^2 n)$ 次查询，可以通过。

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
//typedef long long ll;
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
ll n,a[N],f[N],pre[N];
inline ll chkin(ll x,vector<ll> vec)
{
	if(!vec.size()) return 0;cout << "in " << x << ' ';
	string s(n,'0');for(ll i:vec) s[i-1]='1';cout <<  s << endl;
	ll r;cin >> r;return r;
}
inline ll chkout(ll x,vector<ll> vec)
{
	if(!vec.size()) return 0;cout << "out " << x << ' ';
	string s(n,'0');for(ll i:vec) s[i-1]='1';cout <<  s << endl;
	ll r;cin >> r;return r;
}
inline void cdq(ll l,ll r)
{
	if(l==r)
	{
		if(!a[l]) return ckmx(f[l],1)&&(pre[l]=0),void();
		vector<ll> vec;fo(1,i,l-1) if(!a[i]) vec.pb(i);
		sort(all(vec),[&](ll i,ll j){return f[i]>f[j];});
		if(!vec.size()||!chkin(l,vec)) return ckmx(f[l],1)&&(pre[l]=0),void();
		ll L=0,R=vec.size()-1;while(L<R)
		{
			ll mid=L+R>>1;vector<ll> _vec;
			fo(0,i,mid) _vec.pb(vec[i]);
			if(chkin(l,_vec)) R=mid;
			else L=mid+1;
		}L=vec[L],ckmx(f[l],f[L]+1)&&(pre[l]=L);return;
	}vector<ll> vec1;set<ll> vec0;ll mid=l+r>>1;cdq(l,mid);
	fo(l,i,mid) if(a[i]) vec1.pb(i);fo(mid+1,i,r) if(!a[i]) vec0.insert(i);
	sort(all(vec1),[&](ll i,ll j){return f[i]>f[j];});
	for(ll i:vec1) while(chkout(i,vector<ll>(all(vec0))))
	{
		vector<ll> vec=vector<ll>(all(vec0));
		ll L=0,R=vec.size()-1;while(L<R)
		{
			ll mid=L+R>>1;vector<ll> _vec;
			fo(0,i,mid) _vec.pb(vec[i]);
			if(chkout(i,_vec)) R=mid;
			else L=mid+1;
		}L=vec[L],ckmx(f[L],f[i]+1)&&(pre[L]=i),vec0.erase(L);
	}cdq(mid+1,r);
}
bool ED;
signed main(){
	cin>>n;fo(1,i,n) cin>>a[i];cdq(1,n);
	ll pos=max_element(f+1,f+1+n)-f;vector<ll> vec;
	while(pos) vec.pb(pos),pos=pre[pos];reverse(all(vec));
	cout << "! " << vec.size() << ' ';for(ll i:vec) cout << i << ' ';cout << endl;

    cerr << "Time: " << (double)clock()/CLOCKS_PER_SEC << "s\n";
    cerr << "Memory: " << abs(&ST - &ED) / 1024.0 / 1024.0 << " MB\n";
    return 0;
}
```

:::
