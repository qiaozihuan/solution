求有多少 $1 \sim n$ 的排列可以划分为恰好 $k$ 个上升子段。

容斥。设 $f(k)$ 表示钦定有 $k$ 个大于号的方案数，$g(k)$ 表示恰好有 $k$ 个大于号的方案数。二项式反演：

$$
g(i) = \sum_{j=i}^{n-1} (-1)^{j-i} \dbinom ji f(j)
$$

考虑求 $f(j)$。即将整个排列划分成 $n-j$ 块，且每块内都要单调下降的方案数。块与块之间没有限制。

显然可以从 $n \to 1$ 每个数依次确定他要放在那个块。方案数 $(n-j)^n$。不过这样可能会有一些块为空。容斥一下：

$$
f(j) = \sum_{k=0}^{n-j} \dbinom {n-j}k (-1)^{n-j-k} k^n
$$

带回去，我们要求的：

$$
\begin{aligned}
g(i) &= \sum_{j=i}^{n-1} (-1)^{j-i} \dbinom ji \sum_{k=1}^{n-j} \dbinom {n-j}k (-1)^{n-j-k} k^n \\
&= \sum_{k=1}^{n-i} (-1)^{n-i-k}k^n  \sum_{j=i}^{n-k} \dbinom {n-j}k \dbinom ji 
\end{aligned}
$$

考虑它的组合意义：

$$
\sum_{j=i}^{n-k} \dbinom {n-j}k \dbinom ji
$$

即有 $n$ 个物品，找一个分界线 $j$，在 $[1,j]$ 中选 $i$ 个，在 $[j+1,n]$ 中选 $k$ 个。显然可以把分界线也看成一个物品，一共选 $i+k+1$ 个物品。不过这个分界线可能和前 $i$ 个物品重合，所以全集一共 $n+1$ 个物品而非 $n$ 个。这样让第 $i+1$ 个及之后的物品左移一位就能映射到原方案。

所以答案为：

$$
g(i) = \sum_{k=1}^{n-i} (-1)^{n-i-k} k^n  \dbinom{n+1}{i+k+1}
$$

:::success[Code]
```cpp
#include <bits/stdc++.h>

using namespace std;

const int N = 1e5 + 10, P = 1e9 + 7;

int fpm(int a, int b = P - 2, int p = P) {
	if (b < 0) return 0;
	int res = 1;
	while (b) {
		if (b & 1) res = 1ll * res * a % p;
		b >>= 1, a = 1ll * a * a % p;
	}
	return res;
}

int fac[N], inv[N];

void init(int n = N - 1) {
	fac[0] = 1;
	for (int i = 1; i <= n; ++ i ) fac[i] = 1ll * fac[i - 1] * i % P;
	inv[n] = fpm(fac[n]);
	for (int i = n - 1; ~i; -- i ) inv[i] = 1ll * inv[i + 1] * (i + 1) % P;
}

int C(int n, int m) {
	return n >= m && m >= 0 ? 1ll * fac[n] * inv[m] % P * inv[n - m] % P : 0;
}

int n, i;

signed main() {
	init(N - 1);
	cin >> n >> i;
	i -- ;
	int res = 0;
	for (int k = 0; k <= n - i; ++ k ) {
		int t = 1ll * fpm(P - 1, n - i - k) * fpm(k, n) % P * C(n + 1, i + k + 1) % P;
		res = (res + t) % P;
	}
	cout << res;
	return 0;
}
```
