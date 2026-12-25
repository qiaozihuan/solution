打表找规律，发现一组 $(a,b)$ 合法当且仅当 $\gcd(a,b)=1\land a\not\equiv b\pmod2$。

$\begin{aligned}&\sum\limits_{a=1}^n\sum\limits_{b=1}^np(a,b)\\=&\sum\limits_{a=1}^n\sum\limits_{b=1}^n[\gcd(a,b)=1\land a\not\equiv b\pmod2]\\=&2\sum\limits_{i=0}^{\lfloor\frac{n-1}2\rfloor}\sum\limits_{j=1}^{\lfloor\frac n2\rfloor}[\gcd(2i+1,2j)=1]\\=&2\sum\limits_{i=0}^{\lfloor\frac{n-1}2\rfloor}\sum\limits_{j=1}^{\lfloor\frac n2\rfloor}\sum\limits_{d|\gcd(2i+1,2j)}\mu(d)\\=&2\sum\limits_{d=1}^n\mu(d)(\sum\limits_{i=0}^{\lfloor\frac{n-1}2\rfloor}[d|(2i+1)])(\sum\limits_{j=1}^{\lfloor\frac n2\rfloor}[d|(2j)])\end{aligned}$

我们需要对每个 $d$ 求出 $[1,n]$ 中有多少个它的奇倍数、偶倍数，由于贡献是两者个数的乘积，所以只有两者都不为零时才有意义，而偶数 $d$ 显然所有倍数都为偶数，因此可以忽略偶数 $d$。

对于一个奇数 $d$，其所有倍数可以表示为 $kd(1\le k\le\lfloor\frac nd\rfloor)$，显然若 $k$ 也为奇数则这是一个 $d$ 的奇倍数，若 $k$ 为偶数则这是一个偶倍数，因此两者个数分别为 $\lceil\frac{\lfloor\frac nd\rfloor}2\rceil,\lfloor\frac{\lfloor\frac nd\rfloor}2\rfloor$。

$\begin{aligned}=&2\sum\limits_{d=1}^n\mu(d)[2\nmid d]\lceil\frac{\lfloor\frac nd\rfloor}2\rceil\lfloor\frac{\lfloor\frac nd\rfloor}2\rfloor\\=&2(\sum\limits_{d=1}^n\mu(d)\lceil\frac{\lfloor\frac nd\rfloor}2\rceil\lfloor\frac{\lfloor\frac nd\rfloor}2\rfloor-\sum\limits_{d=1}^{\lfloor\frac n2\rfloor}\mu(2d)\lceil\frac{\lfloor\frac n{2d}\rfloor}2\rceil\lfloor\frac{\lfloor\frac n{2d}\rfloor}2\rfloor)\end{aligned}$

先考虑前一个和式怎么算，按 $\lfloor\frac nd\rfloor$ 数论分块，难点在于快速求一段区间的 $\mu$ 的和，杜教筛即可。

再考虑后一个和式，容易发现跟前一个和式的区别在于 $n\leftarrow\lfloor\frac n2\rfloor,\mu(d)\leftarrow\mu(2d)$，要是 $\mu$ 没有发生变化就是子问题了，所以我们考虑用 $\mu(d)$ 表示出 $\mu(2d)$，如果可以的话就成功递归成了子问题。

一个很无脑的想法是，因为 $2d$ 比 $d$ 多了一个质因子，所以 $\mu(2d)=-\mu(d)$。但如果 $d$ 本来就是偶数，那么就有 $\mu(2d)=0$。换句话说，我们可以先把所有 $\mu(2d)$ 当作 $-\mu(d)$，然后再减去 $d$ 为偶数的贡献。

发现没有？这样就又是同一个问题了，即所有的贡献减去偶数的贡献，我们成功递归成了子问题。

$\begin{aligned}f(n)=\begin{cases}\sum\limits_{d=1}^n\mu(d)\lceil\frac{\lfloor\frac nd\rfloor}2\rceil\lfloor\frac{\lfloor\frac nd\rfloor}2\rfloor+f(\lfloor\frac n2\rfloor)&n\ge1\\0&n=0\end{cases}\end{aligned}$

```cpp
#include <iostream>
#include <cstdio>
#include <cstring>
#define lim 20000000
using namespace std;
typedef unsigned long long ull;
int pc,pr[lim+1],mu[lim+1];
bool isp[lim+1];
void init() {
	mu[1]=1;
	for(int i=2;i<=lim;++i) {
		if(!isp[i]) mu[pr[++pc]=i]=-1;
		for(int j=1;i*pr[j]<=lim;++j) {
			isp[i*pr[j]]=true;
			if(i%pr[j]==0) break;
			mu[i*pr[j]]=-mu[i];
		}
	}
	for(int i=2;i<=lim;++i) mu[i]+=mu[i-1];
}
ull N,tn[5001];
ull calc(ull n) {
	if(n<=lim) return mu[n];
	if(tn[N/n]) return tn[N/n];
	ull res=1,l=2,r;
	while(l<=n) {
		r=n/(n/l);
		res-=(r-l+1)*calc(n/l);
		l=r+1;
	}
	return tn[N/n]=res;
}
ull dfs(ull n) {
	if(!n) return n;
	ull res=0,l=1,r;
	while(l<=n) {
		r=n/(n/l);
		ull x=n/l,y=x>>1;
		res+=(calc(r)-calc(l-1))*y*(x-y);
		l=r+1;
	}
	return res+dfs(n>>1);
}
void work() {
	scanf("%llu",&N);
	memset(tn,0,sizeof(tn));
	printf("%llu\n",dfs(N)<<1);
}
int main() {
	init();
	int _;
	scanf("%d",&_);
	while(_--) work();
	return 0;
}
```
