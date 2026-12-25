我们记 $2^n=m$。

发现 $k$ 很大，考虑使用矩阵刻画每次 $\rm DFT$ 操作。

初始矩阵用行向量表示成：
$$
\vec{a}=
\begin{bmatrix}
a_0&a_1&a_2&\cdots &a_{m-2}&a_{m-1}
\end{bmatrix}
$$

发现每次 $\rm DFT$ 操作等价于乘上转移矩阵：

$$
\vec{b}=
\begin{bmatrix}
1&1&1&\cdots&1&1\\
1&\omega&\omega^2&\cdots&\omega^{m-2}&\omega^{m-1}\\
1&(\omega^{1})^2&(\omega^{2})^2&\cdots&(\omega^{m-2})^2&(\omega^{m-1})^2\\
\vdots&\vdots&\vdots&\ddots&\vdots&\vdots\\
1&(\omega^1)^{m-1}&(\omega^2)^{m-1}&\cdots&(\omega^{m-2})^{m-1}&(\omega^{m-1})^{m-1}
\end{bmatrix}
$$
原操作等价于 $\vec{a}\leftarrow \vec{a}\times(\vec{b})^k$。

后面这个 $(\vec{b})^k$ 是不是可以简化？我们看一看 $k=2$ 的时候。

令 $\vec{B}=\vec{b}\times\vec{b}$，那么有：

$$
B_{i,j}=\displaystyle\sum_{k=0}^{m-1}b_{i,k}\times b_{k,j}=\displaystyle\sum_{k=0}^{m-1}\omega^{(i+j)k}
$$

当 $m\mid i+j$ 时，显然有 $\omega^{(i+j)k}=3^{998244352r}\equiv1\pmod {998244353},r\in\mathbb{N}$，此时 $B_{i,j}=m$。

否则利用等比数列求和可知 $B_{i,j}=0$。

那么可以写出矩阵 $\vec{B}$：

$$
\begin{bmatrix}
m&0&0&\cdots&0&0\\
0&0&0&\cdots&0&m\\
0&0&0&\cdots&m&0\\
\vdots&\vdots&\vdots&\ddots&\vdots&\vdots\\
0&0&m&\cdots&0&0\\
0&m&0&\cdots&0&0
\end{bmatrix}
$$
我们发现原序列乘 $\vec{B}$ 的结果，就是原序列每一项乘 $m$，再把后 $m-1$ 项翻转一下。

那如果乘 $(\vec{B})^2$，结果不就是原序列每一项直接乘 $m^2$ 吗？

这样就很好做了，只需要先把原序列中的每个数乘上 $\lfloor\frac{k}{4}\rfloor$ 个 $m^2$，再做 $k\bmod4$ 次 NTT 就做完了。

复杂度 $\Theta(n2^n)$，可以通过本题。

Code

```cpp
#include <bits/stdc++.h>
#define int long long 
#define f(i ,m ,n ,x) for (int i = (m) ; i <= (n) ; i += (x))

template < typename T > inline void read ( T &x ) {
	x = 0 ;
	bool flag (0) ; char ch = getchar () ;
	while (! isdigit (ch)) {
		flag = ch == '-' ;
		ch = getchar () ;
	} while (isdigit (ch)) {
		x = (x << 1) + (x << 3) + (ch ^ 48) ;
		ch = getchar () ; 
	} flag ? x = - x : 0 ;
} template < typename T ,typename ...Args >
inline void read ( T &x ,Args &...tmp ) {
	read (x) ,read (tmp...) ;
}

const int N = 131100 ,mod = 998244353ll ,g = 3ll ;
int n ,k ,infer[N] ,lim ,a[N] ;

inline int qpow (int bs ,int p) {
	int ans = 1ll ;
	while (p) {
		if (p & 1ll) (ans *= bs) %= mod ;
		(bs *= bs) %= mod ;
		p >>= 1ll ;
	} return ans ;
}

inline void NTT (int a[]) {
	f (i ,1 ,lim - 1 ,1) 
		if (infer[i] > i) std :: swap (a[infer[i]] ,a[i]) ;
	for (int len = 2 ,mid = 1 ; len <= lim ; mid = len ,len <<= 1) {
    	int gn = qpow (g ,(mod - 1) / len) ;
		f (st ,0 ,lim - 1 ,len) {
			int g0 = 1ll ;
			f (i ,0 ,mid - 1 ,1) {
				int x = a[st + i] ,y = g0 * a[st + i + mid] % mod ;
				a[st + i] = (x + y) % mod ;
				a[st + i + mid] = (x - y + mod) % mod ;
				(g0 *= gn) %= mod ;
			}
		}
	}
}

signed main () {
	read (n ,k) ;
	lim = (1 << n) ;
	f (i ,0 ,lim - 1 ,1) read (a[i]) ,a[i] %= mod ;
	int mi = qpow (lim ,2 * (k / 4)) ;
	f (i ,0 ,lim - 1 ,1) (a[i] *= mi) %= mod ;
	f (i ,1 ,lim - 1 ,1) infer[i] = (infer[i >> 1] >> 1) | ((i & 1) << (n - 1)) ;
	f (i ,1 ,k % 4 ,1) NTT (a) ;
	f (i ,0 ,lim - 1 ,1) std :: cout << a[i] << " \n"[i == lim - 1] ;
	return 0 ;
}
```
