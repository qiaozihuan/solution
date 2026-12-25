看起来很奇怪，先一个 DP：$dp_{i,j}$ 表示处理完前 $i$ 位，第 $i$ 位被 $j$ 个操作区间覆盖时的答案。容易写出转移 $dp_{i,j}=\max(\max\limits_{k<j}\{dp_{i-1,k}-(j-k)m\},\max\limits_{k\ge j}\{dp_{i-1,k}\})+[a_i\le j]\cdot b_i$。表示新加几个左端点为 $i$ 的操作区间或者定下若干个操作区间的右端点为 $i-1$。

$\max$ 里两个东西，后面那个直接后缀 $\max$，前面那个写成 $\max\limits_{k<j}\{dp_{i-1,k}+km\}-jm$，就是前缀 $\max$，于是可以 $O(na_i)$。

再考虑分析题目操作性质。你考虑你到底为什么使 $j$ 变化。让 $j$ 变大的目的只能是后面有个更大的 $a_i$ 要取到，我们想取到它对应的 $b_i$；让 $j$ 变小只能是后面有个不够大的 $a_i$ 要避开，我们不想吃到它的 $b_i$。

而很明显，在导致我们想要变化的某一个 $a_i$ 到来之前，我们完全没有必要动这个 $j$，晚一点动不香？所以我们在每一位只用考虑下一个 $b_i$ 是否需要取到/避开就可以了。而这时你只有三种选择是可能优的：

+ 令 $j$ 不变。
+ 令某个 $<a_i$ 的 $j\gets a_i$。
+ 令某个 $\ge a_i$ 的 $j\gets a_i-1$。

那么这时你对每个 $i$ 只用特殊更新 $dp_{i,a_i}$ 和 $dp_{i,a_i-1}$ 的值。可以两棵线段树分别维护 $\max\{dp_{i,k}+km\}$ 和 $\max dp_{i,k}$ 优化。第一种转移就是直接保持不变，后两种是单点更新成区间 $\max$。每跑完一位就对所有 $\ge a_i$ 的 $j$ 加 $b_i$。离散化一下有效状态，$O(n\log n)$ 完事了。

```cpp
const ll J=1e18,N=5e5+7;
ll lsh[N*2],hsl;
ll n,m,a[N],b[N];
struct sgt {
	ll t[N<<3],tg[N<<3];
	void clr(ll p=1,ll l=0,ll r=hsl) {
		t[p]=-J,tg[p]=0;
		if (l==r) return;
		ll mid=l+r>>1; clr(p<<1,l,mid),clr(p<<1|1,mid+1,r);
	}
	void pdn(ll p) {
		if (tg[p])
			t[p<<1]+=tg[p],tg[p<<1]+=tg[p],
			t[p<<1|1]+=tg[p],tg[p<<1|1]+=tg[p],tg[p]=0;
	}
	void pup(ll p) { t[p]=max(t[p<<1],t[p<<1|1]); }
	void add(ll x,ll y,ll z,ll p=1,ll l=0,ll r=hsl) {
		if (x<=l&&r<=y) return t[p]+=z,tg[p]+=z,void();
		ll mid=l+r>>1; pdn(p);
		if (x<=mid) add(x,y,z,p<<1,l,mid);
		if (y>mid) add(x,y,z,p<<1|1,mid+1,r);
		pup(p);
	}
	void chn(ll x,ll z,ll p=1,ll l=0,ll r=hsl) {
		if (l==r) return t[p]=max(t[p],z),void();
		ll mid=l+r>>1; pdn(p);
		if (x<=mid) chn(x,z,p<<1,l,mid);
		else chn(x,z,p<<1|1,mid+1,r);
		pup(p);
	}
	ll que(ll x,ll y,ll p=1,ll l=0,ll r=hsl) {
		if (x<=l&&r<=y) return t[p];
		ll mid=l+r>>1,ret=-J; pdn(p);
		if (x<=mid) ret=que(x,y,p<<1,l,mid);
		if (y>mid) ret=max(ret,que(x,y,p<<1|1,mid+1,r));
		return ret;
	}
} T1,T2;
void mian() {
	scanf("%lld%lld",&n,&m),hsl=0;
	for (ll i=1;i<=n;i++) scanf("%lld%lld",&a[i],&b[i]),lsh[++hsl]=a[i],lsh[++hsl]=a[i]-1;
	sort(lsh+1,lsh+hsl+1),hsl=unique(lsh+1,lsh+hsl+1)-1-lsh;
	T1.clr(),T2.clr();
	T1.chn(0,0),T2.chn(0,0);
	for (ll i=1;i<=n;i++) {
		ll p=lower_bound(lsh+1,lsh+hsl+1,a[i])-lsh;
		ll w0=T1.que(0,p-1)-lsh[p]*m,w1=T2.que(p,hsl);
		T1.chn(p-1,w1+lsh[p-1]*m),T2.chn(p-1,w1);
		T1.chn(p,w0+lsh[p]*m),T2.chn(p,w0);
		T1.add(p,hsl,b[i]),T2.add(p,hsl,b[i]);
	}
	cout<<T2.que(0,hsl)<<"\n";
}
```

花三分钟就想到了 WC T3 的正解还是挺意外的，只能说目前我遇到过的这种有效更新状态 trick 题确实都对我电波，之前有一个 [P11325](https://www.luogu.com.cn/article/s95n243e)。可惜 CSP 炸了没法去现场白嫖牌子，明年加油。
