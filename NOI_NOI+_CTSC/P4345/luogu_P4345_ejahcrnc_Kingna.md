根据 Lucas 定理：

$$
\dbinom{n}{0}+\dbinom{n}{1}+\dots+\dbinom{n}{k}
$$

$$
=\dbinom{\dfrac{n}{p}}{0}\times \dbinom{n \bmod p}{0}+\dbinom{\dfrac{n}{p}}{\dfrac{1}{p}}\times \dbinom{n \bmod p}{1 \bmod p}+\dots +\dbinom{\dfrac{n}{p}}{\dfrac{k}{p}}\times \dbinom{n \bmod p}{k\bmod p}
$$

容易发现 $\dbinom{\dfrac{n}{p}}{\dfrac{0}{p}}$ 到 $\dbinom{\dfrac{n}{p}}{\dfrac{p-1}{p}}$ 是相同的，$\dbinom{\dfrac{n}{p}}{\dfrac{p}{p}}$ 到 $\dbinom{\dfrac{n}{p}}{\dfrac{2\times p-1}{p}}$ 也是相同的，依次类推。所以可以对式子进行继续化简，提出相同的公因式。令 $t_{j}=\sum _{i=0}^{j}\dbinom{n \bmod p}{i}$，则有：



$$
=\dbinom{\dfrac{n}{p}}{0}\times t_{p-1}+\dbinom{\dfrac{n}{p}}{1}\times t_{p-1}+\dots +\dbinom{\dfrac{n}{p}}{\dfrac{k}{p}-1}\times t_{p-1}+\dbinom{\dfrac{n}{p}}{\dfrac{k}{p}}\times t_{k\bmod p}
$$

$$
=t_{p-1}\times [\dbinom{\dfrac{n}{p}}{0}+\dbinom{\dfrac{n}{p}}{1}+\dots+\dbinom{\dfrac{n}{p}}{\dfrac{k}{p}-1}]+\dbinom{\dfrac{n}{p}}{\dfrac{k}{p}}\times t_{k\bmod p}
$$

中括号那一堆和最开始求的东西形式一样，可以进行递归处理。复杂度 $O(\log n)$。

```c++
#include <bits/stdc++.h>
using namespace std;

#define int long long
const int N = 3005, mod = 2333;
int T, n, k, fac[N], invfac[N], sum[N][N];

int qpow(int a, int k, int p) {
	int res = 1;
	while (k) {
		if (k & 1) res = res * a % p;
		a = a * a % p;
		k >>= 1; 
	}
	return res;
}

int C(int a, int b) {
	if (a < b) return 0;
	return fac[a] * invfac[a - b] % mod * invfac[b] % mod;
}

int lucas(int a, int b, int p) {
	if (a < p && b < p) return C(a, b);
	return C(a % p, b % p) * lucas(a / p, b / p, p) % p;
}

int get(int n, int k, int p) {
	if (n < p && k < p) return sum[n][k];
	return (sum[n % p][p - 1] * get(n / p, k / p - 1, p) % p + lucas(n / p, k / p, p) * sum[n % p][k % p] % p) % p;
}

signed main() {
	fac[0] = invfac[0] = 1;
	for (int i = 1; i <= N - 5; i++) {
		fac[i] = fac[i - 1] * i % mod;
		invfac[i] = qpow(fac[i], mod - 2, mod);
	}
	for (int i = 0; i <= N - 5; i++) {
		sum[i][0] = 1;
		for (int j = 1; j <= N - 5; j++) sum[i][j] = sum[i][j - 1] + C(i, j), sum[i][j] %= mod; 
	}
	cin >> T;
	while (T--) {
		cin >> n >> k;
		cout << get(n, k, mod) << endl;
	} 
}
```
