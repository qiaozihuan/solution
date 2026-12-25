模拟赛的时候我坚信一个 $m$ 次多项式与 $1$ 次多（？）项式朴素相乘除是 $\mathcal {O} (m ^ 2)$ 的，因此虚空思考了 2+ 小时，我是人类吗。

不妨令 $a_i \leftarrow -a_i$，题目所求即为一个随机序列 $b_{1 \cdots m}$ 中每个数等概率的从 $a_i$ 中选取，求 $\frac {b_i} {d_i}$ 中位数的期望值。

我们考虑枚举最终中位数是某一个 $\frac {a_i} {d_j}$。首先解决存在多个 $\frac {a_i} {d_j}$ 相同的问题，把相同的分数打包一起处理不太好做，但我们给这些相同的分数任意钦定顺序即可，不难发现不影响答案。

令 $\frac {a_i} {d_j}$ 在所有 $n \times m$ 个分数中的排名为 $ord_{i,j} = k$，我们需要在剩下 $m - 1$ 个分数中再取恰好 $\frac {m - 1}2$ 个排名更大的分数。对于一个 $\frac {a_i}{d_j}$，我们令：

$$p_{j'} = \dfrac {\sum_{1 \leq i' \leq n} [ord_{i',j'} < k]}{n}$$

用生成函数刻画最终取了 $i,j$ 为中位数的概率为：

$$P_{i, j} = \frac 1n [x^{\frac {m - 1}2}] \prod_{j' \neq j} (p_{j'} \times x + (1 - p_{j'}))$$

对期望的贡献为 $\frac {a_i}{d_j} \times P_{i, j}$。问题转化为如何计算 $P_{i, j}$。考虑按 $ord_{i, j}$从小到大枚举维护多项式，发现每次会改变一个 $p_i \leftarrow p_i + \frac 1n$，对多项式的改变即为乘除一项式，朴素维护即为 $\mathcal {O} (nm^2)$。

其实本质上是退背包，完全没有必要生成函数。常数有点大。

```cpp
%:include <bits/stdc++.h>
using namespace std;

// 火车头

# define fi first
# define se second
using ll = long long;
using Pii = pair <int ,int>;
constexpr int N = 505;
constexpr int S = 2.5e5 + 5;
constexpr int Mod = 1e9 + 7;
int n, m, iv [N], a [N], d [N], cur [N];
Pii f [2][N], sor [S];

# define ADD(x, y) (((x) += (y)) >= Mod && ((x) -= Mod))
# define SUB(x, y) (((x) -= (y)) < 0 && ((x) += Mod))
il int qpow (int base, int p) {
	int tmp = 1;
	for (; p; p >>= 1) {
		if (p & 1) tmp = 1LL * tmp * base % Mod;
		base = 1LL * base * base % Mod;
	}
	return tmp;
}
il int inv (int x) { return qpow (x, Mod - 2); }

namespace poly {
	constexpr int Z = N;
	int arr [Z], sz;

	void init () { arr [0] = 1, sz = ::m; }
	il void mul (int p, int q) {
		// mul (p * x + q)
		int tmp = 0;
		for (int i = 0; i <= sz; i++) {
			ADD (tmp, 1LL * arr [i] * q % Mod);
			int res = arr [i]; arr [i] = tmp;
			tmp = 1LL * res * p % Mod;
		}
	}
	il void div (int p, int q) {
		// div (p * x + q)
		int tmp = arr [sz], ip = inv (p);
		for (int i = sz; i; i--) {
			int res = arr [i - 1], v = 1LL * tmp * ip % Mod;
			arr [i - 1] = v, SUB (res, 1LL * v * q % Mod), tmp = res;
		}
		arr [sz] = 0;
	}

	// DEBUG
	void print () {
		for (int i = 0; i <= sz; i++) fprintf (stderr, "%d%c", arr [i], "\n " [i < sz]);
	}
}

int main ( /* QAQ */ ) {
	cin >> n >> m;
	for (int i = 1; i <= n; i++) iv [i] = inv (i);
	for (int i = 1; i <= n; i++) cin >> a [i], a [i] = -a [i];
	for (int i = 1; i <= m; i++) cin >> d [i];
	for (int i = 1, k = 0; i <= n; i++) for (int j = 1; j <= m; j++) sor [++k] = { i, j };
	sort (sor + 1, sor + 1 + n * m, [] (const Pii& x, const Pii& y) {
		ll vx = 1LL * a [x.fi] * d [y.se], vy = 1LL * a [y.fi] * d [x.se];
		if (vx == vy) return x.fi == y.fi ? (x.se < y.se) : (x.fi < y.fi);
		return vx < vy;
	});

	int ans = 0; poly :: init ();
	for (int i = 1; i <= m; i++) poly :: mul (1, 0);
	// poly :: print ();
	for (int i = 1; i <= n * m; i++) {
		int loc = sor [i].se;
		int p = 1LL * cur [loc] * iv [n] % Mod;
		int q = 1LL * (n - cur [loc]) * iv [n] % Mod;
		poly :: div (q, p);
		// poly :: print ();
		int od = 1LL * poly :: arr [m - 1 >> 1] * iv [n] % Mod;
		int k = 1LL * a [sor [i].fi] * inv (d [sor [i].se]) % Mod;
		ADD (ans, 1LL * od * k % Mod);
		++cur [loc], ADD (p, iv [n]), SUB (q, iv [n]);
		poly :: mul (q, p);
		// poly :: print ();
	}
	cout << ans << '\n';
	fprintf (stderr, "%.3lf second (s)\n", 1. * clock () / CLOCKS_PER_SEC);
	return 0;
}
```
