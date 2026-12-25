记 $n+m$ 为 $s$，$a_i$ 和 $b_i$ 的值域为 $v$，$p$ 的值域为 $P$，$q$ 的值域为 $Q$。

需要一定的数论基础。先考虑 Subtask 5，此时分母为 $1$，有以下观察：

$0\le x<y\Rightarrow x\bmod y=x$

此时可以直接取一个大质数，在该质数的模意义下求解即可。除法可以直接转成逆元。

可以发现我们并不关心约分后的结果，只希望找到一个映射，使得映射后的答案 **便于计算** 且 **能对应到原式的唯一解**。还是考虑取一个大质数。设大质数为 $y$，观察到，$y\ge PQ$ 时是足够的，具体地：

$$y\ge PQ,\dfrac{p'}{q'}\equiv\dfrac{p}{q}\pmod y\Rightarrow\dfrac{p'}{q'}=\dfrac{p}{q}$$

其中，$1\le p,p'\le P$，$1\le q,q'\le Q$。证明不难，倒一倒值域即可。在该模意义下找到答案 $x$ 后，本质上是要解这样一个方程：

$$xq\bmod y\le P$$

可以用 BSGS 解决。取一个根号级别的 $B$，把 $q$ 拆成 $kB+l$，预处理出所有 $xkB\bmod y$ 和 $xl\bmod y$，合并的时候稍微讨论一下，设前面那个值为 $z_1$，后面那个值为 $z_2$，则有两种情况：

1. $z_1+z_2\le P$。

2. $y<z_1+z_2\le y+P$。

对于情况一直接取最小值，对于情况二需要排序二分。当然都是容易的。大整数乘法可以 `__int128` 草过去，复杂度为 $O(s+\sqrt{Q}\log{Q})$，可以通过。

```cpp
#include <bits/stdc++.h>

using namespace std;

// using fread
#define INPUT_OPTIMIZE

// using fwrite
//#define OUTPUT_OPTIMIZE

namespace IO {
	// by R_i.
}

using namespace IO;

typedef long long ll;
typedef __int128 lll;
typedef pair<lll, lll> plll;

const int MAXN = 6e4 + 10, B = 6e4;
const lll mod = 9000000000000000041ll;

inline 
lll qpow(lll b, lll p) {
	lll res = 1;
	for (; p; p >>= 1, b = b * b % mod) if (p & 1) res = res * b % mod;
	return res;
}

int n, m; ll tmp; lll p = 1, q = 1, x, y, z;

plll a[MAXN];

int main() {
	read(n, m, tmp);
	for (int i = 1; i <= n; i++) read(tmp), p = p * tmp % mod;
	for (int i = 1; i <= m; i++) read(tmp), q = q * tmp % mod;
	p = p * qpow(q, mod - 2) % mod, x = p;
	for (int i = 1; i < B; i++) a[i] = plll(x, i), x = (x + p) % mod;
	sort(a, a + B), y = p;
	for (ll i = 1, j; ; i += B) {
		if (y <= 3e9) return printf("%lld %lld", (ll)y, i), 0;
		j = lower_bound(a, a + B, plll(mod - y + 1, 0)) - a;
		if (j < B) {
			z = a[j].first + y - mod;
			if (z <= 3e9) return printf("%lld %lld", (ll)z, (ll)a[j].second + i), 0;
		}
		y = (y + x) % mod;
	}
}
```
