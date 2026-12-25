题解区好像没有纯组合数的？

每行每列是比较独立的，可以随便调换顺序，这启发我们直接用组合数应该就能数。

由题，每行每列最多两个帐篷，且行列不能共用帐篷，那帐篷就有三种状态：水平相对，竖直相对和孤点（即本行本列都只有这一个帐篷）。

**先在相对的两个帐篷中选择一个，考虑这个帐篷所对应的另一个帐篷的位置有几种方案。**

这样每行每列最多只有一个，方便考虑。

设**去掉相对的两个帐篷中的其中一个后**共有 $p$ 个帐篷，其中有 $x$ 个欲水平相对，$y$ 个欲竖直相对，剩下 $p-x-y$ 个是孤点。

下面的每个式子都要乘起来。

在 $p$ 个中选出 $x$ 个，再选出 $y$ 个：

$$\dbinom{p}{x}\dbinom{p-x}{y}$$

考虑与水平帐篷相对的那一个帐篷的位置，在剩下的 $m-p$ 列中选 $x$ 列，竖直帐篷同理，也算在这里：

$$\dfrac{(m-p)!}{(m-p-x)!}\times \dfrac{(n-p)!}{(n-p-y)!}$$

每个孤点有 $4$ 种方向可以选：

$$4^{p-x-y}$$

相乘，拆开组合数再重新整理得到：

$$\dfrac{p!\times 4^{p-x-y}}{(p-x-y)!}\dbinom{m-p}{x}\dbinom{n-p}{y}$$

发现后面那个组合数可以范德蒙德卷积，设 $k=x+y$，可化为：

$$\dfrac{p!\times 4^{p-k}}{(p-k)!}\dbinom{m+n-2p}{k}$$

这下就消掉了 $x,y$。

**再考虑选取出上文提到的这些帐篷的方案数。**

限制就是每行每列至多有一个帐篷。看选取的帐篷在哪些行哪些列，并枚举排列的顺序，方案数：

$$\dbinom{n}{p}\dbinom{m}{p}p!$$

还没完。因为我们在每一对中选取了一个进行计算，但并没有确定是选的哪一个，所以每一种**最终放置**帐篷的方案都会在 $2^k$ 种**选取**帐篷的方案中被算到，也就是被计算了 $2^k$ 次，所以最后还要除以 $2^k$。

整理得最终方案数：

$$n!m!\sum\limits_{p=1}^{\min(n,m)}\sum\limits_{k=0}^{p}\dfrac{\dbinom{n+m-2p}{k}2^{2p-3k}}{(p-k)!(n-p)!(m-p)!}$$

不合法的组合数取 $0$。

**code**

```cpp
#include<bits/stdc++.h>
#define int long long
#define add(x,y) (((x+=y)>=mod)&&(x-=mod))
using namespace std;
const int N=6005,mod=1e9+7;
int n,m,s,fac[N],ifac[N],mi[N],imi[N],ans;
int ksm(int x,int y=mod-2){
	int cnt=1;
	while(y){
		if(y&1) cnt=cnt*x%mod;
		x=x*x%mod; y>>=1;
	}
	return cnt;
}
int C(int n,int m){
	if(n<m) return 0;
	return fac[n]*ifac[m]%mod*ifac[n-m]%mod;
}
signed main(){
	scanf("%lld%lld",&n,&m); s=n+m;
	fac[0]=1; for(int i=1;i<=s;i++) fac[i]=fac[i-1]*i%mod;
	ifac[s]=ksm(fac[s]);
	for(int i=s-1;~i;i--) ifac[i]=ifac[i+1]*(i+1)%mod;
	mi[0]=1; for(int i=1;i<=s;i++) mi[i]=mi[i-1]*2%mod;
	imi[s]=ksm(mi[s]);
	for(int i=s-1;~i;i--) imi[i]=imi[i+1]*2%mod;
	for(int p=1;p<=min(n,m);p++)
		for(int k=0;k<=p;k++)
			add(ans,C(n+m-2*p,k)*mi[2*(p-k)]%mod*imi[k]%mod
					*ifac[p-k]%mod*ifac[n-p]%mod*ifac[m-p]%mod);
	printf("%lld",ans*fac[n]%mod*fac[m]%mod);
	return 0;
}

```
