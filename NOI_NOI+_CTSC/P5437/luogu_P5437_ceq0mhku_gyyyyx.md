以前觉得很难，现在觉得很水系列。

其实答案就是所有的生成树的权值和除以生成树个数。

根据矩阵树定理可以得知 $n$ 阶完全图的生成树个数为 $n^{n-2}$。

现在思考如何求所有生成树的权值和。

考虑每条边的贡献。

容易发现每条边都是等价的，也就是随机选取一棵生成树，每条边出现在这个生成树上的概率是一样的。

那么在所有生成树中，每条边出现的次数也是一样的。

简单推一下，一条边出现的次数为：

$$\frac{(n-1)n^{n-2}}{\frac{(n-1)n}{2}}=\frac{2n^{n-2}}{n}$$

那么答案即为：

$$\frac{2n^{n-2}}{n}\cdot\frac{1}{n^{n-2}}\cdot\sum\limits_{i=2}^n\sum\limits_{j=1}^{i-1}(i+j)^k=\frac{2}{n}\sum\limits_{i=2}^n\sum\limits_{j=1}^{i-1}(i+j)^k$$

现在只需要求出后面那坨求和就行了。

根据一些不知名定理我们知道 $\sum\limits_{i=1}^ni^k$ 是一个关于 $n$ 的 $k+1$ 次多项式。

那么合理猜测一下 $\sum\limits_{i=2}^n\sum\limits_{j=1}^{i-1}(i+j)^k$ 也是一个关于 $n$ 的多项式。

此时我们只需要对于所有 $x\in\big[1,lim\big]$ 求出 $f(x)=\sum\limits_{i=2}^x\sum\limits_{j=1}^{i-1}(i+j)^k$ 的值，然后任意 $f(n)$ 就都能用拉格朗日插值线性求出了。

令 $S(x)=\sum\limits_{i=1}^xi^k$，则 $f(x)=f(x-1)+\sum\limits_{i=1}^{x-1}(x+i)^k=f(x-1)+S(2x-1)-S(x)$。

只需要快速求出 $S(x)$ 即可。

显然可以线性筛完成。

进行一些简单的尝试之后得出 $lim=k+3$，即 $\sum\limits_{i=2}^n\sum\limits_{j=1}^{i-1}(i+j)^k$ 是一个关于 $n$ 的 $k+2$ 次多项式（不会证）。

然后这题就做完了。

复杂度是线性的。

```cpp
#include<bits/stdc++.h>
#define LL long long
#define mod 998244353
using namespace std;
inline LL fpow(LL a,LL b){
	LL ret(1);
	while(b){
		if(b&1) ret=ret*a%mod;
		a=a*a%mod;b>>=1;
	}
	return ret;
}
int n,k;
vector <int> prime;
vector <bool> vis;
vector <LL> f,g,inv,q,h;
inline void Init(int lim=min(k+3,n)){
	vis.resize((lim<<1)+1,0);vis[1]=1;
	f.resize((lim<<1)+1,1);
	for(int i(2);i<=(lim<<1);++i){
		if(!vis[i]){
			prime.push_back(i);
			f[i]=fpow(i,k);
		}
		for(auto p:prime){
			if(1ll*i*p>(lim<<1)) break;
			vis[i*p]=1;f[i*p]=f[i]*f[p]%mod;
			if(!(i%p)) break;
		}
	}
	for(int i(2);i<=(lim<<1);++i){
		f[i]+=f[i-1];
		if(f[i]>=mod) f[i]-=mod;
	}
	g.resize(lim+1,0);
	for(int i(2);i<=lim;++i){
		g[i]=g[i-1]+f[(i<<1)-1];
		if(g[i]>=mod) g[i]-=mod;
		g[i]=g[i]-f[i]+mod;
		if(g[i]>=mod) g[i]-=mod;
	}
	inv.resize(lim+1,1);
	for(int i(2);i<=lim;++i) inv[i]=inv[i-1]*i%mod;
	inv[lim]=fpow(inv[lim],mod-2);
	for(int i(lim-1);i;--i) inv[i]=inv[i+1]*(i+1)%mod;
	q.resize(lim+1);h.resize(lim+2);q[0]=h[lim+1]=1;
}
inline LL Lagrange(int x,int lim=k+3){
	if(n<=lim) return g[n];
	for(int i(1);i<=lim;++i) q[i]=q[i-1]*(x-i)%mod;
	for(int i(lim);i;--i) h[i]=h[i+1]*(x-i)%mod;
	LL ret(0);
	for(int i(lim),flg(0);i;--i,flg^=1){
		LL A(q[i-1]*h[i+1]%mod);
		LL B(inv[i-1]*inv[lim-i]%mod);
		LL now(A*B%mod*g[i]%mod);
		if(flg) ret=ret-now+mod;
		else ret=ret+now;
		if(ret>=mod) ret-=mod;
	}
	return ret;
}
int main(){
	scanf("%d%d",&n,&k);
	if(n==1){return puts("0"),0;}
	Init();
	printf("%lld\n",2*fpow(n,mod-2)*Lagrange(n)%mod);
	return 0;
}
```
