## [题目传送门](https://www.luogu.com.cn/problem/P4308)
### 问题描述
- 一个 $n$ 个点 $m$ 条边的向图，每个点有一个权值，蚂蚁从某个点开始，初始体力为 $1$，没经过一条边，体力会变为原来的 $ρ (0 < ρ < l)$ 倍。
- 每经过一个点，会得到一个幸福值，为它当时的体力与该点权值 $w[i]$ 的乘积。
- 问：走过的路径中，幸福值之和最大是多少。
- 数据范围：$n \leq 100, m \leq 1000, ρ \leq 1 - 10 ^ 6, w[i] \leq 100$
-------
### 思路
因为只要走过一个点就会有幸福值，那么肯定是走的点越多越好。那么如何在代码中体现这种贪心的思想呢？

假如定义 $dp[i][j][k]$ 表示从 $i$ 走到 $j$ ，走了 $k$ 步的最大幸福值之和。

$dp$ 数组的更新类似于 $floyd$ 算法的方式转移状态。当 $ρ$ 小于某个精度时，因为不会影响总贡献，所以结束状态转移。

这样枚举的时间相对较长，那么怎么优化呢？此处就用到了倍增。定义 $dp[i][j][k]$ 为从 $i$ 走到 $j$，期间走了 $2 ^ k$ 步的最大幸福值。因为我们每次枚举 $k$，$ρ$ 都会变成自身的平方，缩小得很快，大大减小了时间复杂度。

-------
### 代码实现
```cpp
// 码风丑陋勿喷
#include <bits/stdc++.h>
#define ll long long
using namespace std;
const int maxn = 1e3 + 5;
int n, m, st;
double p, ans;
double f[maxn];
double dp[maxn][maxn][40];
int main() {
	ios :: sync_with_stdio(false);
	cin.tie(0);
	cout.tie(0);
	cin >> n >> m;
	for (int i = 1; i <= n; i++) {
		cin >> f[i];
	}
	cin >> st >> p;
	for (int i = 1; i <= n; i++) {
		for (int j = 1; j <= n; j++) {
			if (i == j) {
				continue;
			}
			for (int k = 0; k <= 35; k++) {
				dp[i][j][k] = -2e9;
			}
		}
	}
	for (int i = 1; i <= m; i++) {
		int u, v;
		cin >> u >> v;
		dp[u][v][0] = p * f[v];
	}
	for (int k = 1; k <= 35 and p > 1e-10; k++) {
		for (int l = 1; l <= n; l++) {
			for (int i = 1; i <= n; i++) {
				for (int j = 1; j <= n; j++) {
					dp[i][j][k] = max(dp[i][j][k], dp[i][l][k - 1] + dp[l][j][k - 1] * p);
					if (i == st) {
						ans = max(ans, dp[i][j][k]);
					}
				}
			}
		}
		p *= p;
	}
	cout << fixed << setprecision(1) << ans + f[st];
	return 0;
}
```
