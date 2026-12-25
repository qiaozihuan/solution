题意：求 $\sum_{i=1}^{n!}[(i,m!)=1]$。

因为 $n!$ 是 $m!$ 的倍数，所以答案拆开变成 $\sum_{i=0}^{\frac{n!}{m!}-1}\sum_{j=i*m!+1}^{(i+1)*m!-1}[(j,m!)=1]$。

又因为有 $(a,b)=(a-b,b)$，于是答案就可以变成 $\sum_{i=0}^{\frac{n!}{m!}-1}\sum_{j=1}^{m!-1}[(j,m!)=1]$ 也就是 $\frac{n!\varphi(m!)}{m!}$。

然后把 $\varphi(m!)$ 拆开变成 $m!\Pi_{p\in primes,p\le m!}\frac{p-1}{p}$，然后可以发现 $m!$ 中的质数一定不大于 $m$，这样答案就变成 $n!\Pi_{p\in primes,p\le m!}\frac{p-1}{p}$。

注意这里有个细节，如果 $p$ 取到 $r$ 时是没有逆元的，所以要和 $n!$ 中的 $r$ 消掉后再计算。

:::info[code]
```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N=1e7+5;
int mod;
inline int fpow(ll a,int b){
	ll res=1;
	while(b){
		if(b&1)res=res*a%mod;
		a=a*a%mod;
		b>>=1;
	}
	return res;
}
int jc[N];
int sm[N],ny[N];
bitset<N>vis;
signed main(){
	int T,n=10000000,m;
	cin>>T>>mod;
	ll i,j;
	jc[0]=sm[1]=ny[1]=1;
	for(i=1;i<=n;i++){
		jc[i]=1ll*jc[i-1]*i%mod;
		if(i==mod)jc[i]=jc[i-1];
	}
	for(i=2;i<=n;i++){
		sm[i]=sm[i-1];ny[i]=ny[i-1];
		if(vis[i])continue;
		sm[i]=1ll*sm[i]*(i-1)%mod;
		if(i!=mod){
			ny[i]=1ll*ny[i]*fpow(i,mod-2)%mod;
		}
		for(j=i*i;j<=n;j+=i){
			vis[j]=1;
		}
	}
	while(T--){
		cin>>n>>m;
		if(n>=mod && m<mod){
			cout<<0<<"\n";
		}
		else{
//			cout<<jc[n]<<" "<<ny[m]<<" "<<sm[m]<<"xxx\n";
			cout<<1ll*jc[n]*ny[m]%mod*sm[m]%mod<<"\n";
		}
	}
	return 0;
}
```
::::
