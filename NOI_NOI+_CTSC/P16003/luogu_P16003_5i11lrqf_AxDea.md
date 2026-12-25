## P16003 [ICPC 2020 NAC] Editing Explosion

首先考虑两个字符串 $s, t$ 的「莱文斯坦距离」怎么求。

考虑 `dp`，设 $dp(i, j)$ 表示考虑了 $t$ 的前 $i$ 项和 $s$ 的前 $j$ 项，对应的距离大小。

那么有转移方程：
$$
dp(i, j) = \min(dp(i - 1, j) + 1, dp(i, j - 1) + 1, dp(i - 1, j - 1) + [t_i\neq s_j])
$$
设题目给的串是 $s$。我们可以发现，对于一个固定的 $i$，$dp(i, j) \le dp(i, j - 1) + 1$，然后猜测 $dp(i, j)\ge dp(i, j - 1) - 1$，这个反证一下，如果 $dp(i, j) + 1 < dp(i, j - 1)$，也就是说，对于 $s[1\dots j]$ 相对于 $s[1\dots j - 1]$ 多了一个字符，却比原来少了两次操作，这需要多的这一个字符和前面两个字符匹配才行，这很显然是错误的。

所以 $dp(i, j  - 1) - 1\le dp(i, j) \le dp(i, j - 1) + 1$。

然后考虑 `dp` 套 `dp`，具体参考[这个题](https://www.luogu.com.cn/problem/P4590)。

可以发现，$dp(i, 0) = i$，之后的 $dp(i, j) - dp(i, j - 1)$ 这个差分数组可以状压成三进制存储。

设 $f(i, state)$ 为满足最终 $dp(i, j)$ 的差分数组对应的三进制为 $state$ 的长为 $i$ 的字符串 $t$ 的个数。

然后直接转移即可。复杂度 $\mathcal O (n ^ 2|\Sigma| 3 ^ n)$。

```cpp
#define rep(i,s,t) for(int i=(s); i<(t); ++i)
#define forn(i,s,t) for(int i=(s); i<=(t); ++i)
#define form(i,s,t) for(int i=(s); i>=(t); --i)
mint f[21][M]; int dp[21], g[21];
int n, d; string s;
inline void solve() {
	cin >> s >> d;
	n = (int)s.size();
	int U = 1, st = 0;
	rep (_, 0, n) U *= 3;
	f[0][U - 1] = 1;
	mint ans = 0;
	forn (i, 0, n + d) rep (S, 0, U) if (f[i][S].r) {
		int tmp = S;
		dp[0] = i;
		rep (_, 0, n) {
			dp[_ + 1] = dp[_] + tmp % 3 - 1;
			tmp /= 3;
		}
		if (dp[n] == d) ans += f[i][S];
		if (i == n + d) continue ;
		g[0] = i + 1;
		for (char c = 'A'; c <= 'Z'; c ++ ) {
			forn (u, 1, n) 
				g[u] = min(min(dp[u], g[u - 1]) + 1, dp[u - 1] + (c != s[u - 1]));
			st = 0;
			form (u, n, 1) st = st * 3 + (g[u] - g[u - 1] + 1);
			f[i + 1][st] += f[i][S];
		}
	}
	cout << ans.r << '\n';
}
```
