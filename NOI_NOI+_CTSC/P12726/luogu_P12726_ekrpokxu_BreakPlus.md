省流：看成在一个大线段树上查询信息就好了，但不用建出来，而是每次查询的时候暴力递归求。如果当前查的是整个区间的信息，可以预处理。时间复杂度 1log。

维护的信息类似最大子段和，包括最优前缀、最优后缀和最优区间。由于本题还有关于 0 的数量的限制，需要给前缀、后缀加一个 $\mathcal{O}(k)$ 的维度。

大区间最优前缀要么是左区间的最优前缀，要么是左区间的全部+右区间的前缀，不难发现这些都是容易 $\mathcal{O}(k)$ 合并的。最优后缀同理。

更新最优区间的时候，一定是左边的最优后缀（用了 $i$ 个 0）和右边的最优前缀（用了 $j$ 个 0）拼起来，限制仅有 $i+j\le k$ 且 $i+j$ 具体的值不重要，容易通过枚举 $i$ 直接 $\mathcal{O}(k)$ 得到。

代码偷懒了，写成只递归一个儿子，2log 直接冲过去。但是真的很短，不懂的可以直接看。


```cpp
// created time: 2026-11-23 15:02:32
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
typedef unsigned long long ull;
#define fi first
#define se second
#define mkp make_pair
#define pb emplace_back
#define popcnt __builtin_popcountll
const int mod = 998244353;
inline ll read(){
	ll x=0, f=1; int ch=getchar();
	while(ch<'0' || ch>'9') { if(ch=='-') f=-1; ch=getchar(); }
	while(ch>='0' && ch<='9') x=x*10+ch-'0', ch=getchar();
	return x*f;
}
inline int lg2(int x){ return 31^__builtin_clz(x); }
inline ll lg2(ll x){ return 63^__builtin_clzll(x); }
template<typename T>inline void addmod(T &x){ if(x >= mod) x -= mod; }
template<typename T>inline void chkmax(T &a,T b){ a=max(a,b); }
template<typename T>inline void chkmin(T &a,T b){ a=min(a,b); }
inline ll qpow(ll a,ll b){
	ll ans=1, base=a;
	while(b){
		if(b&1) ans=ans*base%mod;
		base=base*base%mod; b>>=1;
	}
	return ans;
}
inline ll INV(ll x){ return qpow(x, mod-2); }

ll n;
int q;

struct Info{
	vector<ll>ls,rs;
	ll len,cnt,ans;
	Info(int n=0){
		if(n){
			len=ans=1,cnt=0;
			ls=rs={1};
		}else{
			len=ans=cnt=0;
			ls=rs={0};
		}
	}
};

Info solve(int d,ll n,ll l,ll r,ll k){
	if(l>r) return Info(0);
	if(n==1) return Info(1);

	ll mid=(1ull<<d),len=((1ull<<d+1)-1);

	if(mid<l)return solve(d-1,n>>1,l-mid,r-mid,k);
	if(r<mid)return solve(d-1,n>>1,l,r,k);

	Info L,R;
	if(l==1&&r==len){
		L=R=solve(d-1,n>>1,1,mid-1,k);
	}else{
		L=solve(d-1,n>>1,l,mid-1,k);
		R=solve(d-1,n>>1,1,r-mid,k);
	}

	int lsz=L.rs.size(),rsz=R.ls.size(),o=(~n&1);
	Info W;
	W.len=1+L.len+R.len;
	W.cnt=o+L.cnt+R.cnt;
	W.ans=max(L.ans,R.ans);
	for(int i=0;i<lsz&&i+o<=k;i++)
		chkmax(W.ans,1+L.rs[i]+R.ls[min((ll)rsz-1,k-i-o)]);

	W.ls=L.ls, W.rs=R.rs;
	W.ls.resize(min(W.cnt,k)+1,0), W.rs.resize(min(W.cnt,k)+1,0);

	for(int i=0;i<lsz&&i+R.cnt+o<W.rs.size();i++)chkmax(W.rs[i+R.cnt+o],1+R.len+L.rs[i]);
	for(int i=0;i<rsz&&i+L.cnt+o<W.ls.size();i++)chkmax(W.ls[i+L.cnt+o],1+L.len+R.ls[i]);
	return W;
}
void procedure(){	
	n=read(),q=read();
	int p=lg2(n);
	while(q--){
		ll l=read(),r=read(),k=read();
		Info tmp=solve(p,n,l,r,k);
		printf("%lld\n",tmp.ans);
	}
}
int main(){
	#ifdef LOCAL
		assert(freopen("test.in","r",stdin));
		assert(freopen("test.out","w",stdout));
	#endif
	ll T=1;
	// math_init();
	while(T--) procedure();
	return 0;
}
```
