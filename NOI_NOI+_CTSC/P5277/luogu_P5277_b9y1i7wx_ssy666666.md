## 前置知识

- 多项式求逆及其原理。
- 二次剩余或 BSGS 及原根的知识（本文会提到使用 BSGS 求解二次剩余）

## 正确解法

### 倍增式子

看起来没什么思路，不妨看看能否使用倍增。

类似于多项式求逆，我们定义
$$H^2(x) \equiv F(x)\mod x^{\frac{n}{2}}$$

我们需要求
$$G^2(x) \equiv F(x) \mod x^n$$

由 $G^2(x) \equiv F(x) \mod x^n$，显然有
$$G^2(x) \equiv F(x) \mod x^{\frac{n}{2}}$$

做差可得

$$G^2(x)-H^2(x) \equiv 0 \mod x^{\frac{n}{2}}$$

$$(G(x) - H(x))(G(x)+H(x)) \equiv 0 \mod x^{\frac{n}{2}}$$

因为它要我们求零次项系数最小的，如果我们开始就让零次项达到最小，此时取相反数，即令 $G(x) + H(x) \equiv 0 \mod x^{\frac{n}{2}}$ 显然不优。因此有

$$G(x) - H(x) \equiv 0 \mod x^{\frac{n}{2}}$$

两边平方可得

$$(G(x)-H(x))^2 \equiv 0 \mod x^n$$

展开可得

$$G^2(x) - 2G(x)H(x)+H^2(x) \equiv 0 \mod x^n$$

由定义可知

$$G^2(x) \equiv F(x) \mod x^n$$

带入可得

$$F(x)-2G(x)H(x)+H^2(x) \equiv 0 \mod x^n$$

整理，化简得

$$G(x) = \frac{F(x)+H^2(x)}{2H(x)}$$

然后直接做就可以了。需要注意，本题较为卡常，在倍增的过程中，NTT 的长度需要和倍增的长度保持一致，具体的可以看代码，若 NTT 的长度始终为一个极大值，常数会直接爆炸。具体的可以看这份提交（弱化版 [TLE 35pts](https://www.luogu.com.cn/record/284558905)）。

### 边界情况求解

上述的边界情况显然是需要求一个常数 $s \equiv a_0 \mod g$，其中 $g=998244353$，这个问题就是二次剩余，这里介绍一种比较简单的求解方法——运用 BSGS 求解，时间复杂度 $O(\sqrt{g})$。

首先，根据原根的定义，原根 $w$ 肯定存在

$$w^{k_1} \equiv a_0 \mod g$$

由题面又可知，原根 $w$ 肯定存在

$$(w^{k_2})^2 \equiv a_0 \mod g$$

即

$$w^{2k_2} \equiv a_0 \mod g$$

因此

$$w^{2k_2} \equiv w^{k_1} \mod g$$

由原根的定义可知

$$2k_2 \equiv k_1 \mod (g - 1)$$

又因为 $g - 1$ 是偶数，所以 $k_1$ 必然是偶数。

所以，只需要用 BSGS 求解出 $k_1$，一组解便是

$$s = w^{\frac{k_1}{2}}$$

需要注意，它的相反数也是一组解，需要在二者中取最小值。

## 时间复杂度分析

BSGS 时间复杂度为 $\sqrt{g}$。

多项式求逆的时间复杂度分析如下：

$$T(n)=\sum_{i = 1}^{\log n} 2^ii$$

显然

$$T(n) < \log n \sum_{i=1}^{\log n}2^i$$

故时间复杂度为 $O(n \log n)$。

同理，多项式开根的时间复杂度：

$$T(n)=\sum_{i = 1}^{\log n} 2^ii$$

显然

$$T(n) < \log n \sum_{i=1}^{\log n}2^i$$

故时间复杂度也为 $O(n \log n)$。

## AC Code

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std ;
const int MAXN = 1e6 + 7 ;
const int MOD = 998244353 ;
const int G = 3 ;
const int NG = 332748118 ;
int ksm(int i , int j) {
	int ans = 1 ;
	while (j) {
		if (j & 1) {
			ans *= i ;
			ans %= MOD ;
		}
		i *= i ;
		i %= MOD ;
		j >>= 1; 
	}
	return ans ;
}

int a[MAXN] ;

int f[MAXN] ;
void NTT(int a[] , int n , bool flag) {
	for (int i = 1 ; i < (1 << n) ; i ++) {
		f[i] = (f[i >> 1] >> 1) + (i & 1) * (1 << (n - 1)) ;
	}
	for (int i = 0 ; i < (1 << n) ; i ++) {
		if (f[i] > i)	swap(a[i] , a[f[i]]) ;
	}
	
	for (int i = 1 ; i <= n ; i ++) {
		int h = ksm((flag ? NG : G) , (MOD - 1) / (1 << i)) ;
		
		for (int j = 0 ; j < (1 << n) ; j += (1 << i)) {
			int w = 1 ;
			
			for (int k = j ; k < j + (1 << (i - 1)) ; k ++) {
				int p = a[k] , q = a[k + (1 << (i - 1))] * w % MOD ;
				
				a[k] = p + q ;
				if (a[k] >= MOD)	a[k] -= MOD ;
				a[k + (1 << (i - 1))] = p - q ;
				if (a[k + (1 << (i - 1))] < 0)	a[k + (1 << (i - 1))] += MOD ;
				
				w *= h ;
				w %= MOD ;
			}
		}
	}
	
	if (flag) {
		int l = ksm((1 << n) , MOD - 2) ;
		
		for (int i = 0 ; i < (1 << n) ; i ++) {
			a[i] = a[i] * l % MOD ;
		}
	}
	
	return ;
}

void GetInv(int a[] , int n , int l[]) {
	int h[MAXN] ;
	memset(h , 0 , sizeof(h)) ;
	h[0] = ksm(a[0] , MOD - 2) ;
//	NTT(h , n + 2 , 0) ;
	
//	NTT(a , n , 0) ;
	
	int r[MAXN] ;
	
	int k[MAXN] ;
	memset(k , 0 , sizeof(k)) ;
	for (int i = 1 ; i <= n ; i ++) {
		for (int j = 0 ; j < (1 << (i)) ; j ++) {
			r[j] = h[j] * 2 ;
			if (r[j] >= MOD)	r[j] -= MOD ;
		}
		for (int j = (1 << i) ; j < (1 << (i + 2)) ; j ++) {
			r[j] = 0 ;
		}
		NTT(r , i + 2 , 0) ;
		
		for (int j = 0 ; j < (1 << i) ; j ++) {
			k[j] = a[j] ;
		}
		for (int j = (1 << i) ; j < (1 << (i + 2)) ; j ++) {
			k[j] = 0 ;
		}
		NTT(k , i + 2 , 0) ;
		
		NTT(h , i + 2 , 0) ;
		
		for (int j = 0 ; j < (1 << (i + 2)) ; j ++) {
			h[j] = h[j] * h[j] % MOD * k[j] % MOD ;
		}
		
		for (int j = 0 ; j < (1 << (i + 2)) ; j ++) {
			h[j] = (r[j] - h[j] + MOD) % MOD ;
		}
		
		NTT(h , i + 2 , 1) ;
		
		for (int j = (1 << i) ; j < (1 << (n + 2)) ; j ++) {
			h[j] = 0 ;
		}
	}
	
	memcpy(l , h , sizeof(h)) ;
}

unordered_map<int , int> s ;

void GetAns(int a[] , int n , int l[]) {
	int g[MAXN] ;
	memset(g , 0 , sizeof(g)) ;
	
	const int m = sqrt(MOD) + 1 ;
	int cnt = 1 ;
	for (int i = 0 ; i <= m ; i ++ , cnt = (cnt * 3) % MOD) { 
		s[a[0] * cnt % MOD] = i + 1 ;
	}
	
	for (int i = m + 1 , o = cnt ; i - m - 1 < MOD ; i += m + 1 , o = o * cnt % MOD) {
		if (s[o]) {
			g[0] = ksm(3 , (i - s[o] + 1) / 2) ;
			if (g[0] * 2 > MOD)	g[0] = MOD - g[0] ;
			break ;
		}
	}
	
//	NTT(g , n + 2 , 0) ;
//	NTT(a , n + 2 , 0) ;
	
	int r[MAXN] ;
	memset(r , 0 , sizeof(r)) ;
	
	int k[MAXN] ;
	memset(k , 0 , sizeof(k)) ;
	for (int i = 1 ; i <= n ; i ++) {
		for (int j = 0 ; j < (1 << i) ; j ++) {
			r[j] = g[j] * 2  ;
			if (r[j] > MOD)	r[j] -= MOD ;
		}
		for (int j = (1 << i) ; j < (1 << (i + 2)) ; j ++) {
			r[j] = 0 ;
		}
		
//		NTT(r , i + 2 , 1) ;
		GetInv(r , i , r) ;
		for (int j = (1 << (i + 2)) ; j < MAXN ; j ++) {
			r[j] = 0 ;
		}
		NTT(r , i + 2 , 0) ;
		
		for (int j = 0 ; j < (1 << i) ; j ++) {
			k[j] = a[j] ;
		}
		for (int j = (1 << i) ; j < (1 << (i + 2)) ; j ++) {
			k[j] = 0 ;
		}
		NTT(k , i + 2 , 0) ;
		
		NTT(g , i + 2 , 0) ;
		for (int j = 0 ; j < (1 << (i + 2)) ; j ++) {
			g[j] = g[j] * g[j] + k[j] ;
			g[j] %= MOD ;
		}
		
		for (int j = 0 ; j < (1 << (i + 2)) ; j ++) {
			g[j] = g[j] * r[j] % MOD ;
		}
		
		NTT(g , i + 2 , 1) ;
		
		for (int j = (1 << i) ; j < (1 << (n + 2)) ; j ++) {
			g[j] = 0 ;
		}
		
//		NTT(g , i + 2 , 0) ;
	}
	
	memcpy(l , g , sizeof(g)) ;
}

signed main() {
//	freopen("P5205_1.in" , "r" , stdin) ;
	
	ios::sync_with_stdio(0) ;
	cin.tie(0) ;
	cout.tie(0) ;
	
	int n ;
	cin >> n ;
	for (int i = 0 ; i < n ; i ++) {
		cin >> a[i] ;
	}
	
	int len = __lg(2 * n - 1) ;
	
	GetAns(a , len , a) ;
//	NTT(a , len + 2 , 1) ;
	
	for (int i = 0 ; i < n ; i ++) {
		cout << a[i] << " " ;
	}
	
	return 0 ;
}
```
