考虑求的答案就是每一种合法序列的生成方案数的和，考虑每一种合法序列有多少种生成方式，其实就是 $\frac{m!}{\prod_{i=1}^{n}a_i!}$。

那么依次从 $1$ 到 $n$ 考察每个位置的取值，构造二元生成函数 $g(x,y)=\sum_{i=0}^{\infty}\frac{x^iy^{i\bmod 2}}{i!}$，于是得到答案为 $m!\times[x^my^k]G(x,y)$，其中 $G(x,y)=(g(x,y))^n$。

考虑 $g(x,y)=y\displaystyle\sum_{i\text{\ is\ odd}}\frac{x^i}{i!}+\displaystyle\sum_{i\text{\ is\ even}}\frac{x^i}{i!}$，由于 $\sum_{i=0}^{\infty}\frac{x^i}{i!}=e^x,\sum_{i=0}^{\infty}\frac{(-1)^ix^i}{i!}=e^{-x}$，变为 $g(x,y)=y\frac{e^x-e^{-x}}{2}+\frac{e^x+e^{-x}}{2}$，有 

$$G(x,y)=\frac{1}{2^n}(y(e^x-e^{-x})+(e^x+e^{-x}))$$

把前面的系数扔掉，再推导有答案为 

$$\frac{m!}{2^n}\times{n\choose k}\times[x^m](e^x-e^{-x})^k(e^x+e^{-x})^{n-k}$$

将 $(e^x-e^{-x})^k(e^x+e^{-x})^{n-k}$ 直接暴力二项式展开得到 $\sum_{p=0}^{k}{k\choose p}(-1)^p e^{(k-2p)x}(\sum_{q=0}^{n-k}{n-k\choose q}e^{(n-k-2q)x})$，即 

$$\sum_{p=0}^{k}\sum_{q=0}^{n-k}(-1)^p{k\choose p}{n-k\choose q}e^{(n-2p-2q)x}$$

又因为 $e^{ax}=\sum_{i=0}^{\infty}\frac{a^ix^i}{i!}$，所以求 $[x^m]\sum_{p=0}^{k}\sum_{q=0}^{n-k}(-1)^p{k\choose p}{n-k\choose q}e^{(n-2p-2q)x}$，只需要考虑 $i=m$ 时的项，于是变成 

$$[x^m]\sum_{p=0}^{k}\sum_{q=0}^{n-k}(-1)^p{k\choose p}{n-k\choose q}e^{(n-2p-2q)x}=\sum_{p=0}^{k}\sum_{q=0}^{n-k}(-1)^p{k\choose p}{n-k\choose q}\frac{(n-2p-2q)^m}{m!}$$

再乘上被我们抛弃的系数，得到答案为 

$$\frac{m!}{2^n}\times{n\choose k}\times[x^m]\sum_{p=0}^{k}\sum_{q=0}^{n-k}(-1)^p{k\choose p}{n-k\choose q}e^{(n-2p-2q)x}=\frac{n\choose k}{2^n}\sum_{p=0}^{k}\sum_{q=0}^{n-k}(-1)^p{k\choose p}{n-k\choose q}(n-2p-2q)^m$$

变形得到 

$$\frac{n\choose k}{2^n}\sum_{w=0}^{n}(\sum_{p+q=w}(-1)^p{k\choose p}{n-k\choose q})\times(n-2w)^m$$

显然可以脑瘫瘫做到一个 $\log$。

### 如何做到线性

设 $K_w=\sum_{p+q=w}(-1)^p{k\choose p}{n-k\choose q}$，容易发现 $(1-x)^k(1+x)^{n-k}=\sum_{w=0}^{n}K_wx^w$。

分别对 $(1-x)^k(1+x)^{n-k}=\sum_{w=0}^{n}K_wx^w$ 两边求导，有：

$$\text{LHS'}=-k(1-x)^{k-1}(1+x)^{n-k}+(n-k)(1-x)^k(1+x)^{n-k-1},\text{RHS'}=\sum_{w=0}^{n}w\times K_wx^{w-1}$$

左边求导结果化简一下：$\text{LHS'}=\frac{n-2k-nx}{1-x^2}(1-x)^k(1+x)^{n-k}$。

于是我们得到 $(1-x^2)\sum_{w=1}^{n}w\times K_wx^{w-1}=(n-2k-nx)(1-x)^k(1+x)^{n-k}=(n-2k-nx)\sum_{w=0}^{n}K_wx^w$。

展开之后有 $\sum_{w=1}^{n}w\times K_wx^{w-1}-\sum_{w=1}^{n}w\times K_wx^{w+1}=(n-2k)\sum_{w=0}^{n}K_wx^w-n\sum_{w=0}^{n}K_wx^{w+1}$。

对于展开后的多项式考察 $x$ 次数为 $i$ 的项的左右式系数：

1. 来自 $\sum_{w=1}^{n}w\times K_wx^{w-1}$：系数为 $(i+1)\times K_{i+1}$。

1. 来自 $\sum_{w=1}^{n}w\times K_wx^{w+1}$：系数为 $-(i-1)\times K_{i-1}$。

1. 来自 $\sum_{w=0}^{n}K_wx^w$：系数为 $(n-2k)\times K_{i}$。

1. 来自 $\sum_{w=0}^{n}K_wx^{w+1}$：系数为 $-n\times K_{i-1}$。

于是得到 $(i+1)\times K_{i+1}-(i-1)\times K_{i-1}=(n-2k)\times K_{i}-n\times K_{i-1}$。

即

$$(i+1)\times K_{i+1}=(n-2k)\times K_{i}-(n-i+1)\times K_{i-1}$$

于是我们得到了 $K$ 的线性递推式。

对于 $(n-2w)^m$，显然是一个积性函数，又因为素数密度是 $O(\frac{n}{\log n})$ 的，所以只需要在线性筛的时候对每个素数做快速幂即可求出该函数的任意点值。

时间复杂度线性。

```cpp
#include "bits/stdc++.h"
#define f(i ,m ,n ,x) for (int i = (m) ,i##END = (n) ; i <= i##END ; i += (x))

const int N = 1e7 + 25 ,mod = 998244353 ;
int n ,m ,k ,K[N] ,pw[N] ,inv[N] ; bool notp[N] ;
std :: vector < int > prime ;

int main (void) {
	std :: ios :: sync_with_stdio (false) ,
	std :: cin.tie (nullptr) ,std :: cout.tie (nullptr) ;
	
	std :: cin >> n >> m >> k ;
	if (k > n) return std :: cout << "0\n" ,0 ;
	
	auto Qpow = [] (int bs ,int p = m) -> int {
		int ans = 1 ; 
		for (; p ; p >>= 1 ,bs = 1ll * bs * bs % mod)
			(p & 1) && (ans = 1ll * ans * bs % mod) ;
		return ans ;
	} ;
	
	[&] (int n = N - 25) -> void {
		pw[1] = 1 ;
		f (i ,2 ,n ,1) {
			if (!notp[i]) 
				pw[i] = Qpow (i) ,prime.emplace_back (i) ;
			for (auto j : prime) {
				if (i * j > n) break ;
				notp[i * j] = true ,pw[i * j] = pw[i] * pw[j] % mod ;
				if (i % j == 0) break ;
			}
		}
	} () ;
	
	inv[1] = 1 ; f (i ,2 ,N - 25 ,1)
		inv[i] = 1ll * inv[mod % i] * (mod - mod / i) % mod ;
	
	K[0] = 1 ,K[1] = (n - (k << 1) + mod) % mod ; f (i ,1 ,n - 1 ,1)
		K[i + 1] = 1ll * (1ll * (n - (k << 1) + mod) % mod * K[i] % mod - 
				   1ll * (n - i + 1) * K[i - 1] % mod + mod) % mod * inv[i + 1] % mod ;
	
	int ans = 0 ; f (w ,0 ,n ,1) {
		int i = n - (w << 1) ;
		(ans += 1ll * K[w] * (i >= 0 ? pw[i] 
		: m & 1 ? mod - pw[-i] : pw[-i]) % mod) %= mod ;
	} f (i ,1 ,k ,1) ans = 1ll * ans * (n - i + 1) % mod * inv[i] % mod ; 
	std :: cout << 1ll * ans * Qpow (Qpow (2 ,n) ,mod - 2) % mod << '\n' ;
	return 0 ;
}
```
