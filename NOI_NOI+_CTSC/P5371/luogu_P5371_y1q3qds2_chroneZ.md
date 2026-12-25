逆向考虑，我们可以将问题转化为，每次可以单点加 $3$ 或者给长为 $3$ 的子区间加 $1$，求最终能形成的序列 $f$ 的数量，要求 $\forall i \in [1, n], f_i \in [c_i, C]$。

先入手 $X = 0$ 的部分分。

此类问题一般会有一个方向是，建立一种策略，使得每种合法序列可以被一个唯一的操作序列产生，类似的如 CF1821F。

观察到 $3$ 次操作二等价于在 $3$ 个位置上进行操作一，因此可以钦定对相同区间执行操作二的数量位于 $[0, 2]$ 中。考虑只通过操作二能生成哪些序列，这样的序列满足，不存在一种含有操作一的操作序列，最终能形成这样的序列。这样，我们在所有“由操作二生成的序列”中进行若干次单点加 $3$，就可以唯一覆盖所有的合法序列了。

加 $3$ 是单点加，每个 $i$ 独立，因此可以考虑乘法原理。具体地，对一个给定的由操作二生成的序列 $f'$，其可以进一步生成的合法序列数为 $\prod (\lfloor \frac{C - f'_i}{3}\rfloor + 1)$，故可以考虑 DP。$f'_i$ 事实上只和 $i - 1, i - 2$ 上执行的操作二数量相关，因此设计状态 $g_{i, p, q}$ 表示考虑前 $i$ 项，第 $i$ 项和第 $i - 1$ 项上执行的操作二数分别为 $p, q$ 时的答案。转移细节较多，形式大致是 $g_{i, t, p} \gets \sum \limits_{q = 0} ^ 2 g_{i - 1, p, q} \times (\lfloor \frac{C - t - p - q}{3} \rfloor + 1)$。显然可以用一个 $9 \times 9 $ 的矩阵优化。答案即为 $f_{n, 0, 0}$。

回到 $X \neq 0$ 的情况，延续上方的思路，此时不过是增加了一个下界限制。只需要保证做完单点加 $3$ 的过程后满足下界限制即可。把序列分成若干段做就行了，每一个没有任何限制的段可以直接用矩阵转移，有限制的位置就特殊 DP 一下。

```cpp
#include <bits/stdc++.h>
using namespace std;
using i64 = long long;

constexpr int mod = 998244353;
inline int add(int x, int y) {return (x + y >= mod ? x + y - mod : x + y);}
inline int dec(int x, int y) {return (x - y < 0 ? x - y + mod : x - y);}
inline void ad(int &x, int y) {x = add(x, y);}
inline void de(int &x, int y) {x = dec(x, y);}

constexpr int K = 9;
struct Matrix {
	int a[K][K];
	Matrix() {memset(a, 0, sizeof a);}
	inline int* operator [] (int x) {return a[x];}
	inline friend Matrix operator * (Matrix x, Matrix y) {
		Matrix r;
		for(int i = 0; i < K; i++) {
			for(int k = 0; k < K; k++) {
				for(int j = 0; j < K; j++) {
					ad(r[i][j], 1ll * x[i][k] * y[k][j] % mod);
				}
			}
		}
		return r;
	}
};

inline Matrix qpow(Matrix a, i64 b) {
	Matrix r;
	for(int i = 0; i < K; i++) {
		r[i][i] = 1;
	}
	while(b) {
		if(b & 1) {
			r = r * a;
		}
		a = a * a; b >>= 1;
	}
	return r;
}

constexpr int N = 1000 + 10;
int f[N][3][3];
i64 a[N]; int c[N];

int main() {
	// freopen("card.in", "r", stdin);
	// freopen("card.out", "w", stdout);
	ios::sync_with_stdio(false); 
	cin.tie(nullptr); cout.tie(nullptr);
	
	i64 n; int C; cin >> n >> C;
	int m; cin >> m;
	for(int i = 1; i <= m; i++) {
		cin >> a[i] >> c[i];
	}
	if(a[m] != n) {
		a[++m] = n;
		c[m] = 0;
	}

	Matrix T; 
	for(int t = 0; t < 3; t++) {
		for(int p = 0; p < 3; p++) {
			for(int q = 0; q < 3; q++) {
				if(p + q + t > C) {
					continue;
				}
				int coef = (C - p - q - t) / 3 + 1;
				int x = t * 3 + p;
				int y = p * 3 + q;
				T[y][x] = coef;
			}
		}
	}
	Matrix F; F[0][0] = 1;
	// F = F * qpow(T, n);
	// cout << F[0][0] << "\n";

	i64 L = 0;
	for(int i = 1; i <= m; i++) {
		F = F * qpow(T, a[i] - L - 1);
		for(int p = 0; p < 3; p++) {
			for(int q = 0; q < 3; q++) {
				f[i - 1][p][q] = F[0][p * 3 + q];
			}
		}
		for(int t = 0; t < 3; t++) {
			if(a[i] >= n - 1 && t != 0) {
				continue;
			}
			for(int p = 0; p < 3; p++) {
				for(int q = 0; q < 3; q++) {
					if(p + q + t > C) {
						continue;
					}
					int it = p + q + t;
					if(it < c[i]) {
						it += (c[i] - it + 2) / 3 * 3;
					}
					if(it > C) {
						continue;
					}
					int coef = (C - it) / 3 + 1;
					ad(f[i][t][p], 1ll * f[i - 1][p][q] * coef % mod);
				}
			}
		}
		for(int p = 0; p < 3; p++) {
			for(int q = 0; q < 3; q++) {
				F[0][p * 3 + q] = f[i][p][q];
			}
		}
		L = a[i];
	}
	cout << F[0][0] << "\n";
}
```
