## P3598

### 题意

求对于每一个 $1 \le t \le n$ 的 $\operatorname{lcm}(\sum\limits_{i=0}^{a_t}x^i)$。

### 标签

数学

### 做法

昂，一个不一样的做法。

首先 $\sum\limits_{i=0}^{a_t}x^i = \frac{x^{a_t + 1} - 1}{x - 1}$，所以由 $\operatorname{lcm}(\frac x d, \frac y d) = \frac {\operatorname{lcm}(x, y)} {d}$ 得原式为 $\frac{\operatorname{lcm}(x^{a_t + 1} - 1)} x - 1$。

先把所有的 $a_t$ 加上 $1$，问题就变成了求 $\operatorname{lcm}(x^{a_t + 1} - 1)$。直接求 $\operatorname{lcm}$ 不好求，考虑求 $\gcd$。进行辗转相除法：

$$
\begin{aligned}
\gcd(x ^ n - 1, x ^ m - 1) &= \gcd(x ^ n - 1 - x ^ {n - m}(x ^ m - 1), x ^ m - 1)\\
&= \gcd(x ^ n - 1 - x ^ n + x ^ {n - m}, x ^ m - 1)\\
&= \gcd(x ^ {n - m} - 1, x^m - 1)
\end{aligned}
$$

发现可以转变为指数上的辗转相减法，于是 $\gcd$ 就是 $x ^ {\gcd(n, m)} - 1$。

接下来考虑求 $\operatorname{lcm}$。

先证明一个公式 $\gcd(\operatorname{lcm}(x, y), z) = \operatorname{lcm}(\gcd(x, z), \gcd(y, z))$。

考虑每个质因子 $p$，设 $p$ 在 $x, y, z$ 中的幂次分别为 $a, b, c$，那么质因子 $p$ 对 $\gcd(\operatorname{lcm}(x, y), z)$ 的贡献就是 $\min(\max(a, b), c)$，对 $\operatorname{lcm}(\gcd(x, z), \gcd(y, z))$ 的贡献就是 $\max(\min(a, c), \min(b, c))$。

显然有 $\min(\max(a, b), c) = \max(\min(a, c), \min(b, c))$，于是质因子 $p$ 对左式和右式的贡献相等，等式自然成立。

又因为有 $\operatorname{lcm}(x, y) = \frac {xy} {\gcd(x, y)}$，所以有：

$$
\begin{aligned}
\operatorname{lcm}(a_1, a_2, \cdots, a_n) &= \operatorname{lcm}(\operatorname{lcm}(a_1, a_2, \cdots, a_{n - 1}), a_n)\\
&= \frac {\operatorname{lcm}(a_1, a_2, \cdots, a_{n - 1}) \cdot a_n} {\gcd(\operatorname{lcm}(a_1, a_2, \cdots, a_{n - 1}),a_n)}\\
&= \frac {\operatorname{lcm}(a_1, a_2, \cdots, a_{n - 1}) \cdot a_n} {\operatorname{lcm}(\gcd(a_1, a_n), \gcd(a_2, a_n), \cdots, \gcd(a_{n - 1},a_n))}
\end{aligned}
$$

于是这样就把一个规模为 $n$ 的问题转化成了两个大小为 $n - 1$ 的问题。但是直接这样做复杂度是 $O(2 ^ n)$ 的，明显过不去。考虑进行优化。

发现可以记忆化，不同的 $a$ 构成的相同的集合答案相同，所以可以对 $a$ 进行排序后进行记忆化。又发现相同的 $a$ 只会有一次贡献，因此可以进行 `unique` 后再进行剩余操作。

实践证明这个记忆化是十分强的。因为有记忆化的操作，并且这个搜索的过程会产生极大量的重复，发现对于每一个搜索的序列都具有 $\{\gcd(a_i, \gcd(a_t, a_{t + 1}, \cdots, a_n))\}$ 也即序列 $a$ 中每个数都与相同的后缀 $\gcd$ 取 $\gcd$ 的形式。后缀至多 $n$ 个，长度至多 $n$ 种，总共有 $O(n^2)$ 个序列，每种序列的操作都是 $O(L \log L)$ 的，其中 $L$ 为序列长度，所以最终复杂度是 $O(n ^ 3 \log n)$ 的，完全可过。

思路简单，代码短，复杂度正确，常数小，最优解，是非常优质的做法。

### 代码

```cpp
#include <time.h>
#include <math.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <iostream>
#include <algorithm>
#include <string>
#include <vector>
#include <queue>
#include <deque>
#include <map>
#include <set>
typedef long long lld;
using namespace std;
const int mod = 1e9 + 7;
lld x;
int n;
inline lld qpow(lld a, lld b, lld p) {
	lld ret = 1;
	for (; b; b >>= 1, a = a * a % p)
		if (b & 1) ret = ret * a % p;
	return ret;
}
int ans, cur;
map<vector<int>, int> mp;
inline int solve(vector<int> &a) {
	sort(a.begin(), a.end());
	a.erase(unique(a.begin(), a.end()), a.end());
	if (!a.size()) return 1;
	if (a.size() == 1) return qpow(x, a[0], mod) - 1;
	if (mp.count(a)) return mp[a];
	vector<int> b = a; b.pop_back(); int pre = solve(b);
	b.clear(); for (unsigned i = 0; i < a.size() - 1; ++ i) b.push_back(__gcd(a[i], a.back())); int res = solve(b);
	return mp[a] = 1ll * pre * (qpow(x, a.back(), mod) - 1) % mod * qpow(res, mod - 2, mod) % mod;
}
vector<int> a;
int main() {
	scanf("%lld%d", &x, &n);
	x %= mod;
	for (int i = 1, t; i <= n; ++ i) {
		scanf("%d", &t);
		++ t;
		a.push_back(t);
	}
	printf("%lld\n", (1ll * ((solve(a) % mod + mod) % mod) * qpow(x - 1, mod - 2, mod) % mod + mod) % mod);
}
```
