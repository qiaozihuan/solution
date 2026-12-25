> 对于一个排列 $p$，进行若干次删除。设对于每个点 $i$，离它左边最近的未删除的点下标为 $l$，右边最近的为 $r$，每次会同时删除所有满足 $p_i < p_l \land p_i < p_r$ 的点。给定序列 $a$，$a_i$ 表示 $i$ 点在第 $a_i$ 轮被删，如果 $a_i = 0$ 即为永远不会被删，$a_i = -1$ 即为不固定。问有多少种合法排列。

有一个性质，如果一个数是前缀最大值或者后缀最大值，那么一定不会被删。

我们可以考虑以这个为突破口。设 $pre_i$ 表示对于区间 $[1, i]$ 相对合法排列的方案数。同理，设 $suf_i$ 表示对于区间 $[i, n]$ 相对合法排列的方案数。

转移比较显然，枚举上一个前缀最大值在哪里即可。那么应该是：
$$
pre_i = \sum_{j \le i \land (a_j = -1 \lor a_j = 0)} pre_j \times g_{j+1, i} \times {i-1 \choose j-1} \\
suf_i = \sum_{j \ge i \land (a_j = -1 \lor a_j = 0)} suf_j \times g_{i, j-1} \times {n-i \choose n-j}
$$

现在问题是怎么求 $g_{i, j}$。考虑区间 dp，设 $dp_{i, j, t}$ 表示对于区间 $[i, j]$，假定 $p_{i-1} = p_{j+1} = INF$ 且区间恰好 $t$ 轮被删空的方案数。

转移比较简单，枚举区间内的最大值位置 $k$，则可以分成两个区间 $[i, k-1]$ 和 $[k+1, j]$，要求有其中一个区间恰好在第 $t-1$ 轮被删空，且 $p_k$ 应在第 $t$ 轮被删。

写成式子：
$$
dp_{i, j, t} = \sum_{k \in [i, j] \land (a_k = -1 \lor a_k = t)} \Bigg( \Big( \sum_{l < t-1}dp_{i, k-1, l} \times dp_{k+1, j, t-1} \Big) + \Big(dp_{i, k-1, t-1} \times  \sum_{l < t-2}dp_{k+1, j, l} \Big) \Bigg) \times {j - i \choose k - i}
$$

内部的求和可以前缀和优化掉。

那么，$g_{i, j} = \sum_{t} dp_{i, j, t}$。

最后求答案只需要枚举全局最大值位置 $i$ 即可：
$$
ans = \sum\limits_{i \in [1, n] \land (a_i = -1 \lor a_i = 0)} pre_{i-1} \times suf_{i+1} \times {n - 1 \choose i - 1}
$$

::::success[AC CODE]
```cpp
#include<iostream>
#include<cstring>
using namespace std;
const int N = 105;
using ll = long long;
const ll mod = 1e9+7;
ll a[N], dp[N][N][N], sum[N][N][N], tot[N][N], pre[N], suf[N];
ll c[N][N];
void init()
{
	ll i, j, n = N - 5;
	for(i = 0; i <= n; i++)
	{
		c[i][0] = 1;
		for(j = 1; j <= i; j++)
			c[i][j] = (c[i-1][j-1] + c[i-1][j]) % mod;
	}
}
int main()
{
	ll q, n, len, i, j, k, t, ans;
	cin >> q;
	init();
	while(q--)
	{
		cin >> n;
		for(i = 1; i <= n; i++)
			cin >> a[i];
		memset(dp, 0, sizeof(dp));
		memset(sum, 0, sizeof(sum));
		memset(tot, 0, sizeof(tot));
		memset(pre, 0, sizeof(pre));
		memset(suf, 0, sizeof(suf));
		for(i = 1; i <= n + 1; i++)
		{
			for(j = 0; j < i; j++)
			{
				tot[i][j] = dp[i][j][0] = 1;
				for(k = 0; k <= n; k++)
					sum[i][j][k] = 1;
			}
		}
		for(len = 1; len <= n - 2; len++)
		{
			for(i = 2, j = len + 1; j < n; i++, j++)
			{
				for(t = 1; t <= len; t++)
				{
					for(k = i; k <= j; k++)
					{
						if(a[k] != -1 && a[k] != t)
							continue;
						dp[i][j][t] = (dp[i][j][t] + dp[i][k-1][t-1] * sum[k+1][j][t-1] % mod * c[j-i][k-i] % mod) % mod;
						if(t >= 2)
							dp[i][j][t] = (dp[i][j][t] + sum[i][k-1][t-2] * dp[k+1][j][t-1] % mod * c[j-i][k-i] % mod) % mod;
					}
				}
				sum[i][j][0] = dp[i][j][0];
				for(t = 1; t <= n; t++)
					sum[i][j][t] = (sum[i][j][t-1] + dp[i][j][t]) % mod;
				tot[i][j] = sum[i][j][len];
			}
		}
		pre[0] = 1;
		for(i = 1; i <= n; i++)
		{
			for(j = 1; j <= i; j++)
			{
				if(a[j] != -1 && a[j] != 0)
					continue;
				pre[i] = (pre[i] + pre[j - 1] * c[i-1][j-1] % mod * tot[j + 1][i] % mod) % mod;
			}
		}
		suf[n+1] = 1;
		for(i = n; i; i--)
		{
			for(j = n; j >= i; j--)
			{
				if(a[j] != -1 && a[j] != 0)
					continue;
				suf[i] = (suf[i] + suf[j + 1] * c[n - i][n - j] % mod * tot[i][j - 1] % mod) % mod;
			}
		}
		ans = 0;
		for(i = 1; i <= n; i++)
		{
			if(a[i] != -1 && a[i] != 0)
				continue;
			ans = (ans + pre[i-1] * suf[i+1] % mod * c[n-1][i-1] % mod) % mod;
		}
		cout << ans << endl;
	}
	return 0;
 } 
``````
::::
