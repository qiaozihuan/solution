简单题，但是由于不知道 unordered_map 空间常数大导致交了很多发都过不了。

首先满足条件的武器集合必定是最大公约数为 $1$。

设 $\text{GCD}(S)$ 表示**非空集合** $S$ 中所有元素的 $\gcd$，那我们就是要求：

$$
\sum\limits_{S\subseteq \{1,2,\cdots,n\}}\epsilon(\text{GCD}(S))
$$

莫反处理一下：

$$
\begin{aligned}
&\sum\limits_{S\subseteq \{1,2,\cdots,n\}}\epsilon(\text{GCD}(S))\\
=&\sum\limits_{S\subseteq \{1,2,\cdots,n\}}\sum\limits_{d\mid\text{GCD}(S)} \mu(d)\\
\end{aligned}
$$

按照每个 $\mu(d)$ 的贡献拆开算：


$$
\begin{aligned}
&\sum\limits_{S\subseteq \{1,2,\cdots,n\}}\epsilon(\text{GCD}(S))\\
=&\sum\limits_{d=1}^n \mu(d)\sum\limits_{S\subseteq\{1,2,\cdots,n\}}[\forall x\in S,d\mid x]\\
=&\sum\limits_{d=1}^n \mu(d)\sum\limits_{S\subseteq\{x\mid 1\leq x=dk\leq n,k\in \mathbb{Z}\}}1\\
=&\sum\limits_{d=1}^n \mu(d)(2^{\lfloor\frac{n}{d}\rfloor}-1)
\end{aligned}
$$

整除分块+杜教筛可以解决，时间 $O(n^{\frac{2}{3}}+\sqrt{n}\log(n))$。

当然如果想舍弃一点空间换更优的时间复杂度，可以把快速幂改成光速幂，时间 $O(n^{\frac{2}{3}})$。

代码：

```cpp
#include<bits/stdc++.h>
#define LL long long
#define mod 1000000007
using namespace std;
LL n,ans;int m,t;
vector <bool> vis;
vector <int> prime,mu;
vector <LL> P1,P2;
unordered_map <LL,LL> flg;
LL Sum(LL x){
	if(x<=m) return mu[x];
	if(flg.count(x)) return flg[x];
	LL ret(1);
	for(LL l(2),r;l<=x;l=r+1){
		r=x/(x/l);
		ret-=(r-l+1)*Sum(x/l);
	}
	return flg[x]=ret;
}
LL POW(LL x){return P1[x%t]*P2[x/t]%mod;}
int main(){
	scanf("%lld",&n);
	m=(int)pow(n,2.0/3.0);
	vis.resize(m+1,0);
	mu.resize(m+1,0);mu[1]=1;
	for(int i(2);i<=m;++i){
		if(!vis[i]) prime.push_back(i),mu[i]=-1;
		for(auto p:prime){
			if((LL)i*p>m) break;
			vis[i*p]=1;
			if(i%p) mu[i*p]=-mu[i];
			else{mu[i*p]=0;break;}
		}
	}
	for(int i(2);i<=m;++i) mu[i]+=mu[i-1];
	t=(int)(sqrt(n)*1.5);P1.resize(t+1,0);P2.resize(t+1,0);
	P1[0]=1;for(int i(1);i<=t;++i) P1[i]=(P1[i-1]<<1ll)%mod;
	P2[0]=1;for(int i(1);i<=t;++i) P2[i]=P2[i-1]*P1[t]%mod;
	for(LL l(1),r;l<=n;l=r+1){
		r=n/(n/l);
		ans=(ans+(Sum(r)-Sum(l-1))*(POW(n/l)-1)%mod)%mod;
	}
	printf("%lld\n",(ans+mod)%mod);
	return 0;
}
```

目前最优解。
