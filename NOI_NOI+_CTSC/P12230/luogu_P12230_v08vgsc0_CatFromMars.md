哈集幂板子是一点不会，绷不住了。

$e^{F(x)}$ 在集合幂级数下的组合意义和形式幂级数下类似，对于 $[x^S]e^{F(x)}$ 为将 $S$ 划分成若干不交集合之并的方案数，各个集合之间等价所以要除以 $|S|!$。对应着其泰勒展开的公式。不过求解和这个关系不大。

为了方便定义 $F(y, x) = x^Sy^t$，如果以 $y$ 为主元那么 $F(x, y)$ 相当于每一项的系数都是一个一个关于 $x$ 的多项式。考虑如何求解，设 $G(y) = e^{F(y)}$，做一些基本的推导。

$$G(y) = e^{F(y)}\\\Rightarrow G'(y) = F'(y)G(y) \\ \Rightarrow\sum\limits_{i = 0}^{n - 1} x^i(i+1)g_{i+1} = \sum\limits_{i = 0}^{n - 1}x^i\sum\limits_{j = 0}^{i}(j+1)f_{j+1}g_{i -j}\\ \Rightarrow g_i = \dfrac{1}{i}\sum\limits_{j = 1}^{i}jf_jg_{i - j}$$

对于 $f, g$ 先 fwt 成点值，这部分是 $O(n^22^n)$ 的，接下来按照上面的式子进行 $O(n^2)$ 次点乘也是 $O(n^22^n)$ 的。于是复杂度为 $O(n^22^n)$。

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
int f[N + 3][(1 << N) + 10], g[N + 3][(1 << N) + 10], n;
void fwt(int *arr, bool tp) {
	for(int k = 1; k < (1 << n); k <<= 1) {
		for(int i = 0; i < (1 << n); i += (k << 1)) {
			for(int j = 0; j < k; j++) {
				if(!tp) upd(arr[i + j + k], arr[i + j]);
				else upd(arr[i + j + k], Mod - arr[i + j]);
			}
		}
	}
}
int main() {
	ios::sync_with_stdio(0);
	cin.tie(0), cout.tie(0); 
	cin >> n;
	for(int i = 0, x; i < (1 << n); i++)
		cin >> x, upd(f[__builtin_popcount(i)][i], x);
	
	for(int i = 0; i <= n; i++) fwt(f[i], 0);
	g[0][0] = 1;
	fwt(g[0], 0);
	for(int i = 1; i <= n; i++) {
		int invn = qpow(i, Mod - 2);
		for(int j = 1; j <= i; j++)
			for(int S = 0; S < (1 << n); S++)
				upd(g[i][S], 1ll * j * f[j][S] % Mod * g[i - j][S] % Mod);
		for(int S = 0; S < (1 << n); S++) g[i][S] = 1ll * g[i][S] * invn % Mod;
	}
	for(int i = 0; i <= n; i++) fwt(g[i], 1);
	
	for(int i = 0; i < (1 << n); i++)
		cout << g[__builtin_popcount(i)][i] << ' ';
}
```
