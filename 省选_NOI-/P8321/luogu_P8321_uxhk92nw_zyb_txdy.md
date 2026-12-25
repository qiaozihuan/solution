提供一个直接上套路摁做的做法（？）

### 题意简述

给定两个长度为 $n$ 的序列 $a$ 和 $b$，令 $\pi$ 表示一个长度为 $n$ 的排列，求

$$\frac{1}{n!} \sum\limits_{\pi} \prod\limits_{i = 1}^{n} \min(a_i, b_{\pi_i})$$

显然 $\frac{1}{n!}$ 可以被当成一个常数的系数，因此题目等价于，给定序列 $a$ 和 $b$，对于 $b$ 的每种排列方式，定义其贡献为每一项与 $a$ 取 $\min$ 后所有项的积，求所有排列方式的贡献之和。

### solution

显然不好直接计数，于是考虑 dp。发现 dp 的一个比较难处理的问题是，求贡献必须用到 $b_i$ 的具体值，而选过的 $b_i$ 不能再选，所以貌似直接 dp 的话，必须要记录一个状态表示目前已选过的所有 $b_i$ 的集合，这就爆了。

考虑解决这种当前状态对未来产生影响的问题的技巧：贡献延迟。

由于 $a$ 数组是单调不升的，因此有且仅有 $\le a_i$ 的 $b$ 数组元素会对未来的状态产生影响，因此我们先不直接算 $\le a_i$ 的元素的贡献，而是在他们变得没有影响的那一刻再计算。

设 $f_{i, j}$ 表示考虑了前 $i$ 项，选择的 $\le a_i$ 的元素有 $j$ 个的贡献。为方便描述，我们说明一些在推转移式的过程中不难想到的事来辅助转移：

- 将 $b$ 数组从大到小排序。
- 定义 $p_i$ 表示 $\le a_i$ 的第一个 $b$ 数组元素的下标。
- 定义 $w_{l, r, k}$ 表示从 $b_l$ 到 $b_r$ 中不区分顺序地选出 $k$ 个元素的所有方案的贡献之和。这里的贡献表示所有选出的元素的乘积。

接下来考虑转移。枚举一个 $k$，并考虑 $f_{i - 1, k}$ 对 $f_{i, j}$ 的贡献。考虑按选择放到第 $i$ 个位置的 $b$ 数组元素的值进行分类讨论：

- 选了一个 $> a_i$ 的 $b$ 数组元素
  
  $f_{i, j} \leftarrow f_{i - 1, k} \times k^{\underline{k - j}} \times w_{p_{i - 1}, p_i - 1, k - j} \times (p_i - 1 - (i - 1 - j)) \times a_i$

  转移式中的四项系数分别表示：从 $\le a_{i - 1}$ 的元素中选出所有 $> a_i$ 的元素的方案数、选出的这些元素的贡献、当前位置的填法数量、当前位置的贡献。

- 选了一个 $\le a_i$ 的 $b$ 数组元素

  $f_{i, j} \leftarrow f_{i - 1, k} \times k^{\underline{k - j + 1}} \times w_{p_{i - 1}, p_i - 1, k - j + 1}$

  其中的两个系数仍然是算的 $\le a_{i - 1}$ 且 $> a_i$ 的元素的贡献。而当前位置填的数的贡献将会被延迟到后面计算。

直接实现这个做法是 $O(n^3)$ 的，无法通过，考虑优化。

考虑复杂度的瓶颈。首先是计算 $w$ 的部分，注意到有用的都是 $w_{p_{i - 1}, p_i - 1, ?}$ 的形式，因此考虑只计算这种形式的 $w$ 数组元素。定义 $w_{i, j}$ 替代原先的 $w_{p_i, p_{i + 1} - 1, j}$，时空复杂度均不难降为 $O(n^2)$。

接下来考虑计算 $f$ 的部分，瓶颈在于转移。考虑到，如果能将转移式的系数拆为分别只和转移式中的 $j$ 或 $k$ 有关，便可将系数分拆给 $f_{i - 1, k}$ 和 $f_{i, j}$，并进行类似前缀和的优化了。难拆的有两个：下降幂和 $w$。前者可以考虑写成形如 $\frac{k!}{j!}$ 的形式，并拆成 $k!$ 与 $\frac{1}{j!}$ 两项的技巧拆开，而后者则很难处理。于是瓶颈变成了做形如 $f_{i - 1, k} \times w_{i - 1, k - j} \rightarrow f_{i, j}$ 的事情。这是个卷积的形式，上多项式可能可以做到 $O(n^2 \log n)$，但是很难再进一步优化了，卡在这了。

实际上，考虑合法的 $k$ 必须满足 $k - j \le p_i - p_{i - 1}$，而 $\sum (p_i - p_{i - 1}) = n$，因此加上这个限制后，$\sum\limits_{i} \sum\limits_{k}$ 就是 $O(n)$ 的，乘上枚举 $j$ 的复杂度，总复杂度即 $O(n^2)$。

::::info[code]
```cpp line-numbers
#include <bits/stdc++.h>
#define ll long long

using namespace std;

constexpr int N = 5005, mod = 998244353;

static ll quick_pow(ll p, ll q) {
	ll res = 1;
	while (q) {
		if (q & 1) res = res * p % mod;
		p = p * p % mod;
		q >>= 1;
	}
	return res;
}
struct Z {
	int w;
 
	static int norm(int k) {
		if (k < 0) {
			k += mod;
		} else if (k >= mod) {
			k -= mod;
		}
		return k;
	}
	
	Z() : w(0) {}
	Z(ll x) : w(norm(x % mod)) {}
	
	ll inv() const {
		return quick_pow(w, mod - 2);
	}
	
	const Z operator-() const {
		return Z(-w);
	}
	const Z& operator++() {
		w = norm(w + 1);
		return *this;
	}
	const Z& operator--() {
		w = norm(w - 1);
		return *this;
	}
	
	const Z& operator+=(const Z& y) {
		w = norm(w + y.w);
		return *this;
	}
	const Z& operator-=(const Z& y) {
		w = norm(w - y.w);
		return *this;
	}
	const Z& operator*=(const Z& y) {
		w = 1ll * w * y.w % mod;
		return *this;
	}
 
	const Z& operator/=(const Z& y) {
		w = 1ll * w * quick_pow(y.w, mod - 2) % mod;
		return *this;
	}
	
	friend const Z operator+(Z x, const Z &y) {
		x += y;
		return x;
	}
	friend const Z operator-(Z x, const Z &y) {
		x -= y;
		return x;
	}
	friend const Z operator*(Z x, const Z &y) {
		x *= y;
		return x;
	}
	friend const Z operator/(Z x, const Z &y) {
		x /= y;
		return x;
	}
	
	friend bool operator<(const Z &x, const Z &y) {
		return x.w < y.w;
	}
	friend bool operator>(const Z &x, const Z &y) {
		return x.w > y.w;
	}
	friend bool operator==(const Z &x, const Z &y) {
		return x.w == y.w;
	}
	friend bool operator!=(const Z &x, const Z &y) {
		return x.w != y.w;
	}
	friend bool operator<=(const Z &x, const Z &y) {
		return x.w <= y.w;
	}
	friend bool operator>=(const Z &x, const Z &y) {
		return x.w >= y.w;
	}
 
	friend istream &operator>>(std::istream &is, Z &z) {
		ll x;
		is >> x;
		z = Z(x);
		return is;
	}
	friend ostream &operator<<(std::ostream &os, const Z &z) {
		return os << z.w;
	}
};

Z fac[N], inv[N], ifac[N];
void init(int n) {
	fac[0] = inv[1] = ifac[0] = 1;
	for (int i = 1; i <= n; ++i) fac[i] = fac[i - 1] * i;
	for (int i = 2; i <= n; ++i) inv[i] = (mod - mod / i) * inv[mod % i];
	for (int i = 1; i <= n; ++i) ifac[i] = ifac[i - 1] * inv[i];
}

Z C(int n, int m) {
	if (n < m || m < 0) return 0;
	return fac[n] * ifac[m] * ifac[n - m];
}

Z A(int n, int m) {
	if (n < m || m < 0) return 0;
	return fac[n] * ifac[n - m];
}

Z Lucas(int n, int m) {
	if (n < m) return 0;
	if (n < mod && m < mod) return C(n, m);
	return Lucas(n / mod, m / mod) * C(n % mod, m % mod);
}

int n;
int a[N], b[N], p[N];
Z g[N][N], w[N][N], f[N][N];

signed main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    cin >> n;
    for (int i = 1; i <= n; ++i) {
        cin >> a[i];
    }
    for (int i = 1; i <= n; ++i) {
        cin >> b[i];
    }

    init(n);
    sort(b + 1, b + n + 1, [](int x, int y) {
        return x > y;
    });
    p[0] = 1, p[n + 1] = n + 1;
    for (int i = 1, j = 1; i <= n; ++i) {
        while (b[j] > a[i]) {
            ++j;
        }
        assert(j <= n);
        p[i] = j;
    }
    for (int i = 0; i <= n; ++i) {
        memset(g[p[i] - 1], 0, sizeof(g[p[i] - 1]));
        g[p[i] - 1][0] = 1;
        for (int j = p[i]; j < p[i + 1]; ++j) {
            memset(g[j], 0, sizeof(g[j]));
            g[j][0] = 1;
            for (int k = 1; k <= j - p[i] + 1; ++k) {
                g[j][k] = g[j - 1][k] + g[j - 1][k - 1] * b[j];
            }
        }
        for (int j = 0; j <= p[i + 1] - p[i]; ++j) {
            w[i][j] = g[p[i + 1] - 1][j];
        }
    }

    f[0][0] = 1;
    for (int i = 1; i <= n; ++i) {
        for (int j = 0; j <= i; ++j) {
            for (int k = j; k <= i - 1 && k - j <= p[i] - p[i - 1]; ++k) {
                f[i][j] += f[i - 1][k] * A(k, k - j) * w[i - 1][k - j] * max(0, p[i] - 1 - (i - 1 - j)) * a[i];
            }
            for (int k = max(0, j - 1); k <= i - 1 && k - j <= p[i] - p[i - 1]; ++k) {
                f[i][j] += f[i - 1][k] * A(k, k - j + 1) * w[i - 1][k - j + 1];
            }
        }
    }

    Z ans = 0;
    for (int i = 0; i <= n; ++i) {
        ans += f[n][i] * fac[i] * w[n][i];
    }
    ans *= ifac[n];
    cout << ans << '\n';
    
    return 0;
}
// g++ sol.cpp -o sol -O2 -std=c++14 -Wall -Wextra -fsanitize=address && ./sol
```
::::
