莫反模板练手题。

显然一个点 $(a,b)$ 只会对斜率为 $\frac{b}{a}=\frac{\frac{b}{\gcd(a,b)}}{\frac{a}{\gcd(a,b)}}$ 的直线贡献。

考虑枚举 $\gcd(a,b)=1$ 的点，则答案为：

$$\sum\limits_{i=1}^n\sum\limits_{j=1}^n[\gcd(i,j)=1]\lfloor\frac{n}{\max(i,j)}\rfloor^2$$

由于有个 $\max$ 很难受，考虑只枚举 $j<i$：

$$2\sum\limits_{i=1}^n\sum\limits_{j=1}^{i-1}[\gcd(i,j)=1]\lfloor\frac{n}{i}\rfloor^2+n^2$$

加 $n^2$ 是当 $i=j$ 的时候贡献为 $n^2$。

看到这个形式大家应该都很熟悉了，开始推柿子：

$$
\begin{aligned}
&2\sum\limits_{i=1}^n\sum\limits_{j=1}^{i-1}[\gcd(i,j)=1]\lfloor\frac{n}{i}\rfloor^2+n^2\\
=&2\sum\limits_{d=1}^n\mu(d)\sum\limits_{i=1}^{\lfloor\frac{n}{d}\rfloor}\sum\limits_{j=1}^{i-1}\lfloor\frac{n}{id}\rfloor^2+n^2\\
=&2\sum\limits_{d=1}^n\mu(d)\sum\limits_{i=1}^{\lfloor\frac{n}{d}\rfloor}\lfloor\frac{n}{id}\rfloor^2(i-1)+n^2\\
=&2\sum\limits_{T=1}^n\lfloor\frac{n}{T}\rfloor^2\sum\limits_{d\mid T}(d-1)\mu(d)+n^2\\
=&2\sum\limits_{T=1}^n\lfloor\frac{n}{T}\rfloor^2(\sum\limits_{d\mid T}d\mu(d)-\sum\limits_{d\mid T}\mu(d))+n^2\\
=&2\sum\limits_{T=1}^n\lfloor\frac{n}{T}\rfloor^2(\varphi(T)-\varepsilon(T))+n^2\\
=&2\sum\limits_{T=1}^n\lfloor\frac{n}{T}\rfloor^2\varphi(T)-n^2\\
\end{aligned}$$

推到这里就没法推下去了，数论分块加杜教筛即可。

代码：

```cpp
#include<bits/stdc++.h>
#define LL long long
#define mod 1000000007
using namespace std;
int T,n,m;
vector <int> prime,phi;
vector <bool> vis;
unordered_map <int,LL> s;
LL Sum(int x){
	if(x<=m) return phi[x];
	if(s[x]) return s[x];
	LL ret(1ll*(x+1)*x/2%mod);
	for(int l(2),r;l<=x;l=r+1){
		r=x/(x/l);
		ret=(ret-(r-l+1)*Sum(x/l)%mod+mod)%mod;
	}
	return s[x]=ret;
}
LL ans;
int main(){
	scanf("%d",&n);
	m=min(n,(int)(6*round(pow(n,2.0/3.0))));
	phi.resize(m+1,0);
	vis.resize(m+1,0);
	phi[1]=1;
	for(int i(2);i<=m;++i){
		if(!vis[i]){
			prime.push_back(i);
			phi[i]=i-1;
		}
		for(auto p:prime){
			if(1ll*i*p>m) break;vis[i*p]=1;
			if(i%p) phi[i*p]=phi[i]*(p-1);
			else{phi[i*p]=phi[i]*p;break;}
		}
	}
	for(int i(1);i<=m;++i) (phi[i]+=phi[i-1])%=mod;
	for(int l(1),r;l<=n;l=r+1){
		r=n/(n/l);
		ans=(ans+(Sum(r)-Sum(l-1))*(n/l)%mod*(n/l)%mod+mod)%mod;
	}
	printf("%lld\n",((ans<<1ll)%mod-1ll*n*n%mod+mod)%mod);
	return 0;
}
```
