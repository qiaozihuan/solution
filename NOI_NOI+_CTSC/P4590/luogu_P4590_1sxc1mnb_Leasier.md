- **dp 套 dp 的套路。**

在已知兑奖串的情况下，我们不难通过 dp 求出其与奖章串的 LCS 的。

注意到每向兑奖串加入一个字符，求 LCS 的 dp 只会更新一行的信息。

又注意到这一行中每个位置的差分要么是 $0$、要么是 $1$，考虑把差分压进状态，设 $dp_{i, S, j}$ 表示讨论到第 $i$ 个字符，求 LCS 的 dp 的当前行差分为 $S$，$j = 0/1/2$ 分别表示 `N`、`O`、`I` 的方案数。

转移时讨论一下 $j$ 的变化，$S$ 的变化就直接把真实 dp 数组解压出来转移一次即可。

时间复杂度为 $O(n 2^k)$，空状态剪枝即可通过。

代码：
```cpp
#include <stdio.h>

const int mod = 1e9 + 7;
int dp[7][32777][7], f[17], g[17], ans[17];
char s[17];

inline int max(int a, int b){
	return a > b ? a : b;
}

inline int trans(int n, int state, char ch){
	int ans = 0;
	for (int i = 1; i <= n; i++){
		f[i] = f[i - 1] + (state >> (i - 1) & 1);
	}
	for (int i = 1; i <= n; i++){
		g[i] = max(g[i - 1], f[i]);
		if (s[i] == ch) g[i] = max(g[i], f[i - 1] + 1);
	}
	for (int i = 1; i <= n; i++){
		if (g[i] != g[i - 1]) ans |= 1 << (i - 1);
	}
	return ans;
}

inline void add(int &x, int y){
	if ((x += y) >= mod) x -= mod;
}

int main(){
	int n, k, full, lst;
	scanf("%d %d", &n, &k);
	scanf("%s", &s[1]);
	full = (1 << k) - 1;
	lst = n & 1;
	dp[0][0][0] = 1;
	for (int i = 0; i < n; i++){
		int cur = i & 1, nxt = cur ^ 1;
		for (int j = 0; j <= full; j++){
			for (int k = 0; k <= 2; k++){
				dp[nxt][j][k] = 0;
			}
		}
		for (int j = 0; j <= full; j++){
			int p, q, r;
			if (dp[cur][j][0] != 0 || dp[cur][j][1] != 0 || dp[cur][j][2] != 0){
				p = trans(k, j, 'N');
				q = trans(k, j, 'O');
			}
			if (dp[cur][j][0] != 0 || dp[cur][j][1] != 0) r = trans(k, j, 'I');
			if (dp[cur][j][0] != 0){
				add(dp[nxt][p][1], dp[cur][j][0]);
				add(dp[nxt][q][0], dp[cur][j][0]);
				add(dp[nxt][r][0], dp[cur][j][0]);
			}
			if (dp[cur][j][1] != 0){
				add(dp[nxt][p][1], dp[cur][j][1]);
				add(dp[nxt][q][2], dp[cur][j][1]);
				add(dp[nxt][r][0], dp[cur][j][1]);
			}
			if (dp[cur][j][2] != 0){
				add(dp[nxt][p][1], dp[cur][j][2]);
				add(dp[nxt][q][0], dp[cur][j][2]);
			}
		}
	}
	for (int i = 0; i <= full; i++){
		int cnt = __builtin_popcount(i);
		for (int j = 0; j <= 2; j++){
			add(ans[cnt], dp[lst][i][j]);
		}
	}
	for (int i = 0; i <= k; i++){
		printf("%d\n", ans[i]);
	}
	return 0;
}
```
