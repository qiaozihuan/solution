> - 给出 $n-1$ 次多项式 $W(x)=\sum\limits_{i=0}^{n-1}a_ix^i$。给出 $q,m$，求 $W(q),\dots,W(q^m)$ 模 $m$ 意义下的值。
> - $n$ 为 $2$ 的幂，$n\le 2^{20}$，保证 $q^n\bmod m = 1$。

你谷首杀。第一眼任意模数多点求值怎么单老哥？第二眼发现被诈骗了。

你发现这个 $q^n\bmod m=1$ 就很像原根啊，于是考虑魔改 NTT。

下文是给没学过 NTT 的选手看的。定义 $w_k=q^{\frac{n}{k}}$。不难发现 $w_k$ 满足以下性质：

- $w_{k}^{m}=w_{2k}^{2m}$。
- $w_{k}^{m+k}\bmod m=w_k^m\bmod m$。

那么如果我们要求 $W(x)$，考虑设：

$$F(x)=\sum\limits_{i=0}^{\frac{n}{2}-1}a_{2i}x^i\\G(x)=\sum\limits_{i=0}^{\frac{n}{2}-1}a_{2_i+1}x^i$$

那么 $W(x)=F\left(x^2\right)+xG\left(x^2\right)$。而我们要求的就是 $W(1),\dots,W\left(w_n^{n-1}\right)$。

设 $m\in \left[0,\dfrac{n}{2}\right)$，则有：

$$W(w_n^m)=F\left(w_n^{2m}\right)+w_n^mG\left(w_n^{2m}\right)=F\left(w_{\frac{n}{2}}^m\right)+w_n^mG\left(w_{\frac{n}{2}}^m\right)$$

以及：

$$W\left(w_n^{m+\frac{n}{2}}\right)=F\left(w_n^{2m+n}\right)+w_n^{m+\frac{n}{2}}G\left(w_n^{2m+n}\right)=F\left(w_{\frac{n}{2}}^m\right)+w_n^{m+\frac{n}{2}}G\left(w_{\frac{n}{2}}^m\right)$$

那么我们只需要计算出 $F(x),G(x)$ 在 $1,\dots,w_{\frac{n}{2}}^{\frac{n}{2}-1}$ 处的值即可。这是两个和原问题相同的子问题，递归计算即可。边界是 $n=1$，此时应该直接返回常数项。

这样空间是 $\mathcal{O}(n\log n)$。事实上学过 NTT 后容易通过位逆序优化和蝴蝶变换做到线性。不过要注意的是此处没有保证 $w_n^{\frac{n}{2}}$ 和 $-1$ 在模 $m$ 意义下相等。所以要提前算一下 $w_n^{\frac{n}{2}}$ 再代入蝴蝶变换的式子。

时间复杂度 $\mathcal{O}(n\log n)$。


```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std; const int N = 1 << 21; int n, m, q, a[N], R[N], sum;
int qp(int x, int y) {
	int r = 1;
	for(; y; y >>= 1, x = x * x % m) if (y & 1) r = r * x % m; return r;
}
void I(int n) {
	for (int i = 1; i < n; ++i) {
		R[i] = R[i >> 1] >> 1; if (i & 1) R[i] |= n >> 1;
	}
}
void NTT(int *a, int n) {
	I(n); int t = qp(q, n >> 1);
	for (int i = 0; i < n; ++i) if (i < R[i]) swap(a[i], a[R[i]]);
	for (int i = 2, w, u, v, g; i <= n; i <<= 1) {
		g = qp(q, n / i);
		for (int j = 0; j < n; j += i) {
			w = 1;
			for (int k = j; k < j + (i >> 1); ++k, w = w * g % m)
				u = a[k], v = w * a[k + (i >> 1)] % m,
				a[k] = (u + v) % m, a[k + (i >> 1)] = (u + t * v) % m;
		}
	}
}
signed main() {
	cin.tie(0); cout.tie(0); ios::sync_with_stdio(0); cin >> n >> m >> q;
	for (int i = 0; i < n; ++i) cin >> a[i], a[i] %= m; NTT(a, n);
	for (int i = 0; i < n; ++i) sum = (sum + a[i]) % m; cout << sum << '\n';
	for (int i = 1; i < n; ++i) cout << a[i] << ' '; return cout << a[0], 0;
}
```
