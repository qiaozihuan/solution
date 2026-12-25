[题目传送门](https://www.luogu.com.cn/problem/P17388)
## 思路
首先考虑状压 DP。由于 $r \times c \le 400$，所以 $\min(r, c) \le 20$，将较短的这一条边状压，然后 DP，这样是 $\mathcal{O}(n4^n)$，枚举补集的子集可以做到 $\mathcal{O}(n3^n)$，其中 $n = \min(r, c)$。

考虑一个类似的 DP 方法：轮廓线 DP。因为点 $(i, j)$ 只会被这一行前面的部分和上一行后面的部分的这些点影响，即 $(i, 1) \sim (i, j)$ 和 $(i - 1, j) \sim (i - 1, n)$。将这两段取名为其轮廓，则设 $dp_{i, j, k, 0/1}$ 代表现在坐标为 $(i, j)$ 的格子的上方有没有开着的机器，且轮廓的开启状态为 $k$，其中 $k$ 被状压。那么 $(i, j)$ 能否被开启就取决于 $(i - 1, j)$ 和 $(i, j - 1)$ 的状态，而这两个点其中一个在轮廓中，另一个在 DP 状态中。

可以将 $(i, j)$ 滚掉，空间复杂度为 $\mathcal{O}(2^n)$，时间复杂度为 $\mathcal{O}(nm2^n)$，其中 $m = \max(r, c), n = \min(r, c)$。
## 代码
```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;

const int N = 405, M = (1 << 20) + 5, mod = 998244353;

struct node
{
	int cnt, val;
} dp[2][M][2];

node calc(node x, node y, int z)
{
	node tmp = {(int)-1e9, 0};
	y.cnt += z;
	if (y.cnt > x.cnt) tmp = y;
	else if (y.cnt == x.cnt) tmp.cnt = y.cnt, tmp.val = (x.val + y.val) % mod;
	else tmp = x;
	return tmp;
}

int n, m; 
int a[N][N], b[N][N];

int main()
{
	scanf("%d%d", &n, &m);
	for (int i = 1; i <= n; i++)
		for (int j = 1; j <= m; j++)
			scanf("%1d", &b[i][j]);
	if (n > m)
	{
		for (int i = 1; i <= n; i++)
			for (int j = 1; j <= m; j++)
				a[i][j] = b[i][j];
	}
	else
	{
		for (int i = 1; i <= n; i++)
			for (int j = 1; j <= m; j++)
				a[j][i] = b[i][j];
		swap(n, m);
	}
	for (int i = 0; i < 2; i++)
		for (int j = 0; j < (1 << m); j++)
			dp[i][j][0] = dp[i][j][1] = {(int)-1e9, 0};
	int cnt = 0;
	dp[0][0][0] = {0, 1};
	for (int i = 1; i <= n; i++)
	{
		for (int j = 1; j <= m; j++)
		{
			cnt ^= 1;
			for (int k = 0; k < (1 << m); k++)
			{
				dp[cnt][k][0] = dp[cnt][k][1] = {(int)-1e9, 0};
				if (a[i][j] == 0)
				{
					if (!((k >> (j - 1)) & 1))
					{
						dp[cnt][k][0] = calc(dp[cnt][k][0], dp[cnt ^ 1][k][1], 0);
						dp[cnt][k][0] = calc(dp[cnt][k][0], dp[cnt ^ 1][k][0], 0);
						dp[cnt][k][0] = calc(dp[cnt][k][0], dp[cnt ^ 1][k | (1 << (j - 1))][1], 0);
						dp[cnt][k][0] = calc(dp[cnt][k][0], dp[cnt ^ 1][k | (1 << (j - 1))][0], 0);
					}
				}
				else if (a[i][j] == 1)
				{
					if ((k >> (j - 1)) & 1)
					{
						dp[cnt][k][1] = calc(dp[cnt][k][1], dp[cnt ^ 1][k ^ (1 << (j - 1))][0], 1);
					}
					else
					{
						dp[cnt][k][0] = calc(dp[cnt][k][0], dp[cnt ^ 1][k][1], 0);
						dp[cnt][k][0] = calc(dp[cnt][k][0], dp[cnt ^ 1][k][0], 0);
						dp[cnt][k][0] = calc(dp[cnt][k][0], dp[cnt ^ 1][k | (1 << (j - 1))][1], 0);
						dp[cnt][k][0] = calc(dp[cnt][k][0], dp[cnt ^ 1][k | (1 << (j - 1))][0], 0);
					}
				}
				else
				{
					if ((k >> (j - 1)) & 1) dp[cnt][k][1] = calc(dp[cnt][k][1], dp[cnt ^ 1][k ^ (1 << (j - 1))][0], 0);
				}
			}
		}
		for (int k = 0; k < (1 << m); k++)
			dp[cnt][k][0] = calc(dp[cnt][k][0], dp[cnt][k][1], 0), dp[cnt][k][1] = {(int)-1e9, 0};
	}
	node ans = {(int)-1e9, 0};
	for (int i = 0; i < (1 << m); i++)
	{
		ans = calc(ans, dp[cnt][i][0], 0);
		ans = calc(ans, dp[cnt][i][1], 0);
	}
	printf("%d %d\n", ans.cnt, ans.val);
	return 0;
}
```
