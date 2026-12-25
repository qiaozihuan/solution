首先，这个要求的答案，其实就是在所有情况下造成的伤害的总和。

首先不难发现，最终造成的伤害等于 **攻击牌点数之和** $\times$ **强化牌点数之积**。

我们考虑最后打出的 $k$ 张牌会长什么样。

由于强化牌的点数均 $>1$。因此在打出了一张最大的攻击牌后，再打攻击牌的效果肯定不如打强化牌好。

因此最终只有两种情况，一种是打出了 $1$ 张攻击牌和 $k-1$ 张强化牌，另一种是抽出的强化牌的数量小于 $k-1$，把强化牌全打出去后再打若干张攻击牌。

设 $f_{i,j,0/1}$ 表示在前 $i$ 大的强化牌中选了 $j$ 张，第 $i$ 张可能或一定选了的答案总和，$g_{i,j,0/1}$ 表示在前 $i$ 大的攻击牌中选了 $j$ 张，第 $i$ 张可能或一定选了的答案总和。

令强化牌的点数为序列 $a$，攻击牌的点数为序列 $b$。可以得出转移：

$$f_{i,j,0} = f_{i-1,j,0}+f_{i-1,j-1,0} \times a_i$$

$$f_{i,j,1} = f_{i-1, j-1, 0} \times a_i$$

$$g_{i,j,0} = g_{i-1,j,0}+g_{i-1,j-1,0} + \binom{i-1}{j-1} \times b_i$$

$$g_{i,j,1} = g_{i-1,j-1,0} + \binom{i-1}{j-1} \times b_i$$

接下来考虑第一种情况答案怎么统计：

设打出的强化牌中点数最小的为第 $i$ 张，打出的攻击牌是第 $j$ 张，枚举可得答案为：

$$\sum\limits_{i=0}^{n}\sum\limits_{j=1}^{n}f_{i,k-1,1}\times b_j\times\binom{2n-i-j}{m-k}$$

再考虑第二种情况怎么统计：

设抽出了 $i$ 张强化牌，打出的攻击牌中点数最小的为第 $j$ 张，枚举可得答案为：

$$\sum\limits_{i=0}^{k-2}f_{n,i,0}\sum\limits_{j=1}^{n}g_{j,k-i,1}\times\binom{n-j}{m-k}$$

递推预处理一下组合数，时间复杂度 $O\left(Tn^2\right)$。

代码：

```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;

int read()
{
	int f = 1;
	char c = getchar();
	while (!isdigit(c))
	{
	    if (c == '-') f = -1;
	    c = getchar();
    }
	int x = 0;
	while (isdigit(c))
	{
		x = x * 10 + c - '0';
		c = getchar();
	}
	return x * f;
}

int buf[15];

void write(int x)
{
	int p = 0;
	if (x < 0)
	{
	    putchar('-');
	    x = -x;
	}
	if (x == 0) putchar('0');
	else
	{
		while (x)
		{
			buf[++p] = x % 10;
			x /= 10;
		}
		for (int i = p; i >= 1; i--)
			putchar('0' + buf[i]);
	}
}

const int mod = 998244353;

int T, n, m, k, ans, a[3005], b[3005], C[3005][3005], f[3005][3005][2], g[3005][3005][2];

bool cmp(int X, int Y)
{
	return X > Y;
}

signed main()
{
	for (int i = 0; i <= 3000; i++)
		C[i][0] = C[i][i] = 1;
	for (int i = 2; i <= 3000; i++)
		for (int j = 1; j < i; j++)
			C[i][j] = (C[i - 1][j - 1] + C[i - 1][j]) % mod;
	T = read();
	while (T--)
	{
		ans = 0;
		n = read(), m = read(), k = read();
		for (int i = 1; i <= n; i++)
			a[i] = read();
		for (int i = 1; i <= n; i++)
			b[i] = read();
		sort(a + 1, a + n + 1, cmp);
		sort(b + 1, b + n + 1, cmp);
		f[0][0][1] = 1;
		for (int i = 0; i <= n; i++)
			f[i][0][0] = 1;
		for (int i = 1; i <= n; i++)
			for (int j = 1; j <= i; j++)
			{
				f[i][j][0] = (f[i - 1][j][0] + f[i - 1][j - 1][0] * a[i]) % mod;
				f[i][j][1] = f[i - 1][j - 1][0] * a[i] % mod;
				g[i][j][0] = (g[i - 1][j][0] + g[i - 1][j - 1][0] + C[i - 1][j - 1] * b[i]) % mod;
				g[i][j][1] = (g[i - 1][j - 1][0] + C[i - 1][j - 1] * b[i]) % mod;
			}
		for (int i = 0; i <= n; i++)
			for (int j = 1; j <= n; j++)
				ans = (ans + (f[i][k - 1][1] * b[j] % mod) * C[2 * n - i - j][m - k]) % mod;
		for (int i = 0; i <= k - 2; i++)
			for (int j = 1; j <= n; j++)
				ans = (ans + (f[n][i][0] * g[j][k - i][1] % mod) * C[n - j][m - k]) % mod;
		write(ans);
		putchar('\n');
	}
	return 0;
}

```
