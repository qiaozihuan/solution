记太多板子很麻烦，而多项式exp用的比较多（？），所以介绍一种用exp做开根的方法。

开根的本质是 $\frac12$ 次方，类比多项式次幂的方法，即 $F(x)^\frac12=\exp(\frac12\ln F(x))$，其中 $\frac12$ 在模 $p=998244353$ 意义下取 $499122177$ 即可。

你可能会说为什么 $\frac12$ 对 $p$ 取模是对的，按照费马小定理不应该是对 $p-1$ 取模才对吗？然而事实上，$F(x)^k=\exp(k\ln F(x))$ 这个恒等式成立与否跟取不取模没有关系，所以这里不适用费马小定理。

这样我们就只需要用exp板子就可以做开根了，省下了一个板子~

```cpp
#include <iostream>
#include <cstdio>
#include <cstring>
#define mod 998244353
using namespace std;
typedef long long ll;
ll n,k,fac[1000001],inv[1000001],rev[1000001],tmp1[1000001],tmp2[1000001],tmp3[1000001],tmp4[1000001],f[1000001],g[1000001];
ll ksm(ll x,ll y) {
	ll res=1;
	while(y) {
		if(y&1) res=res*x%mod;
		x=x*x%mod;
		y>>=1; 
	}
	return res;
}
void init(ll n) {
	fac[0]=1;
	for(int i=1;i<=n;++i) fac[i]=fac[i-1]*i%mod;
	inv[n]=ksm(fac[n],mod-2);
	for(int i=n;i>=1;--i) inv[i-1]=inv[i]*i%mod;
}
ll getlen(ll n) {
	ll res=1;
	while(res<n) res<<=1;
	return res;
}
void ntt(ll n,ll *f,ll p) {
	for(int i=0;i<n;++i) rev[i]=(rev[i>>1]>>1)|((i&1)?(n>>1):0);
	for(int i=0;i<n;++i)
		if(i<rev[i]) swap(f[i],f[rev[i]]);
	for(int mid=1;mid<n;mid<<=1) {
		ll len=mid<<1,omg=ksm(p,(mod-1)/len);
		for(int i=0;i<n;i+=len) {
			ll cur=1;
			for(int j=0;j<mid;++j) {
				ll f1=f[i+j],f2=cur*f[i+j+mid]%mod;
				f[i+j]=(f1+f2)%mod;
				f[i+j+mid]=(f1-f2)%mod;
				cur=cur*omg%mod;
			}
		}
	}
}
void pinv(ll n,ll *f,ll *res) {
	res[0]=ksm(f[0],mod-2);
	ll m=getlen(n);
	for(int mid=1;mid<m;mid<<=1) {
		ll len=mid<<1,len2=len<<1;
		for(int i=mid;i<len;++i) res[i]=0;
		for(int i=0;i<len;++i) {
			tmp1[i]=f[i];
			tmp2[i]=res[i];
		}
		for(int i=len;i<len2;++i) tmp1[i]=tmp2[i]=0;
		ntt(len2,tmp1,3);
		ntt(len2,tmp2,3);
		for(int i=0;i<len2;++i) tmp1[i]=tmp1[i]*tmp2[i]%mod*tmp2[i]%mod;
		ntt(len2,tmp1,332748118);
		ll div=ksm(len2,mod-2);
		for(int i=0;i<len;++i) res[i]=((res[i]<<1)-tmp1[i]*div)%mod;
	}
}
void pdao(ll n,ll *f,ll *res) {
	for(int i=1;i<n;++i) res[i-1]=f[i]*i%mod;
	res[n-1]=0;
}
void pitg(ll n,ll *f,ll *res) {
	for(int i=1;i<n;++i) res[i]=f[i-1]*inv[i]%mod*fac[i-1]%mod;
	res[0]=0;
}
void pln(ll n,ll *f,ll *res) {
	pinv(n,f,tmp3);
	pdao(n,f,tmp1);
	ll m=getlen(n<<1);
	for(int i=n;i<m;++i) tmp1[i]=tmp3[i]=0;
	ntt(m,tmp1,3);
	ntt(m,tmp3,3);
	for(int i=0;i<m;++i) tmp1[i]=tmp1[i]*tmp3[i]%mod;
	ntt(m,tmp1,332748118);
	ll div=ksm(m,mod-2);
	for(int i=0;i<n;++i) tmp1[i]=tmp1[i]*div%mod;
	pitg(n,tmp1,res);
}
void pexp(ll n,ll *f,ll *res) {
	res[0]=1;
	ll m=getlen(n);
	for(int mid=1;mid<m;mid<<=1) {
		ll len=mid<<1,len2=len<<1;
		for(int i=mid;i<len;++i) res[i]=0;
		pln(len,res,tmp4);
		for(int i=0;i<len;++i) tmp4[i]=(f[i]-tmp4[i])%mod;
		++tmp4[0];
		for(int i=len;i<len2;++i) tmp4[i]=0;
		ntt(len2,tmp4,3);
		for(int i=0;i<mid;++i) tmp1[i]=res[i];
		for(int i=mid;i<len2;++i) tmp1[i]=0;
		ntt(len2,tmp1,3);
		for(int i=0;i<len2;++i) tmp1[i]=tmp1[i]*tmp4[i]%mod;
		ntt(len2,tmp1,332748118);
		ll div=ksm(len2,mod-2);
		for(int i=0;i<len;++i) res[i]=tmp1[i]*div%mod;
	}
}
int main() {
	init(1000000);
	scanf("%lld",&n);
	for(int i=0;i<n;++i) scanf("%lld",&f[i]);
	pln(n,f,g);
	for(int i=0;i<n;++i) g[i]=g[i]*499122177%mod;
	pexp(n,g,f);
	for(int i=0;i<n;++i) printf("%lld ",(f[i]+mod)%mod);
	return 0;
}
```
