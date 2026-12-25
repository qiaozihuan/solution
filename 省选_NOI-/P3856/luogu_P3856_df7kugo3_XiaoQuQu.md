一道萌萌题的双倍经验。

设 $f_{i,j,k}$ 表示从第一个字符串的 $i$ 位置开始，第二个字符串的 $j$ 位置开始，第三个字符串的 $k$ 位置开始，剩下的公共子序列的个数。

对于每个字符串，预处理 $nxt_{i,ch}$ 表示在 $i$ 之后，字符 $ch$ 第一次出现的位置，这个东西的预处理是简单的：

1. $s_{i+1}=ch$，有 $nxt_{i,ch}=i+1$；
2. $s_{i+1}\ne ch$，有 $nxt_{i,ch}=nxt_{i+1,ch}$。

如果当 $i$ 后无 $ch$ 字符，则认为 $nxt_{i,ch}=+\infty$。

这样，我们就可以很方便的转移，对于 $f_{i,j,k}$，枚举下一个相同的字符 $ch$，有 $f_{i,j,k}=\sum\limits_{ch}f_{nxt1_{i,ch},nxt2_{j,ch},nxt3_{k,ch}}$。

```cpp
const int MAXN = 155, inf = 1e18;
char s[4][MAXN];
int nxt[4][MAXN][26], dp[MAXN][MAXN][MAXN];

void mknxt(int x, int n) {
	for (int i = 0; i < 26; ++i) nxt[x][n][i] = inf;
	for (int i = n - 1; i >= 0; --i) {
		for (int j = 0; j < 26; ++j) nxt[x][i][j] = nxt[x][i + 1][j];
		nxt[x][i][s[x][i + 1] - 'a'] = i + 1;
	}
}

int dfs(int x, int y, int z) {
	if (dp[x][y][z]) return dp[x][y][z];
	int ret = 1;
	for (int i = 0; i < 26; ++i) {
		int p1 = nxt[1][x][i], p2 = nxt[2][y][i], p3 = nxt[3][z][i];
		if (p1 == inf || p2 == inf || p3 == inf) continue;
		ret = (ret + dfs(p1, p2, p3));
	}
	return dp[x][y][z] = ret;
}

void work() {
	for (int i = 1; i <= 3; ++i) cin >> (s[i] + 1);
	mknxt(1, strlen(s[1] + 1)); mknxt(2, strlen(s[2] + 1)); mknxt(3, strlen(s[3] + 1));
	cout << (dfs(0, 0, 0) - 1) << endl;
}
```
