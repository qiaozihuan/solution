先差分，记 $N=\sqrt r$。记不含有任何平方因子的正整数集合为 $X$，则答案为

$$\sum_{y=1}^{N}\sum_{i=1,i\in X}^{\lfloor\frac{r}{y^2}\rfloor}i$$

记 $R(m)$ 表示 $\leq m$ 的在 $X$ 里的数之和。容斥一下有

$$R(m)=\sum_{d=1}^{\sqrt m}\mu(d)d^2S(\lfloor\frac{m}{d^2}\rfloor)$$

其中 $S(x)=\frac{x(x+1)}{2}$。

推导一下有

$$\sum_{y=1}^{N}R(\lfloor\frac{r}{y^2}\rfloor)$$

$$=\sum_{y=1}^N\sum_{d=1}\mu(d)d^2S(\lfloor\frac{r}{y^2d^2}\rfloor)$$

$$=\sum_{T=1}^NS(\lfloor\frac{r}{T^2}\rfloor)\sum_{d\mid T}\mu(d)d^2$$

预处理后面那个记为 $g(T)$，我们得到了 $O(q\sqrt r)$ 的做法。然而到此并不够，再观察一下发现可以对 $\displaystyle\lfloor\frac{r}{T^2}\rfloor$ 做一个整除分块（取值只有 $O(r^{\frac{1}{3}})$ 种），具体实现来看可以用一个单指针维护分段右端点。

总复杂度 $O(qr^{\frac{1}{3}})$。

::::success[Code]
```cpp
#include<bits/stdc++.h>
using namespace std;

// #pragma GCC optimize(2)

#define int long long
#define mod 998244353
#define iv2 499122177
#define MAXN 1000005

const int V = (int)1e6;

int l,r,notp[MAXN],prime[MAXN],ptot,mu[MAXN],g[MAXN],p2[MAXN];

inline void chkadd( int &x , int k ){ x += k; if( x >= mod ) x -= mod; }

inline int reduce( int x ){ return x < 0 ? x + mod : x; }

inline void init(){
	notp[1] = mu[1] = 1;
	for( int i = 2 ; i < MAXN ; i ++ ){
		if( !notp[i] ) prime[++ptot] = i,mu[i] = mod - 1;
		for( int j = 1 ; j <= ptot && i * prime[j] < MAXN ; j ++ ){
			notp[i * prime[j]] = 1;
			if( i % prime[j] == 0 ) break;
			mu[i * prime[j]] = mod - mu[i];
		}
	}
	for( int i = 1 ; i <= V ; i ++ ) p2[i] = i * i;
	for( int i = 1 ; i <= V ; i ++ )
		for( int j = i ; j <= V ; j += i )
			chkadd( g[j] , i * i % mod * mu[i] % mod );
	for( int i = 1 ; i <= V ; i ++ ) chkadd( g[i] , g[i - 1] );
}

inline int S( int x ){
	x %= mod;
	return x * ( x + 1 ) % mod;
}

inline int calc( int n ){
	int res = 0;
	for( int l = 1 , r = 0 ; l * l <= n ; l = r + 1 ){
		int tmp = n / ( l * l );
		while( ( r + 1 ) * ( r + 1 ) * tmp <= n ) r ++;
		chkadd( res , reduce( g[r] - g[l - 1] ) * S( n / p2[l] ) % mod );
	}
	return res * iv2 % mod;
}

inline void solve(){
	scanf("%lld%lld",&l,&r);
	printf("%lld\n",reduce( calc( r ) - calc( l - 1 ) ));
}

signed main(){
	init();
	int t; scanf("%lld",&t);
	while( t -- ) solve();
	return 0;
}
```
::::
