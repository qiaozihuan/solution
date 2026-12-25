下面记 $a/b=\lfloor\frac{a}{b}\rfloor$。
## 思路
先令 $x\gets \left\lfloor x\right\rfloor$。

考虑把 $(nk+x)/m$ 拆成 $((nk+x)-(nk+x)\bmod m)/m$。那么可以拆成 

$$\sum_{m=1}^M (\sum_{n=1}^N \sum_{k=0}^{m-1} (nk+x)-\sum_{n=1}^N \sum_{k=0}^{m-1}(nk+x)\bmod m)/m$$

，$\sum_{n=1}^N \sum_{k=0}^{m-1} (nk+x)/m$ 是平凡的，直接套用等差数列公式即可。接下来要求

$$\sum_{m=1}^M \sum_{n=1}^N \sum_{k=0}^{m-1}((nk+x)\bmod m)/m$$

。考虑 $nk+x\bmod m$ 的性质。固定 $m,n$，设 $g=\gcd(m,n)$，则有 $nk\bmod m$ 中每个 $tg$（$0\le t<m/g$）恰好出现 $g$ 次。令 $x\gets x\bmod g$，则有

$$\sum_{k=0}^{m-1}((nk+x)\bmod m)/m=(g\sum_{k=0}^{m/g} (kg+x))/m$$

，用等差数列求和公式算一下，可知 $x$ 贡献为 $xm$，$g$ 贡献为 $g(m-g)(m/2g)=(m-g)m/2$。除去 $m$ 后，这部分答案为 

$$x+(m-g)/2$$

。代回去，则有

$$\sum_{m=1}^M \sum_{n=1}^N \sum_{k=0}^{m-1}((nk+x)\bmod m)/m=\sum_{m=1}^M \sum_{n=1}^N x\bmod \gcd(m,n)+m/2-\gcd(m,n)/2$$

，$m/2$ 可以提出来直接处理。接下来考虑每个 $\gcd(m,n)$ 的贡献，也即求 

$$\sum_g(\sum_{m=1}^M\sum_{n=1}^N[\gcd(m,n)=g])(x\bmod g-g/2)$$

。$\sum_{m=1}^M\sum_{n=1}^N[\gcd(m,n)=g]$ 是经典的莫反，$(x\bmod g-g/2)$ 是平凡的。
## 代码
```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
const ll NN=5e5+5,mod=998244353;
bool vis[NN+5];
ll mu[NN+5],sm[NN+5],pr[NN+5],inv[NN+5],cnt;
void init() {
	mu[1]=1;
	for(ll i=2;i<=NN;i++) {
		if(!vis[i]) pr[++cnt]=i,mu[i]=-1;
		for(ll j=1;i*pr[j]<NN;j++) {
			int p=pr[j];
			vis[i*p]=1;
			if(i%p==0) break;
			mu[i*p]=-mu[i];
		}
	}
	sm[1]=1;
	for(ll i=2;i<=NN;i++) sm[i]=(sm[i-1]+mu[i])%mod;
	inv[1]=1;
	for(int i=2;i<=NN;i++) inv[i]=((mod-mod/i)*inv[mod%i])%mod;
}
ll s1(ll fst,ll n,ll lst) {
	return (((fst+lst)*n)%mod*inv[2])%mod;
}
ll N,M,X;
double x;
ll ans1,ans2,ans3;
map<pair<int,int>,int> mp;
ll s2(ll n,ll m) {
	if(mp.find({n,m})!=mp.end()) return mp[{n,m}];
	ll res=0;
	int l=1,r;
	while(l<=min(n,m)) {
		int r=min(n/(n/l),m/(m/l));
		res=(res+(((sm[r]-sm[l-1])*(n/l))%mod*(m/l))%mod)%mod;
		l=r+1;
	}
	return mp[{n,m}]=res;
}
int main() {
	init();
	cin>>N>>M>>x;
	X=x;
	for(int m=1;m<=M;m++) {
		ll nw=(((N*m)%mod)*X)%mod;
		nw=(nw+(s1(0,m,m-1)*s1(1,N,N))%mod);
		ans1=(ans1+(nw*inv[m]))%mod;
		ans2=(ans2+((N*m)%mod*inv[2])%mod)%mod;
	}
	for(int g=1;g<=min(N,M);g++) {
		ans3=(ans3+(s2(N/g,M/g)*(((X%g-g*inv[2])%mod+mod)%mod))%mod)%mod;
	}
    cout<<((ans1-ans2-ans3)%mod+mod)%mod;
}
```
