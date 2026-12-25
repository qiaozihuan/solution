算是一道比较经典的群论了。

[题目指路](https://www.luogu.com.cn/problem/P3307)。

### 题意

求满足以下条件的本质不同序列数量：

1. 序列由 $n$ 个三元可重集构成，相邻两个三元可重集不同。

2. 每个三元可重集内元素的值域为 $[1,a]\cap\mathbb Z$，且三个元素的最大公约数为 $1$。

两个序列本质相同，当且仅当一个序列经过若干次轮换后可以得到另一个。

### 思路

本质不同环的计数，想群论。

这道题和[这个](https://www.luogu.com.cn/problem/P5233)没什么太大区别。

还是分成两个部分，三元可重集计数和环计数。

无序集合是非常麻烦的，先计数有序再去重。

直接计数满足条件的有序三元组数量，为 $\sum\limits_{i=1}^a\sum\limits_{j=1}^a\sum\limits_{k=1}^a[\gcd(i,j,k)=1]$，莫反得到 $\sum\limits_{i=1}^a\mu(i)\lfloor\dfrac a i\rfloor^3$，再乘 $\dfrac 1 6$ 去掉顺序。

这样是对的吗？不是。因为对于形如 $(a,b,b)$ 的三元组，其只被重复算了三次，即 $(i,j,j),(j,i,j),(j,j,i)$，但我们当作它重复算了六次，还要补上多除掉的 $2$。也就是说，我们还要加上 $\dfrac 1 2\sum\limits_{i=1}^a\sum\limits_{j=1}^a[\gcd(i,j)=1]=\dfrac 1 2\sum\limits_{i=1}^a\mu(i)\lfloor\dfrac a i\rfloor^2$。

同理，三个全部相同 $(1,1,1)$ 的又被少算了 $\dfrac 1 3$，因此答案还需加 $\dfrac 1 3$。

所以，一共有 $\dfrac 1 6(2+\sum\limits_{i=1}^a\mu(i)\lfloor\dfrac a i\rfloor^2(\lfloor\dfrac a i\rfloor^+3))$ 种三元可重集，记这个数为 $m$。线性筛 $\mu(1)\sim\mu(a)$，每次整除分块即可。

然后再是环的计数，简单推导一下。

设 $f(t)$ 表示在不考虑循环同构的情况下的 $t$ 个元素的答案。对于一个旋转 $i$ 位的置换，其不动点有 $f(\gcd(i,t))$ 个。根据 Burnside 引理（也可以理解成组合意义），有考虑旋转同构时的答案为 $\dfrac 1 n\sum\limits_{i=1}^nf(\gcd(i,n))$。

枚举 $\gcd$ 的值得到上式等于：$\dfrac 1 n\sum\limits_{d|n}\sum\limits_{i=1}^nf(d)[\gcd(i,n)=d]$。

变枚举 $i$ 为枚举 $\dfrac i d$,使用乘法分配律：$\dfrac 1 n\sum\limits_{d|n}f(d)\sum\limits_{i=1}^{\frac n d}[\gcd(i,\dfrac n d)=1]$。

代入 $\varphi$ 的定义，得到答案为 $\dfrac 1 n\sum\limits_{d|n}f(d)\varphi(\dfrac n d)$。

可以用[这道题的 trick](https://www.luogu.com.cn/problem/P7454)避开线性筛 $\varphi$ 枚举因数。

最后，我们需要求 $f(t)$。可以容斥，为链上相邻不同的情况减去两端相同的情况。

链上不相同的情况为 $m(m-1)^{t-1}$，因为第一个有 $m$ 种选法，后面每个都和前一个不同，只有 $m-1$ 种选法。

两端相同的情况，可以把两端看成是同一个点，为 $f(t-1)$。

故 $f(t)=m(m-1)^{t-1}-f(t-1)$。打表找规律可得 $f(t)=(m-1)^t+(-1)^t(m-1)$。

该式子在 $t=1$ 时显然。假设在 $t=i$ 时该式成立，下证在 $t=i+1$ 时也成立。

写出递推式：$f(i+1)=m(m-1)^{i}-f(i)$。

代入 $f(i)=(m-1)^i+(-1)^i(m-1)$ 得到：$f(i+1)=m(m-1)^{i}-(m-1)^i+(-1)^{i+1}(m-1)$。

乘法分配律得到：$f(i+1)=(m-1)^{i+1}+(-1)^{i+1}(m-1)$。

得证。

所以 $f(t)=(m-1)^t+(-1)^t(m-1)$。直接展开然后等比数列求和也能证。

复杂度 $O(a+T(\sqrt a+\sqrt n\log n))$，分别是线性筛 $\mu$、整除分块、枚举因数和快速幂计算 $f$。

注意可能会有 $(10^9+7)|n$ 导致没有逆元。由于 $n$ 是答案的因数，此时答案肯定也能被 $10^9+7$ 整除且不能被 $(10^9+7)^2$ 整除。我们对 $(10^9+7)^2$ 取模，最后肯定会剩下 $10^9+7$ 的倍数。让 $n$ 和这个值同时除掉 $10^9+7$，然后就可以求逆元了。

### 代码

```cpp
#include<bits/stdc++.h>
#define F(i,a,b) for(int i(a),i##i##end(b);i<=i##i##end;++i)
#define R(i,a,b) for(int i(a),i##i##end(b);i>=i##i##end;--i)
#define File(a) freopen(#a".in","r",stdin);freopen(#a".out","w",stdout)
#define ll long long
#define fir first
#define sec second
using namespace std;
const int MAXA=1e7+1;
vector<int>prime;
int mu[MAXA],v[MAXA];
inline void init(){
	mu[1]=v[1]=1;
	F(i,2,MAXA-1){
		!v[i]&&(prime.push_back(i),v[i]=i,mu[i]=-1);
		for(int j:prime){
			int k=i*j;
			if(k>=MAXA) break;
			v[k]=j;
			if(j==v[i]) break;
			else mu[k]=-mu[i];
		}
	}
	F(i,1,MAXA-1) mu[i]+=mu[i-1];
	return;
}
int a;
ll n;
vector<pair<ll,int> >fac;
int tot;
inline void factorize(ll qwq){
	fac.clear();
	tot=0;
	for(ll i(2);i*i<=qwq;++i){
		if(qwq%i) continue;
		int cnt(0);
		while(!(qwq%i)) qwq/=i,++cnt;
		fac.push_back({i,cnt});
		++tot;
	}
	if(qwq!=1) fac.push_back({qwq,1}),++tot;
	return;
}
namespace Normal{
	const int MOD=1e9+7,INV6=166666668;
	int ans,m;
	inline ll qpow(ll base,ll expo){
		ll res(1);
		base%=MOD;
		while(expo){
			(expo&1)&&(res=res*base%MOD);
			base=base*base%MOD,expo>>=1;
		}
		return res;
	}
	inline ll f(ll t){
		ll qwq=qpow(m-1,t);
		if(t&1) (qwq-=(m-1))<0&&(qwq+=MOD);
		else (qwq+=(m-1))>=MOD&&(qwq-=MOD);
		return qwq;
	}
	inline ll calc(ll t){
		return t*t%MOD*(t+3)%MOD;
	}
	void dfs(int step,ll now=1,ll phi=1){
		if(step==tot){
			ans=(ans+phi%MOD*f(n/now))%MOD;
			return;
		}
		ll p(fac[step].fir);
		dfs(step+1,now,phi);
		phi*=(p-1);
		F(i,1,fac[step].sec){
			now*=p;
			dfs(step+1,now,phi);
			phi*=p;
		}
		return;
	}
	inline void solve(){
		ans=m=0;
		for(int l(1),r;l<=a;l=r+1){
			int t=a/l;
			r=a/t;
			m=(m+(mu[r]-mu[l-1])*calc(t))%MOD;
		}
		(m=(m+2ll)*INV6%MOD)<0&&(m+=MOD);
		dfs(0);
		ans=ans*qpow(n,MOD-2)%MOD;
		cout<<ans<<"\n";
	}
}
namespace Special{
	const ll MOD=1000000014000000049,INV6=833333345000000041;
	ll ans,m;
	inline ll mul(ll x,ll y){
		return x*(__int128)y%MOD;
	}
	inline ll qpow(ll base,ll expo){
		ll res(1);
		base%=MOD;
		while(expo){
			(expo&1)&&(res=mul(res,base));
			base=mul(base,base),expo>>=1;
		}
		return res;
	}
	inline ll f(ll t){
		ll qwq=qpow(m-1,t);
		if(t&1) (qwq-=(m-1))<0&&(qwq+=MOD);
		else (qwq+=(m-1))>=MOD&&(qwq-=MOD);
		return qwq;
	}
	inline ll calc(int t){
		return mul(mul(t,t),t+3);
	}
	void dfs(int step,ll now=1,ll phi=1){
		if(step==tot){
			(ans+=mul(phi,f(n/now)))>=MOD&&(ans-=MOD);
			return;
		}
		ll p(fac[step].fir);
		dfs(step+1,now,phi);
		phi*=(p-1);
		F(i,1,fac[step].sec){
			now*=p;
			dfs(step+1,now,phi);
			phi*=p;
		}
		return;
	}
	inline void solve(){
		ans=m=0;
		for(int l(1),r;l<=a;l=r+1){
			int t=a/l;
			r=a/t;
			m=(m+mul(mu[r]-mu[l-1],calc(t)))%MOD;
		}
		(m=mul(m+2,INV6))<0&&(m+=MOD);
		dfs(0);
		ans/=Normal::MOD,n/=Normal::MOD;
		ans=ans*Normal::qpow(n,MOD-2)%Normal::MOD;
		cout<<ans<<"\n";
	}
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	init();
	int T;
	for(cin>>T;T;--T){
		cin>>n>>a;
		factorize(n);
		if(n%Normal::MOD) Normal::solve();
		else Special::solve();
	}
	return 0;
} 
```
