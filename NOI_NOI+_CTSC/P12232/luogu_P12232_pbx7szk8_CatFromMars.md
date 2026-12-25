和 [exp](https://www.luogu.com.cn/article/v08vgsc0)，[ln](https://www.luogu.com.cn/article/nbotqeld) 的做法是差不多的。仍然 $F(y, x)$ 代表 $x^Sy^t$ 这样的多项式，以 $y$ 为主元，每一项系数为一个关于 $x^S$ 的集合幂级数，然后就是求逆：

$$G(y) = F^{-1}(y)\\G(y)F(y) = 1\\ g_0f_0 + \sum\limits_{i = 1}^n x^i(\sum\limits_{j = 0}^ig_jf_{i -j}) = 1$$

于是 $g_0 = f_0^{-1}$，$g_i = \dfrac{ - \sum_{j = 0}^{i - 1}g_jf_{i - j}}{f_0}(i>0)$。

```cpp
#include <bits/stdc++.h>
using namespace std;
const int N = 20, Mod = 998244353;
int qpow(int n, int m) {
	int res = 1;
	while(m) {
		if(m & 1) res = 1ll * res * n % Mod;
		n = 1ll * n * n % Mod;
		m >>= 1;
	}
	return res;
}
void upd(int &x, int y) {
	x = ((x + y >= Mod) ? (x + y - Mod) : (x + y));
}
int lowbit(int x) {
	return x & (-x);
}
int n, f[(1 << N) + 10], g[(1 << N) + 10];
namespace poly {
	void fwt(int *arr, bool tp) {
		for(int k = 1; k < (1 << n); k <<= 1)
			for(int i = 0; i < (1 << n); i += (k << 1)) {
				for(int j = 0; j < k; j++) {
					int rest = arr[i + j];
					if(!tp) 
						arr[i + j + k] = (rest + arr[i + j + k]) % Mod;
					else arr[i + j + k] = (arr[i + j + k] - rest + Mod) % Mod;
				}
			}
	}
	
	int f[N + 3][(1 << N) + 3], g[N + 3][(1 << N) + 3], h[N + 3][(1 << N) + 3];
	void inv(int *a, int *c) {
		for(int i = 0; i < n; i++)
			for(int S = 0; S < (1 << n); S++)
				f[i][S] = g[i][S] = 0;
		for(int i = 0; i < (1 << n); i++)
			f[__builtin_popcount(i)][i] = a[i];
		
		int invn = qpow(a[0], Mod - 2);
		for(int i = 0; i <= n; i++) fwt(f[i], 0);
		g[0][0] = invn; fwt(g[0], 0);
		for(int i = 1; i <= n; i++) {
			for(int S = 0; S < (1 << n); S++) {
				for(int j = 0; j <= i - 1; j++)
					upd(g[i][S], Mod - 1ll * g[j][S] * f[i - j][S] % Mod);
				g[i][S] = 1ll * g[i][S]	* invn % Mod;
			}
		}
		for(int i = 0; i <= n; i++) fwt(g[i], 1);
		
		for(int i = 0; i < (1 << n); i++)
			c[i] = g[__builtin_popcount(i)][i];
	}
}
int main() {
	ios::sync_with_stdio(0);
	cin.tie(0), cout.tie(0);
	cin >> n;
	for(int i = 0; i < (1 << n); i++)
		cin >> f[i];
	poly::inv(f, g);
	for(int i = 0; i < (1 << n); i++)
		cout << g[i] << ' ';
}
```
