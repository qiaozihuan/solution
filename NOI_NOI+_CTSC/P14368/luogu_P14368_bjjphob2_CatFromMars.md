抢一下第一篇题解。

经典的欧拉数问题，询问有多少排列满足 $\sum\limits_{i = 1}^{n - 1}[P_i > P_{i+1}] = k$（这里的 $k$ 是题目中给的 $k' - 1$）。首先二项式反演，恰好变为钦定有 $x$ 个位置满足 $[P_i > P_{i+1}]$，相当于给这些连边，于是将 $n$ 个点划分为 $(n - x)$ 个联通块，每个联通块都是一个下降序列。这个问题等价于 $n$ 个元素划分为 $(n - x)$ 个非空集合的方案数，非空集合这个“盒子”互不相同，这一点与第二类斯特林数不同。容斥计算，钦定哪些“盒子”不放元素，于是就有 $\sum\limits_{t = 0}^{n - x}(-1)^t\binom{n - x}{t}(n - x - t)^n$。

最终结果为：

$$\sum\limits_{x = k}^{n - 1}(-1)^{x - k}\binom{x}{k}\sum\limits_{t = 0}^{n - x}(-1)^t\binom{n - x}{t}(n - x - t)^n$$

但是这个需要做两次卷积，为了转化为一次，首先要把 $(-1)$ 的系数进行合并，设 $i = n - x - t$，合并掉 $(-1)^x$ 这一项。然后把那一车看上去就很范德蒙德卷积状物给丢到后面去，利用二项式恒等式话剪掉后面的一部分。
$$\sum\limits_{i = 0}^{n - k}\sum\limits_{x = k}^{n}(-1)^{x-k}\binom{x}{k}(-1)^{n -i - x}\binom{n - x}{i}i^n\\\implies \sum\limits_{i = 0}^{n - k}\sum\limits_{x = k}^n i^n(-1)^{n - k + i}\binom{x}{k}\binom{n - x}{i}\\ \implies\sum\limits_{i = 0}^{n - k}(-1)^{n - k + i}i^n \sum\limits_{x = k}^n \binom{x}{k}\binom{n - x}{i}\\ \implies \sum\limits_{i = 0}^{n - k}(-1)^{n - k + i}i^n \binom{n+1}{i + k + 1}$$

代码：
```cpp
#include <bits/stdc++.h>
using namespace std;
const int N = 1e5 + 10, Mod = 1e9 + 7;
int fac[N + 10], invf[N + 10];
int qpow(int n, int m) {
	int res = 1;
	while(m) {
		if(m & 1) res = 1ll * res * n % Mod;
		n = 1ll * n * n % Mod;
		m >>= 1;
	}
	return res;
}
int C(int n, int m) {
	if(m > n) return 0;
	return 1ll * fac[n] * invf[n - m] % Mod * invf[m] % Mod;
}
void upd(int &x, int y) {
	x = ((x + y >= Mod) ? (x + y - Mod) : (x + y));
}

int main() {
	fac[0] = 1; for(int i = 1; i <= N; i++) fac[i] = 1ll * fac[i - 1] * i % Mod;
	invf[N] = qpow(fac[N], Mod - 2); for(int i = N - 1; i >= 0; i--) invf[i] = 1ll * invf[i + 1] * (i + 1) % Mod;

	int n, qk; cin >> n >> qk; qk--;
	int ans = 0;
	for(int i = 0; i <= n - qk; i++) {
		int t1 = (((n - qk - i) % 2 == 0) ? 1 : (Mod - 1));
		int t2 = C(n + 1, i + qk + 1);
		int t3 = qpow(i, n);
		upd(ans, 1ll * t1 * t2 % Mod * t3 % Mod);
	}
	cout << ans << '\n';
}
```
