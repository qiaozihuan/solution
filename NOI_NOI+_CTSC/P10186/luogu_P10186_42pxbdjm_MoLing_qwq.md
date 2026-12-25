# P10186 [YDOI R1] Lattice

显然斜率 $k$ 是有理数时才能对答案有贡献。设 $k=\dfrac{p}{q}$，且 $\gcd(p,q)=1$，$p,q\le n$，那么 $y=kx$ 经过 $\min\{\lfloor\dfrac{n}{p}\rfloor,\lfloor\dfrac{n}{q}\rfloor\}$ 个整点，贡献为 $(\min\{\lfloor\dfrac{n}{p}\rfloor,\lfloor\dfrac{n}{q}\rfloor\})^2$。

### 情况一：$p=q$

由 $\gcd(p,q)=1$，故 $p=q=1$，贡献为 $n^2$。

### 情况二：$p>q$

$y=kx$ 的贡献为 $\lfloor\dfrac{n}{p}\rfloor^2$。

故所有这种直线的贡献为

$$
\begin{aligned}
\sum_{p=1}^{n}\sum_{q=1}^{p-1}[\gcd(p,q)=1]\lfloor\dfrac{n}{p}\rfloor^2 = \sum_{p=1}^{n}\lfloor\dfrac{n}{p}\rfloor^2\varphi(p)
\end{aligned}
$$

考虑整除分块，设 $l\le p\le r$ 时均有 $\lfloor\dfrac{n}{p}\rfloor=d$。这一块的和为 $\sum_{p=l}^{r}d^2\varphi(p)$，用杜教筛计算 $\varphi(p)$ 的前缀和。

### 情况三：$p<q$

与情况二相同，$p$ 和 $q$ 是对称的。

## AC code

```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define N 3000009ll
#define MX 3000000ll
#define mod 1000000007
#define ump unordered_map
ump<ll,ll> Sphi;
ll n,sphi[N],ans;
int phi[N],prime[N],cnt;
bool p[N];
void sieve(int n){
	cnt=0;phi[1]=1;
	for(int i=2;i<=n;++i)p[i]=1;
	for(int i=2;i<=n;++i){
		if(p[i])prime[++cnt]=i,phi[i]=i-1;
		for(ll j=1;j<=cnt&&i*prime[j]<=n;++j){
			p[i*prime[j]]=0;
			if(i%prime[j]==0){
				phi[i*prime[j]]=phi[i]*prime[j];
				break;
			}
			phi[i*prime[j]]=phi[i]*(prime[j]-1);
		}
	}
	for(int i=1;i<=n;++i)sphi[i]=sphi[i-1]+phi[i];
}
ll getphisum(ll n){
	if(n<=MX)return sphi[n];
	if(Sphi[n])return Sphi[n];
	ll res=n*(n+1)/2;
	for(ll l=2,r;l<=n;l=r+1)r=n/(n/l),res-=(r-l+1)*getphisum(n/l);
	return Sphi[n]=res;
}
int main(){
	sieve(MX);
	scanf("%lld",&n);
	for(ll l=2,r;l<=n;l=r+1)
		r=n/(n/l),ans=(ans+(n/l)*(n/l)*(getphisum(r)-getphisum(l-1)))%mod;
	ans=((ans*2+n*n)%mod+mod)%mod;
	printf("%lld\n",ans);
	return 0;
}
```
