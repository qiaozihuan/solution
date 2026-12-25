类似于其他的题解，可以推出：

$$ANS=\sum\limits_{k=1}^nk\prod\limits_{i=1}^k\prod\limits_{d\mid i}f_d^{\mu(\frac{i}{d})}$$

其中 $f_d$ 是已知的数列。

接下来考虑怎么快速求这个柿子：

令 $g_i=\prod\limits_{d\mid i}f_d^{\mu(\frac{i}{d})}$，则 $ANS=\sum\limits_{k=1}^nk\prod\limits_{i=1}^k g_i$，可以通过求 $g_i$ 的前缀积 $O(n)$ 求出。

接下来问题转化为如何求 $g_i$：

$$g_i=\prod\limits_{d\mid i}f_d^{\mu(\frac{i}{d})}$$

考虑一个 $f_i$ 是如何为 $g_j$ 贡献：

对任意 $\prod p_i$ 满足 $p_i$ 都是质数且互不相同，那么 $f_i$ 可以贡献到 $g_{(i\prod p_i)}$。

于是考虑高维前缀和：

最开始 $g_i=f_i$。

对每个质数 $p$ 考虑，倒着将 $g_i^{-1}$ 乘到 $g_{i\cdot p}$ 上。

这里逆元可以同时维护出来，最开始的逆元可以用离线 $O(n)$ 逆元预处理。

因为只对质数的倍数考虑，故单次查询总复杂度为 $O(n\log\log n)$。

code：

```cpp
#include<bits/stdc++.h>
using namespace std;
int n,pr[1000010],cnt,p,f[1000010],finv[1000010],qzinv[1000010];
bitset<1000010>vis;
#define ll long long
#define lll __int128
lll P;
int M(int x){return x>=p?x-p:x;}
ll D(ll x){return x*P>>62;}
int M1(ll x){return x-D(x)*p;}
ll qp(ll a,ll b,ll r=1){for(;b;a=M1(a*a),b>>=1)if(b&1)r=M1(r*a);return r;}
int main(){
	int T;cin>>T,f[1]=finv[1]=1;
	for(int i=2;i<=1e6;++i){
		if(!vis[i])pr[++cnt]=i;
		for(int j=1;j<=cnt&&i*pr[j]<=1e6;++j){
			vis[i*pr[j]]=1;
			if(!(i%pr[j]))break;
		}
	}
	while(T--){
		cin>>n>>p,P=(lll(1)<<62)/p+1;
		for(int i=2;i<=n;++i)f[i]=M(f[i-2]+M(f[i-1]<<1)),finv[i]=M1(1ll*finv[i-1]*f[i]);
		qzinv[n]=qp(finv[n],p-2);
		for(int i=n-1;i>=1;--i)qzinv[i]=M1(1ll*qzinv[i+1]*f[i+1]),finv[i+1]=M1(1ll*finv[i]*qzinv[i+1]);
		for(int i=1;i<=cnt&&pr[i]<=n;++i){
			const int P=pr[i];
			for(int j=n/P;j>=1;--j)f[j*P]=M1(1ll*f[j*P]*finv[j]),finv[j*P]=M1(1ll*finv[j*P]*f[j]);
		}
		ll r=0,p=1;
		for(int i=1;i<=n;++i)p=M1(p*f[i]),r=M(r+M1(1ll*i*p));
		cout<<r<<'\n';
	}
	return 0;
}
```

~~闲话：即使努力卡常还是被最优解匿名用户薄纱，强如怪物，不可战胜。~~
