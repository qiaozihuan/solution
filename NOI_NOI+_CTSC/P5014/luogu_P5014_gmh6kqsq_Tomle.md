首先思考一个前置问题，有 $n$ 个 $1$，$m$ 个 $-1$，将其排列，有多少种本质不同的排列方案，使其前缀和恒 $\ge 0$。

这个就是 [P1641](https://luogu.com.cn/problem/P1641)，答案是 $\binom{n+m}n-\binom{n+m}{n+1}$。简单证明一下：

- 算入不合法的方案共有 $\binom{n+m}n$ 种。
- 考虑容斥掉不合法的方案。我们发现，一种不合法的方案，其一定有一个前缀和 $=-1$ 的前缀。
- 将这个前缀的所有数取反，此时有 $(n+1)$ 个 $1$，$(m-1)$ 个 $-1$。
- 显然， 所有有 $(n+1)$ 个 $1$ 和 $(m-1)$ 个 $-1$ 的序列和不合法方案构成了双射。然后类似的，不合法方案为 $\binom{n+m}{n+1}$。

记上面的答案为 $f(n,m)$，下面要用到。

回到本题。

![](https://cdn.luogu.com.cn/upload/image_hosting/3xer0cul.png)

我们称类似于 $1\to 2$ 的边为 A 类边，$2\to 3$ 的边为 B 类边，$1\to 3$ 的边为 C 类边。

对于点 $u$，假设它是第 $(x+1)$ 行的第 $(y+1)$ 个数，那么从 $1$ 出发，需要经过 $x$ 个 A 或 C 类边，$y$ 个 B 或 C 类边。

在走的过程中，经过的 A 类边个数要不少于经过的 B 类边的个数。

考虑枚举走 $k$ 个 C 类边（$0\le k\le y$），则 A,B 类分别需要走 $x-k,y-k$ 个，方案数为 $f(x+y-2k,x-k)$。

由于 C 类边何时走是没有限制的，我们可以随意将他插入 A,B 类边的空隙里。利用插板法，易得方案数为 $\binom{x+y-k}k$。

整理一下：

$$
\sum_{i=0}^y\binom{x+y-k}k(\binom{x+y-2k}{x-k}-\binom{x+y-2k}{x-k+1})
$$

```cpp
#include <bits/stdc++.h>
using namespace std;

// const int N = ;
const int V = 2000005;
const int mod = 998244353;
typedef unsigned us;
typedef long long ll;
typedef unsigned long long ull;
typedef long double ld;
typedef pair <int, int> pii;
typedef vector <int> vi;
typedef vector <pii> vpi;
typedef vector <ll> vl;
template <class T> using pq = priority_queue <T>;
template <class T> using pqg = priority_queue <T, vector <T>, greater <T> >;

#define rep(i, a, b) for (int i = (a); i <= (b); ++i)
#define repr(i, a, b) for (int i = (a); i < (b); ++i)
#define per(i, a, b) for (int i = (a); i >= (b); --i)
#define perr(i, a, b) for (int i = (a); i > (b); --i)

#define fi first
#define se second
#define lb lower_bound
#define ub upper_bound
#define pb push_back

template <class T1, class T2> inline void ckmn(T1 &a, T2 b) { (a > b) && (a = b); }
template <class T1, class T2> inline void ckmx(T1 &a, T2 b) { (a < b) && (a = b); }

namespace IO {
	// char buf[1 << 23], *p1 = buf, *p2 = buf;
	// #define getchar() (p1 == p2 && (p2 = (p1 = buf) + fread(buf, 1, 1 << 21, stdin), p1 == p2) ? EOF : *p1++)
	template <class T> void rd(T &a, unsigned c = 0) {
		while (c = getchar(), c < 48 || c > 57);
		for (a = 0; c >= 48 && c <= 57; c = getchar()) a = (a << 3) + (a << 1) + (c ^ 48);
	}
	template <class T> void wrt(T x) { if (x > 9) wrt(x / 10); putchar(x % 10 ^ 48); }
} using IO::rd; using IO::wrt;

int fac[V], inv[V];

int qpw(int a, int b) {
	int R = 1;
	for (; b; b >>= 1) {
		if (b & 1) R = 1ll * R * a % mod;
		a = 1ll * a * a % mod;
	}
	return R;
}
inline int C(int n, int m) { return 1ll * fac[n] * inv[m] % mod * inv[n - m] % mod; }
void solve() {
	ll x; cin >> x;
	int y;
	rep(i, 1, 1e6) {
		if (x <= i) {
			y = i;
			break;
		} else x -= i;
	}
	x--, y--;
	// 注意，这里 x,y 和题解中是反着的
	int ans = 0;
	rep(i, 0, x) {
		ans = (ans + 1ll * C(x + y - i, i) * (C(x + y - 2 * i, y - i) - C(x + y - 2 * i, y - i + 1) + mod)) % mod;
	}
	wrt(ans), putchar(10);
}
int main() {
	rep(i, fac[0] = 1, 2e6) fac[i] = 1ll * fac[i - 1] * i % mod;
	inv[2000000] = qpw(fac[2000000], mod - 2);
	per(i, 2e6 - 1, 0) inv[i] = inv[i + 1] * (i + 1ll) % mod;
	int T = 1;
	if (1) rd(T);
	while (T--) solve();
}
```
