2025/12/21 更新：感谢 [Zen_](https://www.luogu.com.cn/user/549768) 大佬指出一处笔误！

为什么本题没有萌新向题解。我是萌新喵。

$\ln{F(x)}$ 在集合幂级数下的组合意义和形式幂级数下类似，为了方便定义 $F(y, x) = x^Sy^t$，如果以 $y$ 为主元那么 $F(x, y)$ 相当于每一项的系数都是一个一个关于 $x$ 的多项式。设 $\ln F(x) = G(x)$，接下来进行一点小推导：

$$e^G(x) = F(x) \\ G'(x)F(x) = F'(x) \\ \sum\limits_{i = 0}^{n - 1}x^i \sum\limits_{j = 0}^i(j+1)g_{j+1}f_{i - j} = \sum\limits_{i = 0}^{n - i}x^i(i+1)f_{i+1}\\ f_i = \dfrac{1}{i}\sum\limits_{j = 1}^i jg_jf_{i - j}\\ g_i = f_i - \dfrac{\sum_{j = 1}^{i - 1}jg_j f_{i - j}}{i}$$

即可。

代码：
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
	g[0][0] = 0;
	for(int i = 1; i <= n; i++) {
		int invn = qpow(i, Mod - 2);
		for(int S = 0; S < (1 << n); S++) {
			g[i][S] = 1ll * i * f[i][S] % Mod;
			for(int j = 1; j < i; j++)
				upd(g[i][S], Mod - 1ll * j * g[j][S] % Mod * f[i - j][S] % Mod);
			g[i][S] = 1ll * g[i][S] * invn % Mod;
		}
	}
	for(int i = 0; i <= n; i++) fwt(g[i], 1);
	
	for(int i = 0; i < (1 << n); i++)
		cout << g[__builtin_popcount(i)][i] << ' ';
}
```
