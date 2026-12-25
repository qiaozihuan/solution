知道 $f_i$ 的特征函数是 $1-px-qx^2$。

我们不妨定义 $c_i = \sum_{j+k=i} f_jf_k$，我们要求的就是 $\sum_{i=0}^n c_i$。知道 $c_i$ 的定义式是一个卷积形式，假设 $f_i$ 的生成函数为 $F$，那么 $c$ 的生成函数即为 $C = F\times F$。

我们就有 $c$ 的特征函数为 $(1-px-qx^2)^2 = 1 - 2px + (p^2 - 2q)x^2 + 2pqx^3 + q^2x^4$。所以 $c$ 存在递推式：$c_n = 2pc_{n-1}-(p^2-2q)c_{n-2} - 2pqc_{n-3} - q^2 c_{n-4}$，可以构造出一个矩阵求出 $c_n$ 与 $c_n$ 的前缀和：

$$A = \begin{bmatrix}
2p & 2q-p^2 & -2pq & -q^2 & 0 \\
1 & 0 & 0 & 0 & 0 \\
0 & 1 & 0 & 0 & 0 \\
0 & 0 & 1 & 0 & 0 \\
2p & 2q-p^2 & -2pq & -q^2 & 1
\end{bmatrix}$$

我们就只需要预处理出 $c_{0,1,2,3}$ 与 $s_{0,1,2,3}$ 即可。

做到 $O(T\times k^3\log n)$ 其中 $k = 5$。

此时发现时间到了 $2.6$ 秒，超级不优，我们直接在矩阵乘法中手动循环展开即可。

不对，话说我都知道生成函数了，为啥不用 BM 来着。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int mod = 998244353;

// 矩阵模板出处：yukimianyan cnblog
template <size_t N, size_t M>
using matrix = array<array<int, M>, N>;
template <size_t N, size_t M, size_t R>
matrix<N, R> operator * (const matrix<N, M>& lhs, const matrix<M, R>& rhs) {
	matrix<N, R> res = {};
	for (size_t i = 0; i < N; i++) 
		for (size_t k = 0; k < R; k++) { // 手动循环展开
			res[i][k] += lhs[i][0] * rhs[0][k];
			res[i][k] += lhs[i][1] * rhs[1][k];
			res[i][k] += lhs[i][2] * rhs[2][k];
			res[i][k] += lhs[i][3] * rhs[3][k];
			res[i][k] += lhs[i][4] * rhs[4][k];
			res[i][k] %= mod;
		}
	return res;
}
template <size_t N, class T>
matrix<N, N> fast_power(matrix<N, N> a, T b) {
	matrix<N, N> res = {};
	for (size_t i = 0; i < N; i++) res[i][i] = 1;
	while (b) {
		if (b & 1) res = res * a;
		 b >>= 1, a = a * a;
	}
	return res;
}

void solve() {
	int a, b, p, q, n; cin >> a >> b >> p >> q >> n;
	int f[4]; f[0] = a, f[1] = b, f[2] = (p * f[1] + q * f[0]) % mod, f[3] = (p * f[2] + q * f[1]) % mod;
	int c[4]; c[0] = f[0] * f[0] % mod, c[1] = 2 * f[0] * f[1] % mod, c[2] = (2 * f[0] * f[2] % mod + f[1] * f[1] % mod) % mod; c[3] = (2 * f[0] * f[3] + 2 * f[1] * f[2]) % mod;
	int s[4]; s[0] = c[0], s[1] = (s[0] + c[1]) % mod, s[2] = (s[1] + c[2]) % mod, s[3] = (s[2] + c[3]) % mod;
	int mul = p * q % mod; if(n < 4) { cout << s[n] * mul % mod << '\n'; return; }
	matrix<5, 5> opt = {
		2 * p, 2 * q - p * p, -2 * p * q, -q * q, 0,
		1    ,             0,          0,      0, 0,
		0    ,             1,          0,      0, 0,
		0    ,             0,          1,      0, 0,
		2 * p, 2 * q - p * p, -2 * p * q, -q * q, 1
	};
	for(int i = 0; i < 5; i++)
		for(int j = 0; j < 5; j++)
			((opt[i][j] %= mod) += mod) %= mod;
	opt = fast_power(opt, n - 3);
	int ss = (opt[4][0] * c[3] + opt[4][1] * c[2] + opt[4][2] * c[1] + opt[4][3] * c[0] + opt[4][4] * s[3]) % mod;
	cout << ss * mul % mod << '\n';
}

signed main() {
	ios::sync_with_stdio(false);
	ios_base::sync_with_stdio(false);
	cin.tie(0), cout.tie(0);
	// For Problem with file IO
	// #ifndef CPH
	//   freopen(".in", "r", stdin);
	//   freopen(".out", "w", stdout);
	// #endif
	int t = 1;
	cin >> t;
	while(t--) {
		solve();
	}
	return 0;
}
```
