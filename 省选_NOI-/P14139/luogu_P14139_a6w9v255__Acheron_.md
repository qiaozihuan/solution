好玩的题，点赞。

## 思路

考虑 $\lfloor x\rfloor=\sum\limits_{i=1}^{\infty}[i\le x]$。

于是推式子：

$$
\begin{aligned}
\sum\limits_{x=1}^n\lfloor\dfrac{x^2}{n}\rfloor+\lfloor\sqrt{nx}\rfloor&=\sum\limits_{x=1}^n\sum_{i=1}^n[i\le \dfrac{x^2}{n}]+[i\le\sqrt{nx}]\\
&=\sum_{i=1}^n\sum_{x=1}^n[ni\le x^2]+\sum_{i=1}^n\sum_{x=1}^n[\dfrac{i^2}{n}\le x]\\
&=\sum_{i=1}^n\sum_{x=1}^n1-[ni> x^2]+\sum_{i=1}^n\sum_{x=1}^n1-[\dfrac{i^2}{n}>x]\\
&=2n^2-\sum_{i=1}^n\sum_{x=1}^n[ni> x^2]-\sum_{i=1}^n\sum_{x=1}^n[\dfrac{i^2}{n}>x]\\
&=2n^2-\sum_{i=1}^n\sum_{x=1}^n[ni\ge x^2]-[ni=x^2]-\sum_{i=1}^n\sum_{x=1}^n[\dfrac{i^2}{n}\ge x]-[\dfrac{i^2}{n}=x]\\
&=2n^2-\sum_{i=1}^n\lfloor\sqrt{ni}\rfloor+\lfloor\dfrac{i^2}{n}\rfloor-\left(\sum_{x=1}^n[ni=x^2]+[\dfrac{i^2}{n}=x]\right)\\
\end{aligned}
$$

扔过去变成：

$$
\sum_{x=1}^n\lfloor\dfrac{x^2}{n}\rfloor+\lfloor\sqrt{nx}\rfloor=n^2-\dfrac{\sum\limits_{i=1}^n\sum\limits_{x=1}^n[ni=x^2]+[\dfrac{i^2}{n}=x]}{2}
$$

注意到 $\sum\limits_{i=1}^n\sum\limits_{x=1}^n[\dfrac{i^2}{n}=x]=\sum\limits_{i=1}^n\sum\limits_{x=1}^n[nx=i^2]=\sum\limits_{x=1}^n[ni=x^2]$。

扔过去变成：

$$
\sum_{x=1}^n\lfloor\dfrac{x^2}{n}\rfloor+\lfloor\sqrt{nx}\rfloor=n^2+\sum_{i=1}^n\sum_{x=1}^n[ni=x^2]
$$

考虑后面那一坨，即算有几个 $i$ 使得 $ni$ 是完全平方数。

把 $n$ 因式分解为 $\prod p_j^{a_j}$，$i$ 分解为 $\prod p_j^{b_j}$，不难发现 $a_j\equiv b_j\pmod 2$。

那么令 $b_j=(a_j\bmod 2)+2k_j$，令 $x=\prod p_j^{a_j\bmod 2},y=\prod p_j^{k_j}$，那么 $i=xy^2$。其中 $x$ 是个固定的数，而 $y$ 是使得 $xy^2\le n$ 的任意正整数。因此答案就是 $n^2+\sqrt{\dfrac{n}{x}}$。

所以考虑算出 $\sqrt{\dfrac{n}{x}}$。因式分解后，不难发现即为 $\prod p_j^{\lfloor\frac{a_j}{2}\rfloor}$。

然后就可以 Phollard Rho 暴力做了。复杂度 $O(Tn^{\frac{1}{4}})$。

但是没必要。

考虑若分解后 $p_j^{a_j}$ 有贡献，有 $a_j>1$，所以 $p_j\le \sqrt n$。然而 $O(Tn^{\frac{1}{2}})$ 还是太慢了。

考虑只枚举 $p_j\le n^{\frac{1}{3}}$，然后 $n$ 暴力除掉。

操作完成后，$n$ 中只存在 $>n^{\frac{1}{3}}$ 的质因数。

此时若 $n$ 是完全平方数，则统计这个质数的贡献，否则其一定不存在是完全平方数的因数，因为若其存在 $n=pq^2$，则 $p,q>n^{\frac{1}{3}},pq^2>n$，矛盾。

然后就有 $O(T\dfrac{n^{\frac{1}{3}}}{\log n})$ 的复杂度。

## code

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=1e6+5;
const int mod=1e9+7;
int t,n,x,hlp,cnt,ans,num,prime[N];
bool isp[N];
void init(int n){
	for(int i=2;i<=n;i++){
		if(!isp[i]) prime[++cnt]=i;
		for(int j=1;j<=cnt&&i*prime[j]<=n;j++){
			isp[i*prime[j]]=1;
			if(i%prime[j]==0) break;
		}
	}
}
signed main(){
	scanf("%lld",&t);
	init(1000000);
	while(t--){
		scanf("%lld",&n);
		hlp=n;
		ans=1;
		for(int i=1;i<=cnt;i++){
			num=0;
			while(n%prime[i]==0) n/=prime[i],num++;
			num/=2;
			while(num--) ans*=prime[i];
		}
		x=sqrt(n);
		if(x*x==n) ans*=x;
		printf("%lld\n",((hlp%mod)*(hlp%mod)%mod+ans%mod)%mod);
	}
	return 0;
}
```
