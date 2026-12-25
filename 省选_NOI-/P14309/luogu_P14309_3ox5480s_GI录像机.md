:::warning[吐槽]
和 t1 一样只有细节的题，写得很不爽。
:::

## 思路

钦定点 $1$ 为根，如果没有交换操作且固定偶数个 $1$，那么显然优先配对在同一子树的 $1$ 更优。于是有 $dp_{u,0/1}$ 表示以 $u$ 为根的子树，当前子树还剩 $0/1$ 个 $1$ 没有配对的最优解。

交换操作相当于一次 $0$ 变 $1$ 的操作和一次 $1$ 变 $0$ 的操作，于是有 $dp_{u,0/1,0/1,0/1}$ 表示以 $u$ 为根的子树，当前子树还剩 $0/1$ 个 $1$ 没有配对，是否用过 $0$ 变 $1$，是否用过 $1$ 变 $0$ 的最优解。

最后是奇数个 $1$ 的情况，因为最后的一个 $1$ 不会配对，相当于 $0$，也就是又有一次 $1$ 变 $0$ 的操作。于是有 $dp_{u,0/1,0/1,0/1/2}$ 表示以 $u$ 为根的子树，当前子树还剩 $0/1$ 个 $1$ 没有配对，是否用过 $0$ 变 $1$，$1$ 变 $0$ 用过 $0/1/2$ 次的最优解。

于是就做完了，转移类似背包。

偶数个 $1$ 的情况答案是 $\min dp_{1,0,1,1}, dp_{1,0,0,0}$，因为自己和自己交换也是一种解。

类似地，奇数个 $1$ 的情况答案是 $\min dp_{1,0,1,2},dp_{1,0,0,1}$。

## 赛时代码

赛时石山代码，不推荐阅读。

由于这个入赛时没有想到奇数个 $1$ 的处理实质上就是多一次 $1$ 变 $0$，多开了一维，下面代码中的 $dp$ 数组是 $dp_{u,0/1,0/1,0/1,0/1}$，表示以 $u$ 为根的子树，是否用过交换操作赋予的 $1$ 变 $0$，是否用过 $0$ 变 $1$，当前子树还剩 $0/1$ 个 $1$ 没有配对，是否用过奇数个 $1$ 赋予的 $1$ 变 $0$。

```cpp
#include<bits/stdc++.h>
using namespace std;
int read() {
	int f = 1, x = 0;
	char c = getchar();
	while (c < '0' || c > '9') {
		if (c == '-')f = -1;
		c = getchar();
	}
	while (c >= '0' && c <= '9') {
		x = x * 10 + c - '0';
		c = getchar();
	}
	return f * x;
}
void write(long long x) {
	if (x < 0) {
		putchar('-');
		x = -x;
	}
	if (x > 9)write(x / 10);
	putchar(x % 10 + '0');
}
const int N = 1e6 + 10, MOD = 1e9 + 7, INF = 0x3f3f3f3f;
long long dp[N][2][2][2][2];
int c[N], head[N], tot, n, cnt;
struct Edge {
	int to, nxt, w;
} e[N << 1];
void add(int u, int v, int w) {
	e[++tot].to = v;
	e[tot].w = w;
	e[tot].nxt = head[u];
	head[u] = tot;
}
void dfs(int u, int fa) {
	memset(dp[u], INF, sizeof(dp[u]));
	dp[u][0][0][0][0] = 0;
	for (int i = head[u]; i; i = e[i].nxt) {
		int v = e[i].to;
		if (v == fa)continue;
		dfs(v, u);
		for (int lu = 1; lu >= 0; lu--)
			for (int ju = 1; ju >= 0; ju--)
				for (int ku = 1; ku >= 0; ku--) {
					long long rem1 = dp[u][ju][ku][0][lu], rem2 = dp[u][ju][ku][1][lu];
					dp[u][ju][ku][0][lu] = dp[u][ju][ku][1][lu] = 1e18;
					for (int lv = lu; lv >= 0; lv--)
						for (int jv = ju; jv >= 0; jv--)
							for (int kv = ku; kv >= 0; kv--) {
								dp[u][ju][ku][0][lu] = min(dp[u][ju][ku][0][lu], min(dp[u][ju - jv][ku - kv][0][lu - lv] + dp[v][jv][kv][0][lv], dp[u][ju - jv][ku - kv][1][lu - lv] + dp[v][jv][kv][1][lv] + e[i].w));
								dp[u][ju][ku][1][lu] = min(dp[u][ju][ku][1][lu], min(dp[u][ju - jv][ku - kv][1][lu - lv] + dp[v][jv][kv][0][lv], dp[u][ju - jv][ku - kv][0][lu - lv] + dp[v][jv][kv][1][lv] + e[i].w));
							}
					dp[u][ju][ku][0][lu] = min(dp[u][ju][ku][0][lu], min(rem1 + dp[v][0][0][0][0], rem2 + dp[v][0][0][1][0] + e[i].w));
					dp[u][ju][ku][1][lu] = min(dp[u][ju][ku][1][lu], min(rem2 + dp[v][0][0][0][0], rem1 + dp[v][0][0][1][0] + e[i].w));
				}
	}
	long long tmp[2][2][2][2];
	memset(tmp, INF, sizeof(tmp));
	if (c[u] == 1) {
		for (int j = 1; j >= 0; j--)
			for (int k = 1; k >= 0; k--) {
				tmp[j][k][0][1] = min(tmp[j][k][0][1], dp[u][j][k][0][0]);
				tmp[j][k][1][1] = min(tmp[j][k][1][1], dp[u][j][k][1][0]);
			}
		for (int j = 1; j >= 0; j--)
			for (int k = 1; k >= 0; k--)
				for (int l = 1; l >= 0; l--) {
					swap(dp[u][j][k][0][l], dp[u][j][k][1][l]);
					tmp[j][k][0][l] = min(tmp[j][k][0][l], dp[u][j][k][0][l]);
					tmp[j][k][1][l] = min(tmp[j][k][1][l], dp[u][j][k][1][l]);
				}
		for (int l = 1; l >= 0; l--) {
			tmp[1][1][0][l] = min(tmp[1][1][0][l], dp[u][0][1][1][l]);
			tmp[1][1][1][l] = min(tmp[1][1][1][l], dp[u][0][1][0][l]);
			tmp[1][0][0][l] = min(tmp[1][0][0][l], dp[u][0][0][1][l]);
			tmp[1][0][1][l] = min(tmp[1][0][1][l], dp[u][0][0][0][l]);
		}
	} else {
		for (int j = 1; j >= 0; j--)
			for (int k = 1; k >= 0; k--)
				for (int l = 1; l >= 0; l--) {
					tmp[j][k][0][l] = min(tmp[j][k][0][l], dp[u][j][k][0][l]);
					tmp[j][k][1][l] = min(tmp[j][k][1][l], dp[u][j][k][1][l]);
				}
		for (int l = 1; l >= 0; l--) {
			tmp[1][1][0][l] = min(tmp[1][1][0][l], dp[u][1][0][1][l]);
			tmp[1][1][1][l] = min(tmp[1][1][1][l], dp[u][1][0][0][l]);
			tmp[0][1][0][l] = min(tmp[0][1][0][l], dp[u][0][0][1][l]);
			tmp[0][1][1][l] = min(tmp[0][1][1][l], dp[u][0][0][0][l]);
		}
	}
	for (int j = 1; j >= 0; j--)
		for (int k = 1; k >= 0; k--)
			for (int l = 1; l >= 0; l--)
				for (int i = 1; i >= 0; i--)
					dp[u][i][j][k][l] = tmp[i][j][k][l];
}
signed main() {
	//freopen("match4.in", "r", stdin);
	//freopen("fibonacci.out", "w", stdout);
	n = read();
	for (int i = 1; i <= n; i++) {
		c[i] = read();
		if (c[i])cnt++;
	}
	for (int i = 1; i < n; i++) {
		int u = read(), v = read(), w = read();
		add(u, v, w), add(v, u, w);
	}
	dfs(1, 0);
	cnt = cnt & 1;
	write(min(dp[1][0][0][0][cnt], dp[1][1][1][0][cnt]));
	return 0;
}
```
