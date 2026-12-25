要做这题你首先至少得会 [帝国少女](/problem/P12391) 的 $60$ 分做法。

这题里面 $m=2$ 反而是简单的了。和帝国少女一样奇数位反转后，你发现：$k$ 对应的方案数总和一定是 $2\binom nk$。原因也很简单：若 $2k\not=n$，那么操作次数为 $k$ 的序列就是只有 $k$ 个 $1$ 或 $k$ 个 $2$ 的，否则若 $2k=n$，则所有 $\binom nk$ 个序列都有两种方案进行操作。直接算就好了。

考虑 $m>2$。在帝国少女中我们对同色段拆了贡献，这题也可以这么干。

直接 $dp_{i,j}$ 表示长度为 $i$ 最小次数是 $j$ 的方案数之和。抛开颜色不谈，只考虑段内修改的方案数，每次拼上去长度为 $l$ 的段。大致分为 $l$ 为奇数/偶数两种。

你会发现一些比较神秘的东西，因为偶数段修改是可以动到段头段尾的，而且可以在段中某个位置连续改两个……所以分个类。用 $dp_{i,j,0/1}$ 钦定最后一个位置是否在修改方案内。每次转移相当于枚举一个 $t$，枚举所有 $dp_{i-2t,j-t}$ 或 $dp_{i-2t+1,j-t}$，转移系数是 $t\times(m-1)^t$ 的形式。显然可以前缀和优化，时间复杂度 $O(n^2)$。

当然 std 的实现方式是把 $i$ 拆成 $2i'+0/1$ 了，这样转移的时候是一段连续的东西，会比较方便。

```cpp
#include <bits/stdc++.h>

using namespace std;

typedef long long ll;

const int MAXN = 5e3 + 10;
const int MAXM = 2.5e3 + 10;
const int mod = 1e9 + 7;

inline int add(int x, int y) { return x += y, x < mod ? x : x - mod; }
inline int del(int x, int y) { return x -= y, x < 0 ? x + mod : x; }
inline void cadd(int &x, int y) { x += y, x < mod || (x -= mod); }
inline void cdel(int &x, int y) { x -= y, x < 0 && (x += mod); }

inline 
int qpow(int b, int p) {
	int res = 1;
	for (; p; p >>= 1, b = (ll)b * b % mod) if (p & 1) res = (ll)res * b % mod;
	return res;
}

int p[MAXN], ip[MAXN], fac[MAXN], ifac[MAXN];

inline 
void init(int n, int m) {
	*p = 1;
	for (int i = 1; i <= n; i++) p[i] = (ll)p[i - 1] * (m - 1) % mod;
	ip[n] = qpow(p[n], mod - 2);
	for (int i = n; i; i--) ip[i - 1] = (ll)ip[i] * (m - 1) % mod;
	*fac = 1;
	for (int i = 1; i <= n; i++) fac[i] = (ll)i * fac[i - 1] % mod;
	ifac[n] = qpow(fac[n], mod - 2);
	for (int i = n; i; i--) ifac[i - 1] = (ll)ifac[i] * i % mod;
}

inline 
int c(int n, int m) {
	if (n < 0 || m < 0 || n < m) return 0;
	return (ll)fac[n] * ifac[m] % mod * ifac[n - m] % mod;
}

int n, m, dp[MAXM][MAXM][2][2], f[MAXM][2][2], g[MAXM][2][2];

int main() {
	scanf("%d%d", &n, &m), init(n + 1, m);
	if (m == 2) {
		for (int i = 0; i <= n / 2; i++) printf("%d ", add(c(n, i), c(n, n - i)));
		return 0;
	}
	for (int i = 1, x; i <= n; i++) {
		if (i & 1) dp[i / 2][i / 2][1][0] = (ll)p[i / 2] * m % mod;
		else {
			x = (ll)(i / 2 - 1) * p[i / 2 - 1] % mod * (m - 2) % mod;
			dp[i / 2][i / 2][0][0] = (ll)add(x, (ll)p[i / 2]) * m % mod;
			dp[i / 2][i / 2][0][1] = (ll)p[i / 2 - 1] * m % mod;
		}
	}
	for (int i = 1; i <= n; i++) {
		for (int j = 0, x, y; j <= i / 2; j++) {
			int u = i / 2;
			// odd 01010...
			if (i & 1) {
				x = (ll)f[u - j][0][0] * ip[n / 2 - u] % mod;
				cadd(dp[u][j][1][0], (ll)x * (m - 1) % mod);
				x = (ll)f[u - j][0][1] * ip[n / 2 - u] % mod;
				cadd(dp[u][j][1][0], (ll)x * (m - 2) % mod * (m - 1) % mod);
			} else if (j < u) {
				x = (ll)f[u - j - 1][1][0] * ip[n / 2 - u + 1] % mod;
				cadd(dp[u][j][0][0], (ll)x * (m - 1) % mod);
				x = (ll)f[u - j - 1][1][1] * ip[n / 2 - u + 1] % mod;
				cadd(dp[u][j][0][0], (ll)x * (m - 2) % mod * (m - 1) % mod);
			}
			// even 101010...
			x = (ll)f[u - j][i & 1][0] * ip[n / 2 - u + 1] % mod;
			cadd(dp[u][j][i & 1][0], (ll)x * (m - 2) % mod * (m - 1) % mod);
			x = (ll)f[u - j][i & 1][1] * ip[n / 2 - u + 1] % mod;
			cadd(dp[u][j][i & 1][0], (ll)x * ((ll)(m - 1) * (m - 2) % mod + 1) % mod * (m - 1) % mod);
			// even 010101...
			x = (ll)f[u - j][i & 1][0] * ip[n / 2 - u + 1] % mod;
			cadd(dp[u][j][i & 1][1], (ll)x * (m - 1) % mod);
			x = (ll)f[u - j][i & 1][1] * ip[n / 2 - u + 1] % mod;
			cadd(dp[u][j][i & 1][1], (ll)x * (m - 2) % mod * (m - 1) % mod);
			// even 010110...
			x = (ll)f[u - j][i & 1][0] * ip[n / 2 - u + 1] % mod;
			y = (ll)g[u - j][i & 1][0] * ip[n / 2 - u + 1] % mod;
			cdel(y, (ll)x * (n / 2 - u + 1) % mod);
			cadd(dp[u][j][i & 1][0], (ll)y * (m - 2) % mod * (m - 1) % mod);
			x = (ll)f[u - j][i & 1][1] * ip[n / 2 - u + 1] % mod;
			y = (ll)g[u - j][i & 1][1] * ip[n / 2 - u + 1] % mod;
			cdel(y, (ll)x * (n / 2 - u + 1) % mod);
			cadd(dp[u][j][i & 1][0], (ll)y * (m - 2) % mod * (m - 2) % mod * (m - 1) % mod);
			// upd
			cadd(f[u - j][i & 1][0], (ll)dp[u][j][i & 1][0] * p[n / 2 - u] % mod);
			cadd(f[u - j][i & 1][1], (ll)dp[u][j][i & 1][1] * p[n / 2 - u] % mod);
			cadd(g[u - j][i & 1][0], (ll)dp[u][j][i & 1][0] * p[n / 2 - u] % mod * (n / 2 - u) % mod);
			cadd(g[u - j][i & 1][1], (ll)dp[u][j][i & 1][1] * p[n / 2 - u] % mod * (n / 2 - u) % mod);
		}
	}
	for (int i = 0; i <= n / 2; i++) {
		printf("%d ", add(dp[n >> 1][i][n & 1][0], (ll)dp[n >> 1][i][n & 1][1] * (m - 1) % mod));
	}
}
```
