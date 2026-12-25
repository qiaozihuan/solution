不妨对于每一种最大面积求出方案数。设最大面积 $\le m$ 的方案数为 $f_m$，那么我们要求 $\sum_i i(f_i-f_{i-1})$ 即可。

先大致设 $dp_{i,j}$ 表示，处理到第 $i$ 列，目前的连通块大小为 $j$ 的情况。考虑转移：

1. 放在第 $0$ 行。此时若上一个是 $2$，连通块大小 $+2$。如果是 $1$，且上上个是 $0$，那么连通块大小 $+2$，否则连通块被结算，大小变为 $3$。
2. 放在第 $1$ 行。此时不管上一个是什么，连通块大小都会 $+1$。
3. 放在第 $2$ 行。和放在第 $0$ 行的情况类似。

这样我们只需要记录 $dp_{i,j,?0/?2/01/21}$，表示前两列的情况，就能完成转移。单次复杂度是 $\mathcal{O}(n^2)$ 的，需要对每种连通块大小做一遍，时间复杂度 $\mathcal{O}(n^3)$。

```cpp
#include <bits/stdc++.h>

using namespace std;

typedef long long ll;

const int MAXN = 3e2 + 10;
const int MAXM = 6e2 + 10;
const int mod = 998244353;

inline void cadd(int &x, int y) { x += y, x < mod || (x -= mod); }
inline void csub(int &x, int y) { x -= y, x < 0 && (x += mod); }

int T, n, dp[MAXN][MAXM][4];

char s[3][MAXN]; bool b[MAXN][3];

// 0,1,2,3:0,2,01,21

inline 
int calc(int m) {
	memset(dp, 0, sizeof dp);
	dp[1][2][0] = b[1][0];
	dp[1][2][1] = b[1][2];
	dp[1][1][2] = b[1][1];
	for (int i = 1; i < n; i++) {
		for (int j = 1; j <= i * 2 && j <= m; j++) {
			if (b[i + 1][0]) {
				cadd(dp[i + 1][j + 2][0], dp[i][j][1]);
				cadd(dp[i + 1][j + 2][0], dp[i][j][2]);
				if (j <= m) cadd(dp[i + 1][3][0], dp[i][j][3]);
			}
			if (b[i + 1][1]) {
				cadd(dp[i + 1][j + 1][2], dp[i][j][0]);
				cadd(dp[i + 1][j + 1][3], dp[i][j][1]);
			}
			if (b[i + 1][2]) {
				cadd(dp[i + 1][j + 2][1], dp[i][j][0]);
				if (j <= m) cadd(dp[i + 1][3][1], dp[i][j][2]);
				cadd(dp[i + 1][j + 2][1], dp[i][j][3]);
			}
		}
	}
	int ans = 0;
	for (int i = 1; i <= m; i++) {
		for (int j = 0; j < 4; j++) cadd(ans, dp[n][i][j]);
	}
	return ans;
}

int f[MAXM];

int main() {
	for (scanf("%*d%d", &T); T--; ) {
		scanf("%d%s%s%s", &n, s[0] + 1, s[1] + 1, s[2] + 1);
		for (int i = 1; i <= n; i++) {
			b[i][0] = s[0][i] != '0' && s[1][i] != '1' && s[2][i] != '1';
			b[i][1] = s[0][i] != '1' && s[1][i] != '0' && s[2][i] != '1';
			b[i][2] = s[0][i] != '1' && s[1][i] != '1' && s[2][i] != '0';
		}
		for (int i = 1; i <= n * 2; i++) f[i] = calc(i);
		for (int i = n * 2; i; i--) csub(f[i], f[i - 1]); int ans = 0;
		for (int i = 1; i <= n * 2; i++) ans = (ans + (ll)i * f[i]) % mod;
		printf("%d\n", ans);
	}
}
