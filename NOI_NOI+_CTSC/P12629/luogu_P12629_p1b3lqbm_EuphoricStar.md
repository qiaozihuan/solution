令 $\texttt{B} = 0$，$\texttt{Y} = 1$，$\texttt{R} = 2$，则序列合法变为序列单调不降。

考虑期望转概率，枚举每个不合法状态，算到达它的概率。显然概率之和删了多少个有关。

也就是对于一个长为 $l$ 的不合法子序列，到达它的概率是 $\frac{l! (n - l)!}{n!}$。

问题转化为对所有 $i \in [1, n]$，求序列有多少个单调不降且长度为 $i$ 的子序列。

设 $f_{i, j, 0/1/2}$ 为当前选了 $j$ 个，子序列以 $0/1/2$ 结尾。

发现转移可以用生成函数刻画。考虑 $F_{i, 0/1/2}(x) = \sum\limits_{j \ge 0} f_{i, j, 0/1/2} x^j$，那么：

- $a_i = 0$，有 $F_{i, 0} = F_{i - 1, 0} (1 + x)$，$F_{i, 1} = F_{i - 1, 1}$，$F_{i, 2} = F_{i - 1, 2}$。
- $a_i = 1$，有 $F_{i, 0} = F_{i - 1, 0}$，$F_{i, 1} = F_{i, 0} x + F_{i, 1} (1 + x)$，$F_{i, 2} = F_{i - 1, 2}$。
- $a_i = 2$，有 $F_{i, 0} = F_{i - 1, 0}$，$F_{i, 1} = F_{i - 1, 1}$，$F_{i, 2} = F_{i, 0} x + F_{i, 1} x + F_{i, 2} (1 + x)$。

将 $F_{i, 0/1/2}$ 塞入一个向量，每个位置有一个 $3 \times 3$ 的矩阵，转移变成向量乘矩阵。

那么我们只用计算所有矩阵相乘即可。

直接分治，卷积用 NTT 优化，时间复杂度 $O(n \log^2 n)$。

```cpp
#include <bits/stdc++.h>
#define pb emplace_back
#define fst first
#define scd second
#define mkp make_pair
#define mems(a, x) memset((a), (x), sizeof(a))

using namespace std;
typedef long long ll;
typedef double db;
typedef unsigned long long ull;
typedef long double ldb;
typedef pair<ll, ll> pii;

const int maxn = 200100;
const ll mod = 998244353;

inline ll qpow(ll b, ll p) {
	ll res = 1;
	while (p) {
		if (p & 1) {
			res = res * b % mod;
		}
		b = b * b % mod;
		p >>= 1;
	}
	return res;
}

ll n, a[maxn], fac[maxn], ifac[maxn];
char s[maxn];

inline ll C(ll n, ll m) {
	if (n < m || n < 0 || m < 0) {
		return 0;
	} else {
		return fac[n] * ifac[m] % mod * ifac[n - m] % mod;
	}
}

typedef vector<ll> poly;
 
int r[maxn << 2];
 
inline void NTT(poly &a, int o) {
	int n = (int)a.size();
	for (int i = 0; i < n; ++i) {
		if (i < r[i]) {
			swap(a[i], a[r[i]]);
		}
	}
	for (int k = 1; k < n; k <<= 1) {
		ll wn = qpow(o ? 3 : qpow(3, mod - 2), (mod - 1) / (k << 1));
		poly pw(k);
		pw[0] = 1;
		for (int i = 1; i < k; ++i) {
			pw[i] = pw[i - 1] * wn % mod;
		}
		for (int i = 0; i < n; i += (k << 1)) {
			for (int j = 0; j < k; ++j) {
				ll x = a[i + j], y = pw[j] * a[i + j + k] % mod;
				a[i + j] = (x + y) % mod;
				a[i + j + k] = (x - y + mod) % mod;
			}
		}
	}
	if (!o) {
		ll inv = qpow(n, mod - 2);
		for (int i = 0; i < n; ++i) {
			a[i] = a[i] * inv % mod;
		}
	}
}
 
inline poly operator * (poly a, poly b) {
	NTT(a, 1);
	NTT(b, 1);
	int n = (int)a.size();
	for (int i = 0; i < n; ++i) {
		a[i] = a[i] * b[i] % mod;
	}
	NTT(a, 0);
	return a;
}
 
inline poly mul(poly a, poly b) {
	if (a.empty() || b.empty()) {
		return poly();
	}
	int n = (int)a.size() - 1, m = (int)b.size() - 1, k = 0;
	while ((1 << k) <= n + m) {
		++k;
	}
	for (int i = 1; i < (1 << k); ++i) {
		r[i] = (r[i >> 1] >> 1) | ((i & 1) << (k - 1));
	}
	poly A(1 << k), B(1 << k);
	for (int i = 0; i <= n; ++i) {
		A[i] = a[i];
	}
	for (int i = 0; i <= m; ++i) {
		B[i] = b[i];
	}
	poly res = A * B;
	res.resize(n + m + 1);
	return res;
}

inline poly operator + (const poly &a, const poly &b) {
	int n = (int)a.size() - 1, m = (int)b.size() - 1;
	poly res(max(n, m) + 1);
	for (int i = 0; i <= n; ++i) {
		res[i] = a[i];
	}
	for (int i = 0; i <= m; ++i) {
		res[i] = (res[i] + b[i]) % mod;
	}
	return res;
}

struct mat {
	poly a[3][3];
	mat() {
		for (int i = 0; i < 3; ++i) {
			for (int j = 0; j < 3; ++j) {
				poly().swap(a[i][j]);
			}
		}
	}
} A[maxn];

struct vec {
	poly a[3];
	vec() {
		for (int i = 0; i < 3; ++i) {
			poly().swap(a[i]);
		}
	}
};

inline mat operator * (const mat &a, const mat &b) {
	mat res;
	for (int k = 0; k < 3; ++k) {
		for (int i = 0; i < 3; ++i) {
			for (int j = 0; j < 3; ++j) {
				res.a[i][j] = res.a[i][j] + mul(a.a[i][k], b.a[k][j]);
			}
		}
	}
	return res;
}

inline vec operator * (const vec &a, const mat &b) {
	vec res;
	for (int i = 0; i < 3; ++i) {
		for (int j = 0; j < 3; ++j) {
			res.a[j] = res.a[j] + mul(a.a[i], b.a[i][j]);
		}
	}
	return res;
}

mat dfs(int l, int r) {
	if (l == r) {
		return A[l];
	}
	int mid = (l + r) >> 1;
	return dfs(l, mid) * dfs(mid + 1, r);
}

void solve() {
	scanf("%s", s + 1);
	n = strlen(s + 1);
	for (int i = 1; i <= n; ++i) {
		if (s[i] == 'B') {
			a[i] = 0;
		} else if (s[i] == 'Y') {
			a[i] = 1;
		} else {
			a[i] = 2;
		}
	}
	fac[0] = 1;
	for (int i = 1; i <= n; ++i) {
		fac[i] = fac[i - 1] * i % mod;
	}
	ifac[n] = qpow(fac[n], mod - 2);
	for (int i = n - 1; ~i; --i) {
		ifac[i] = ifac[i + 1] * (i + 1) % mod;
	}
	for (int i = 1; i <= n; ++i) {
		poly F(1), G(2), H(2);
		F[0] = G[1] = H[0] = H[1] = 1;
		for (int j = 0; j < 3; ++j) {
			A[i].a[j][j] = F;
		}
		if (a[i] == 0) {
			A[i].a[0][0] = H;
		} else if (a[i] == 1) {
			A[i].a[0][1] = G;
			A[i].a[1][1] = H;
		} else {
			A[i].a[0][2] = A[i].a[1][2] = G;
			A[i].a[2][2] = H;
		}
	}
	vec res;
	res.a[0] = poly(1, 1);
	res = res * dfs(1, n);
	ll ans = 0;
	for (int i = 1; i <= n; ++i) {
		ll x = 0;
		if (i < (int)res.a[0].size()) {
			x = (x + res.a[0][i]) % mod;
		}
		if (i < (int)res.a[1].size()) {
			x = (x + res.a[1][i]) % mod;
		}
		if (i < (int)res.a[2].size()) {
			x = (x + res.a[2][i]) % mod;
		}
		x = (C(n, i) - x + mod) % mod;
		ans = (ans + x * ifac[n] % mod * fac[i] % mod * fac[n - i]) % mod;
	}
	printf("%lld\n", ans);
}

int main() {
	int T = 1;
	// scanf("%d", &T);
	while (T--) {
		solve();
	}
	return 0;
}
```
