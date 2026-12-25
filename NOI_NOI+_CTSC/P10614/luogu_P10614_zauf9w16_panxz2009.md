[双倍经验](https://www.luogu.com.cn/problem/P4590)

首先考虑一个正常的 LCS 应该怎么求：

设 $f_{i,j}$ 表示 $S$ 串的前 $i$ 位与 $T$ 串的前 $j$ 位的最长公共子序列长度。
$$
f_{i,j} = 
\begin{cases}
\max(f_{i, j - 1}, f_{i - 1, j}) & S_i \ne T_j\\
f_{i,j} + 1 & S_i = T_j\\
\end{cases}
$$
从中可以发现一条重要性质：从 $f_{i, j - 1}$ 转移到 $f_{i, j}$，dp 值的差分数组只可能是 $0$ 或 $1$，且增量是 $1$ 时，就意味着当前位被选入 LCS 中。同时注意到 $1 \le |S| \le 15$，自然想到可以**状压**。

好，有点思路了！那我们先把 LCS 放一边，想想怎么计数。

一个想法是设 $f_{i, j}$ 表示考虑 $T$ 的前 $i$ 位，$S$ 的状态是 $j$。但是这样显然是会算重的。联想到上面的状压，可以考虑把第二维替换成 LCS 差分数组的状态。转移就是考虑 $T$ 的当前这一位上应该放什么字母。

```cpp
#include <bits/stdc++.h>
using namespace std;
bool f1;
const int maxn = 16, maxm = 1010, mod = 1e9 + 7;
char s[maxn];
const char tzx[5] = {'A', 'C', 'G', 'T'};
int n, m;
int f[maxm][1 << maxn], num[1 << maxn][5], ans[maxn];
int g[maxn], dp[maxn];
void fix(int &x, const int &y) {
	x += y;
	if(x >= mod) x -= mod;
}
int calc(int x) {
	int sum = 0;
	while(x) {
		if(x % 2 == 1) sum++;
		x /= 2;
	}
	return sum;
}
void solve() {
	scanf("%s", s + 1);
	scanf("%d", &m);
	n = strlen(s + 1);
	for(int i = 0; i < (1 << n); i++) {
		g[0] = 0;
		for(int j = 1; j <= n; j++) {
			g[j] = g[j - 1];
			if(i & (1 << (j - 1))) g[j]++;
		}
		for(int k = 0; k < 4; k++) {
			int tmp = 0;
			dp[0] = 0; 
			for(int j = 1; j <= n; j++) {
				if(s[j] == tzx[k]) dp[j] = g[j - 1] + 1;
				else dp[j] = max(dp[j - 1], g[j]);
				int d = dp[j] - dp[j - 1];
				tmp += (d << (j - 1));
			}
			num[i][k] = tmp;
		}
	}
	for(int i = 1; i <= m; i++) {
		for(int j = 0; j < (1 << n); j++) {
			f[i][j] = 0;
		}
	}
	f[0][0] = 1;
	for(int i = 1; i <= m; i++) {
		for(int j = 0; j < (1 << n); j++) {
			for(int k = 0; k < 4; k++) {
				fix(f[i][num[j][k]], f[i - 1][j]);
			}
		}
	}
	for(int i = 0; i <= n; i++) {
		ans[i] = 0;
	}
	for(int i = 0; i < (1 << n); i++) {
		fix(ans[calc(i)], f[m][i]);
	}
	for(int i = 0; i <= n; i++) {
		printf("%d\n", ans[i]);
	}
}
bool f2;
int main() {
//	printf("%.2lfMB\n", (&f1 - &f2) / 1024.0 / 1024.0);
	int T;
	scanf("%d", &T);
	while(T--) solve();
	return 0;
}
```
## 鸣谢
@[tongzhenxuan](https://www.luogu.com.cn/user/184615)
