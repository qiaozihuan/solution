场上三个人会这题不会 G，三辈子都有了。

首先，由于 $\gcd(i,a_i)$ 只增不减，而 $i$ 的质因子个数有限，对每个 $i$ 的 $\gcd(i,a_i)$ 的有效更新次数不会超过 $\log i$ 次。所以每次区间乘的时候只要精准跳过不会更新的 $i$，就可以将对于 $\gcd(i,a_i)$ 的更新看成最多 $n\log$ 次单点修改。这个维护各种东西的质因子精细实现即可做到。

而这个从 $i$ 到 $i+\gcd(i,a_i)$ 问路径信息的东西看起来有种[弹飞绵羊](https://www.luogu.com.cn/problem/P3203)的内味。考虑分块，将序列分为 $\sqrt{n}$ 块，每块分别 DP 预处理从块上的每个位置开始跳对答案的贡献以及会跳到哪。单点修改的时候对于单个块暴力重新 DP 一次，查询的时候暴力跳大块。貌似做完了？

哦不，这题问的是路径上的 $a_i$ 和，那就不完全能等效为单点修改了，还有一个对 $a_i$ 的区间乘修改。那会影响到原本的分块信息，这……问题不大，考虑一起分块，每次区间乘对于两边的散块暴力更新 $a_i$，并把这俩散块在修改的时候一起 DP 重构了，而大块直接打个 tag，暴力跳查询的时候记得把遇到的大块答案乘个 tag。

$O((n\log n+q)\sqrt{n})$，其实貌似是 $\log\log$，反正常数很小。块长 $300$ 1.4s 通过。

```cpp
const ll J=1e18,N=2.5e5+7,B=300,P=998244353;
ll qp(ll x,ll y=P-2) { return y?(y&1?x:1)*qp(x*x%P,y>>1)%P:1; }
ll n,q,a[N],b[N],c[N];
ll vis[N]; vector<pll> v[N];
set<ll> s[N];
struct sgt {
	ll c[N],sum[N];
	void ini(ll n,ll *a) { for (ll i=1;i<=n;i++) c[i]=a[i],sum[i]=1; }
	void mul(ll l,ll r,ll x) {
		ll sl=(l-1)/B+1,sr=(r-1)/B+1;
		if (sl==sr) for (ll i=l;i<=r;i++) (c[i]*=x)%=P;
		else {
			for (ll i=l;i<=sl*B;i++) (c[i]*=x)%=P;
			for (ll i=r;i>(sr-1)*B;i--) (c[i]*=x)%=P;
			for (ll i=sl+1;i<sr;i++) (sum[i]*=x)%=P;
		}
	}
	ll que(ll x) { return c[x]*sum[(x-1)/B+1]%P; }
} T;
struct nod { ll fi,se,th; } dp[N];
void upd(ll o) {
	ll l=(o-1)*B+1,r=min(o*B,n);
	for (ll i=r;i>=l;i--) {
		ll x=T.c[i],y=i+b[i];
		dp[i]=y>r?(nod){i,x,1}:(nod){dp[y].fi,(dp[y].se+x)%P,dp[y].th+1};
	}
}
void mian() {
	for (ll i=2;i<N;i++) if (!vis[i]) {
		v[i].pb({i,1});
		for (ll j=i+i;j<N;j+=i) {
			vis[j]=1,v[j].pb({i,0});
			for (ll x=j;x%i==0;x/=i) v[j].back().se++;
		}
	}
	scanf("%lld%lld",&n,&q);
	for (ll i=1;i<=n;i++) {
		scanf("%lld",&a[i]),b[i]=__gcd(i,a[i]),c[i]=i/b[i];
		for (pll j:v[c[i]]) s[j.fi].insert(i);
	}
	T.ini(n,a);
	for (ll i=1;(i-1)*B+1<=n;i++) upd(i);
	for (ll opt,l,r,x;q--;) {
		scanf("%lld",&opt);
		if (opt==1) {
			scanf("%lld%lld%lld",&l,&r,&x);
			T.mul(l,r,x);
			set<ll> has;
			for (pll i:v[x]) {
				vector<ll> vv;
				for (auto it=s[i.fi].lower_bound(l);it!=s[i.fi].end()&&*it<=r;it++) {
					ll x=*it;
					for (ll j=1;j<=i.se&&c[x]%i.fi==0;j++) c[x]/=i.fi,b[x]*=i.fi;
					if (c[x]%i.fi!=0) vv.pb(x);
					has.insert((x-1)/B+1);
				}
				for (ll j:vv) s[i.fi].erase(j);
			}
			has.insert((l-1)/B+1),has.insert((r-1)/B+1);
			for (ll i:has) upd(i);
		}
		else {
			scanf("%lld",&x);
			ll ans=0;
			while (x<=n)
				(ans+=dp[x].se*T.sum[(x-1)/B+1])%=P,x=dp[x].fi,x+=b[x];
			cout<<ans<<"\n";
		}
	}
}
```
