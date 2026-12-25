或许比较好想的做法？

敲 LaTeX 有点敲晕了，如有错误欢迎指出。

期望 dp 套路，设 $f_i$ 表示当前已经吃过了 $i$ 个不同的，到吃过 $n$ 个不同的期望还需要多久。

枚举前一时刻和这一时刻中撤场完只剩 $j$ 个已经吃过的进行转移：

$$f_i=1+\sum_{j=0}^i\dbinom{i}{j}p^{i-j}(1-p)^j(\frac{j}{n}f_j+\frac{n-j}{n}f_{j+1})$$

发现这个式子中需要 $f_{1\sim i+1}$，无法直接转移。

由于只多需要了一个 $f_{i+1}$，经典做法：设 $b_i=f_{i+1}-f_i$，那么 $f_t=f_0+\sum_{i=0}^{t-1}b_t$，原式化为：

$$f_0+\sum_{j=0}^{i-1}b_j=1+\sum_{j=0}^i\dbinom{i}{j}p^{i-j}(1-p)^j\left[\frac{j}{n}\sum_{k=0}^{j-1}(b_k+f_0)+\frac{n-j}{n}\sum_{k=0}^j(b_k+f_0)\right]$$

两边都有一个 $f_0$ 消掉（右边合并起来一共是一个 $f_0$），惊喜的发现式子中只剩 $b_{i\sim i}$ 了！

于是稍微整理一下即可得到 $b_i$ 的式子，还是比较好推的：

$$b_i=\dfrac{(\sum_{j=0}^{i-1}b_j)-1-\sum_{j=0}^i\dbinom{i}{j}p^{i-j}(1-p)^j\left[(\frac{j}{n}\sum_{k=0}^{j-1}b_k)+(\frac{n-j}{n}\sum_{k=0}^j[k\ne i]b_k)\right]}{(1-p)^i\times \frac{n-i}{n}}$$

转移的时候前缀和优化一下即可做到 $O(n^2)$。

别忘记了，最终求的是 $f_0$。知道 $f_n=f_0+\sum_{i}^{n-1}b_i=0$，因此 $f_0=-\sum_{i}^{n-1}b_i$。

```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;
const int P = 998244353;
const int N = 3005;
int f[N], s[N], fac[N], inv[N];
int qpow(int a, int b = P - 2) {
	int res = 1;
	while (b) {
		if (b & 1) res = res * a % P;
		a = a * a % P, b >>= 1;
	}
	return res;
}
int C(int n, int m) {
	return fac[n] * inv[m] % P * inv[n - m] % P; 
}
signed main() {
	int n, a, b; cin >> n >> a >> b;
	int p = a * qpow(b) % P, in = qpow(n); fac[0] = 1;
	for (int i = 1; i <= n; i++) 
		fac[i] = fac[i - 1] * i % P;
	inv[n] = qpow(fac[n]);
	for (int i = n - 1; i >= 0; i--)
		inv[i] = inv[i + 1] * (i + 1) % P;
	s[0] = f[0] = P - 1; 
	for (int i = 1; i < n; i++) {
		int w = qpow((1 - p + P) % P, i) * (n - i) % P * in % P;
		for (int j = 0; j <= i; j++) {
			int w = C(i, j) * qpow(p, i - j) % P * qpow((1 - p + P) % P, j) % P; 
			(f[i] += j * in % P * s[j - 1] % P * w % P) %= P;
			(f[i] += (n - j) * in % P * s[j - (j == i)] % P * w % P) %= P;
		} 
		f[i] = (s[i - 1] - f[i] - 1 + P + P) * qpow(w) % P; 
		s[i] = (s[i - 1] + f[i]) % P;
	}
	cout << (P - s[n - 1]) % P << '\n';
	return 0;
}
```
