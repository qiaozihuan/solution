提供一种不需要高消的反演做法。

考虑容斥干掉 $n$ 个整数不同的限制，即，先求出 $f_m$ 为选出 $[0,R-1]$ 中 $m$ 个异或和为 $0$ 的整数的方案数。

不难考虑到数位 DP，因为每个数之间没有区别，所以只需要记录有几个数与上界 $R-1$ 的前缀，即，设 $dp_{j,k}$ 为考虑了高 $j$ 位，目前有 $k$ 个数与 $R-1$ 的高 $j$ 位相同，这些数的异或和的高 $j$ 位等于 $0$ 的方案数，可以使用矩阵快速幂优化到 $O(|S|m^3\log k)$。

求出 $f_m(0\le m\le n)$ 后，设 $g_m$ 为从 $[0,R-1]$ 中选出 $m$ 个**不同**的异或和为 $0$ 的整数的方案数，显然 $g_0=f_0=1$，考虑转移，先令 $g_m\gets f_m$，然后从 $g_m$ 里减掉不合法的情况。

不合法的情况，一定是选出的 $m$ 个数有一些相同的，设这 $m$ 个数去重后有 $j+k$ 个数，其中 $j$ 个数出现了奇数次，$k$ 个数出现了偶数次，这样的方案数为 $h_{m,j,k}g_j\prod_{i=0}^{k-1}(R-j-i)$，其中 $h_{m,j,k}$ 是将 $m$ 个元素分成 $j+k$ 组使得 $j$ 组大小为奇数 $k$ 组大小为偶数的方案数，$h_{m,j,k}$ 的转移方程可以参考第二类斯特林数的转移方式，不再赘述。

预处理 $\prod_{i=0}^{k-1}(R-j-i)$ 可以做到 $O(n^3)$ 的时间复杂度，但是我懒了，于是下面是时间复杂度 $O(k+|S|m^3\log k+n^4)$ 的代码。

```cpp
#include <cstdio>
using namespace std;
typedef long long ll;
const ll mod = 1000000007;
int size;
struct Matrix {
	ll a[8][8];
	Matrix() {
		for (int i = 0; i <= size; i++) {
			for (int j = 0; j <= size; j++) {
				a[i][j] = 0;
			}
		}
	}
	ll * operator [] (int i) {
		return a[i];
	}
	const ll * operator [] (int i) const {
		return a[i];
	}
	void E() {
		for (int i = 0; i <= size; i++) {
			for (int j = 0; j <= size; j++) {
				if (i == j) {
					a[i][j] = 1;
				} else {
					a[i][j] = 0;
				}
			}
		}
	}
};
void add(ll & x, ll y) {
	x = (x + y) % mod;
}
Matrix operator * (const Matrix & a, const Matrix & b) {
	Matrix c;
	for (int i = 0; i <= size; i++) {
		for (int j = 0; j <= size; j++) {
			for (int k = 0; k <= size; k++) {
				add(c[i][k], a[i][j] * b[j][k]);
			}
		}
	}
	return c;
}
Matrix pow(Matrix a, ll b) {
	Matrix ans;
	ans.E();
	while (b != 0) {
		if (b % 2 == 1) {
			ans = ans * a;
		}
		a = a * a;
		b = b / 2;
	}
	return ans;
}
int k, C[8][8];
char str[51];
void sub(ll & x, ll y) {
	x = (x - y + mod) % mod;
}
ll dp(int n) {
	size = n;
	Matrix trans0, trans1;
	for (int i = 0; i <= n; i++) {
		for (int j = 0; j <= n - i; j++) {
			if (j % 2 == 0) {
				add(trans0[i][i], C[n - i][j]);
			}
		}
	}
	for (int i = 0; i <= n; i++) {
		for (int j = 0; j <= n - i; j++) {
			for (int k = 0; k <= i; k++) {
				if ((j + k) % 2 == 0) {
					add(trans1[k][i], C[n - i][j] * C[i][k]);
				}
			}
		}
	}
	Matrix M;
	M.E();
	for (int i = 0; str[i] != '\0'; i++) {
		if (str[i] == '0') {
			M = trans0 * M;
		} else {
			M = trans1 * M;
		}
	}
	M = pow(M, k);
	return M[0][n];
}
int odd(int x) {
	return x % 2;
}
int even(int x) {
	return 1 - x % 2;
}
ll calc(ll a, int b) {
	ll ans = 1;
	for (int i = 0; i < b; i++) {
		ans = ans * a % mod;
		a = (a + mod - 1) % mod;
	}
	return ans;
}
ll pow(ll a, ll b) {
	ll ans = 1;
	while (b != 0) {
		if (b % 2 == 1) {
			ans = ans * a % mod;
		}
		a = a * a % mod;
		b = b / 2;
	}
	return ans;
}
ll f[8], h[8][8][8], g[8], fac[8];
int main() {
	int n;
	scanf("%d %d", &n, &k);
	scanf("%s", str);
	ll pow2k = 1;
	for (int i = 0; str[i] != '\0'; i++) {
		pow2k = pow2k * 2 % mod;
	}
	ll int_str = 0;
	for (int i = 0; str[i] != '\0'; i++) {
		int_str = (int_str * 2 + str[i] - '0') % mod;
	}
	ll R = 0;
	for (int i = 0; i < k; i++) {
		R = (R * pow2k + int_str) % mod;
	}
	for (int i = 0; i <= n; i++) {
		C[i][0] = 1;
		for (int j = 1; j <= i; j++) {
			C[i][j] = C[i - 1][j - 1] + C[i - 1][j];
		}
	}
	fac[0] = 1;
	for (int i = 1; i <= n; i++) {
		fac[i] = fac[i - 1] * i % mod;
	}
	for (int i = 0; i <= n; i++) {
		f[i] = dp(i);
	}
	h[0][0][0] = 1;
	for (int i = 1; i <= n; i++) {
		for (int j = 0; j <= i; j++) {
			for (int k = 0; j + k <= i; k++) {
				add(h[i][j][k], h[i - 1][j - 1][k]);
				add(h[i][j][k], h[i - 1][j + 1][k - 1] * (j + 1));
				add(h[i][j][k], h[i - 1][j - 1][k + 1] * (k + 1));
			}
		}
	}
	for (int i = 0; i <= n; i++) {
		g[i] = f[i];
		for (int j = 0; j < i; j++) {
			for (int k = 0; j + k <= i; k++) {
				sub(g[i], h[i][j][k] * g[j] % mod * calc(R - j, k) % mod);
			}
		}
	}
	printf("%lld", g[n] * pow(fac[n], mod - 2) % mod);
	return 0;
}
```
