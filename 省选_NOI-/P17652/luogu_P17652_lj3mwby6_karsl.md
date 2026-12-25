## 题目大意

平面上有 $n$ 个点，你需要选定一个点作为**初始点**，在 $0$ 时刻发出信号，并且以每秒 $1$ 个单位长度的速度均匀传播，也就是若两点距离为 $d$ 个单位长度，则信号会在其中一点发出 $d$ 秒后被另一个点接收到。

对于 $s$ 个**传播点**，在第一次收到信号同时开始发出信号，之后不再发送新的信号；对于其他点，不会产生任何行为。

原点处的会收到若干次信号，每次信号都由若干个点发出，现在给定了收到的信号次数 $k$，以及第 $i$ 次信号来源的发出点的数量 $c_i$。并且给定了每个点的坐标，求所有分配角色的方案数。

## 思路

两个点和初始点构成一个三角形，由于两边之和大于第三边，所以初始点发出的信号直接分别到达两个点的时间一定比绕另一个点到达该点的时间短，也就是说，对于每一个传播点，只会传播初始点的信号。

也就是说原点只能接收到来自初始点 $m$ 传播到一个点 $i$ 再到原点的信号，收到的时刻是 $\text{dist}_{m,i} + \text{dist}_{i,(0,0)}$，原点同时收到这两个信号说明这两个距离和相同，那我们把所有距离和存起来再把相同的放一起，问题就变成了，取 $k$ 个桶，使得取出来的桶中，第 $i$ 个桶有 $c_i$ 个的方案数。

这个计数 DP 的转移是简单的，见代码。

## 代码

```cpp
#include <bits/stdc++.h>
#define int long long
#define itim(x) ((x) * (x))

using namespace std;

const int N = 1005, Mod = 1e9 + 7;
const long double eps = 1e-9;

int n, k, c[15], b[N], x[N], y[N]; double d[N][N];
int C[N][N], dp[N][N];

void solve () {
	cin >> n >> k;
	for (int i = 1; i <= n; i ++) cin >> x[i];
	for (int i = 1; i <= n; i ++) cin >> y[i];
	for (int i = 1; i <= k; i ++) cin >> c[i];
	int ans = 0;
	for (int i = 1; i <= n; i ++) {
		for (int j = 1; j <= n; j ++) {
			double a = itim (x[i] - x[j]) + itim (y[i] - y[j]);
			double b = itim (x[j]) + itim (y[j]);
			d[i][j] = sqrtl (a) + sqrtl (b);
		}
		sort (d[i] + 1, d[i] + 1 + n);
		int cnt = 0;
		for (int j = 1; j <= n; j ++) b[j] = 0;
		d[i][0] = 2e18;
		for (int j = 1; j <= n; j ++) {
			if (fabs (d[i][j] - d[i][j - 1]) < eps) {
				b[cnt] ++;
			} else b[++ cnt] ++;
		}
		b[1] = 1;
		dp[0][0] = 1;
		for (int r = 1; r <= cnt; r ++) {
			for (int j = 1; j <= k; j ++) {
				(dp[r][j] = dp[r - 1][j]) %= Mod;
				if (b[r] >= c[j])
					(dp[r][j] += dp[r - 1][j - 1] * C[b[r]][c[j]] % Mod) %= Mod;
			}
		}
		(ans += dp[cnt][k]) %= Mod;
	}
	cout << ans << '\n';
}

signed main () {
	ios :: sync_with_stdio (false), cin.tie (0), cout.tie (0);
	for (int i = 0; i < N; i ++)
		C[i][0] = 1;
	for (int i = 1; i < N; i ++) {
		for (int j = 1; j <= i; j ++) {
			C[i][j] = (C[i - 1][j - 1] + C[i - 1][j]) % Mod;
		}
	}
	int TTT; cin >> TTT; while (TTT --)
	solve ();

	return 0;
}
```
