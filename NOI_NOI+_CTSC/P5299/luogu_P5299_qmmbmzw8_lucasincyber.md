[题目传送门](https://www.luogu.com.cn/problem/P5299)
## 思路
下文令 $a$ 为强化牌的数组，$b$ 为攻击牌的数组。

首先观察公式，我们会发现答案是 $ans \times \binom{2n}{m}$，而 $ans = \dfrac{sum}{\binom{2n}{m}}$，其中 $sum$ 为方案数之和。所以实际上要求的是所有方案之和。

先考虑一个子问题：如果已经选好了需要打出 $x$ 攻击牌和 $y$ 张强化牌，用什么策略打出才能使答案最优。这个问题的答案是显然的：先打出所有强化牌，再打出所有攻击牌一定最优，因为这样会使尽可能多的攻击牌被强化。我们会发现，这样的答案是强化牌的乘积再去乘上攻击牌之和。

因为 $x > 1$，所以在有一张攻击牌被保留的情况下，应该尽可能先打出强化牌，最后再打出那张攻击牌。

由于两种牌按从大到小的顺序打出一定不劣，所以先将 $a, b$ 从大到小排序。设 $dp_{i, j, 0/1}$ 代表在前 $i$ 张攻击牌中，打出了 $j$ 张，且没打出/打出了第 $i$ 张时，所有方案的乘积之和。这个转移是显然的，即：
$$
dp_{i, j, 0} = dp_{i - 1, j, 0} + dp_{i - 1, j, 1} \\
dp_{i, j, 1} = b_i(dp_{i - 1, j - 1, 0} + dp_{i - 1, j - 1, 1})
$$
设 $f_{i, j, 0/1}$ 代表在前 $i$ 张强化牌中，打出了 $j$ 张，且没打出/打出了第 $i$ 张时，所有方案的总和之和。这里 $f_{i, j, 0}$ 是好转移的，$f_{i, j, 0} = f_{i - 1, j, 0} + f_{i - 1, j, 1}$，重点考虑 $f_{i, j, 1}$ 怎么转移。

我们发现，如果选了 $i$，则需要在剩下的 $i - 1$ 个数中选择 $j - 1$ 个数。考虑将前 $i - 1$ 个数和第 $i$ 个数分开计算。我们发现，前 $i - 1$ 个数中选择 $j - 1$ 个数的贡献就是 $f_{i - 1, j - 1, 0} + f_{i - 1, j - 1, 1}$。而第 $i$ 个数的贡献就是会选到它的方案数乘它的数值大小，即 $\binom{i - 1}{j - 1} \times a_i$。综上：
$$
f_{i, j, 1} = f_{i - 1, j - 1, 0} + f_{i - 1, j - 1, 1} + \binom{i - 1}{j - 1} \times a_i
$$
接着考虑统计答案。枚举抽到的强化牌的数量 $i$：

1. 当 $i < k$ 时：此时可以打出所有强化牌，并且还需要选择 $k - i$ 张攻击牌。因为一共需要抽到 $m$ 张牌，而强化牌一定全部用完，所以剩下的 $m - i - (k - i) = m - k$ 张牌一定全为攻击牌，且不会被打出去。这种情况下，答案为：

$$
(\sum_{j = 1}^n dp_{j, i, 1}) \cdot (\sum_{j = 1}^n (f_{j, k - i, 1} \cdot \binom{n - j}{m - k}))
$$
2. 当 $i \ge k$ 时：此时会打出 $k - 1$ 张强化牌和一张攻击牌。此时还会剩下 $i - k + 1$ 张强化牌和 $m - i - 1$ 张攻击牌可以随意选。答案为：

$$
(\sum_{j = 1}^n (dp_{j, k - 1, 1} \cdot \binom{n - j}{i - k + 1})) \cdot (\sum_{j = 1}^n (f_{j, 1, 1} \cdot \binom{n - j}{m - i - 1}))
$$
时间复杂度 $\mathcal{O}(n^2)$。
## 代码
```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;

const int N = 3005, mod = 998244353;

int t, n, m, k;
int a[N], b[N], c[N][N], dp[N][N][2], f[N][N][2];

void init()
{
	c[0][0] = 1;
	for (int i = 1; i <= 3000; i++)
	{
		c[i][0] = 1;
		for (int j = 1; j <= i; j++)
			c[i][j] = (c[i - 1][j] + c[i - 1][j - 1]) % mod;
	}
}

bool cmp(int x, int y)
{
	return x > y;
}

void solve()
{
	scanf("%lld%lld%lld", &n, &m, &k);
	for (int i = 1; i <= n; i++)
		scanf("%lld", &a[i]);
	for (int i = 1; i <= n; i++)
		scanf("%lld", &b[i]);
	sort(a + 1, a + n + 1, cmp);
	sort(b + 1, b + n + 1, cmp);
	for (int i = 0; i <= n; i++)
		for (int j = 0; j <= n; j++)
			dp[i][j][0] = dp[i][j][1] = f[i][j][0] = f[i][j][1] = 0;
	for (int i = 0; i <= n; i++)
		dp[i][0][0] = 1;
	for (int i = 1; i <= n; i++)
	{
		for (int j = 1; j <= i; j++)
		{
			dp[i][j][0] = (dp[i - 1][j][0] + dp[i - 1][j][1]) % mod;
			dp[i][j][1] = a[i] * (dp[i - 1][j - 1][0] + dp[i - 1][j - 1][1]) % mod;
		}
	}
	for (int i = 1; i <= n; i++)
	{
		for (int j = 1; j <= i; j++)
		{
			f[i][j][0] = (f[i - 1][j][0] + f[i - 1][j][1]) % mod;
			f[i][j][1] = (f[i - 1][j - 1][0] + f[i - 1][j - 1][1] + c[i - 1][j - 1] * b[i]) % mod;
		}
	}
	int ans = 0;
	for (int i = 0; i <= min(n, m); i++)
	{
		int sum1 = 0, sum2 = 0;
		if (i < k)
		{
			for (int j = 1; j <= n; j++) sum1 = (sum1 + dp[j][i][1]) % mod;
			for (int j = 1; j <= n; j++) sum2 = (sum2 + f[j][k - i][1] * c[n - j][m - k] % mod) % mod;
		}
		else
		{
			for (int j = 1; j <= n; j++) sum1 = (sum1 + dp[j][k - 1][1] * c[n - j][i - k + 1] % mod) % mod;
			for (int j = 1; j <= n; j++) sum2 = (sum2 + f[j][1][1] * c[n - j][m - i - 1] % mod) % mod;
		}
		if (i == 0 || k == 1) sum1 = c[n][i];
		ans = (ans + sum1 * sum2 % mod) % mod;
	}
	printf("%lld\n", ans);
}

signed main()
{
	init();
	scanf("%lld", &t);
	while (t--) solve();
	return 0;
}
```
