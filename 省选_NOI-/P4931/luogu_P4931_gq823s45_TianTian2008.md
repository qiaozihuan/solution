选出 $k$ 对情侣，强制钦定他们和睦，方案数 $\binom nk$。选出 $k$ 排座位，让和睦的情侣坐在这，方案数 $\binom nk$。$k$ 对和睦情侣，男女之间可以互换座位，方案数 $2^k$。$k$ 对和睦情侣，不同对之间可以随意排列座位，方案数 $k!$。剩下的 $n-k$ 对情侣要求没有任何一对和睦，不妨记方案数为 $f_{n-k}$。则答案即为 $\binom nk^22^kk!f_{n-k}$。

接下来我们只需要求出 $f$ 就行了。考虑容斥，强制钦定有 $i$ 对情侣和睦，方案数与上述同理，有 $f_n=(2n)!-\sum\limits_{i=1}^n\binom ni^22^ii!f_{n-i}$。可以直接分治 FFT 做到 $O(n\log^2n)$，但 $n\le5\times10^6$，这肯定是过不了的。

所以我们考虑求出与其相关的生成函数的封闭形式。把刚才的式子移项再合并一下有 $\sum\limits_{i=0}^n\binom ni^22^ii!f_{n-i}=(2n)!$，展开组合数再变换一下得 $\sum\limits_{i=0}^n\frac{2^i}{i!}\frac{f_{n-i}}{(n-i)!^2}=\frac{(2n)!}{n!^2}=\binom{2n}n$，显然是卷积形式，可以得出 $e^{2x}F(x)=(1-4x)^{-\frac12}$，其中 $F(x)=\sum\limits_{i=0}^\infty\frac{f_i}{i!^2}$。然后多项式求逆容易做到 $O(n\log n)$，但是由于 FFT 的大常数，这很可能也是过不了的。

那么有没有办法再优化呢？一般来说我们都是把数列写成生成函数，求出封闭形式后用多项式算法快速计算，但这里我们可以从封闭形式反推出数列的性质。具体来说，因为有 $F(x)=(1-4x)^{-\frac12}e^{-2x}$，所以 $F'(x)=\frac{8x}{1-4x}(1-4x)^{-\frac12}e^{-2x}=\frac{8x}{1-4x}F(x)$，移项得 $(1-4x)F'(x)=8xF(x)$，展开得 $(n+1)F_{n+1}-4nF_n=8F_{n-1}$，也即 $F_n=\frac{4(n-1)}{n}F_{n-1}+\frac8{n}F_{n-2}$，可以直接 $O(n)$ 递推了。

```cpp
#include <iostream>
#include <cstdio>
#define N 5000000
#define mod 998244353
using namespace std;
typedef long long ll;
ll t,n,k,pw[5000001],fac[5000001],inv[5000001],d[5000001];
ll ksm(ll x,ll y) {
	ll res=1;
	while(y) {
		if(y&1) res=res*x%mod;
		x=x*x%mod;
		y>>=1;
	}
	return res;
}
inline ll binom(ll n,ll m) {
	return fac[n]*inv[m]%mod*inv[n-m]%mod;
}
int main() {
	pw[0]=1;
	for(int i=1;i<=N;++i) pw[i]=(pw[i-1]<<1)%mod;
	fac[0]=1;
	for(int i=1;i<=N;++i) fac[i]=fac[i-1]*i%mod;
	inv[N]=ksm(fac[N],mod-2);
	for(int i=N;i>=1;--i) inv[i-1]=inv[i]*i%mod;
	d[0]=1;
	for(int i=2;i<=N;++i) d[i]=(d[i-1]*(i-1<<2)+(d[i-2]<<3))%mod*ksm(i,mod-2)%mod;
	for(int i=0;i<=N;++i) d[i]=d[i]*fac[i]%mod*fac[i]%mod; 
	scanf("%lld",&t);
	while(t--) {
		scanf("%lld%lld",&n,&k);
		printf("%lld\n",(d[n-k]*binom(n,k)%mod*binom(n,k)%mod*fac[k]%mod*pw[k]%mod+mod)%mod);
	}
	return 0;
}
```
