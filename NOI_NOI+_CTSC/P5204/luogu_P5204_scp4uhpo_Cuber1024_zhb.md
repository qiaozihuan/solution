## P5204 [USACO19JAN] Train Tracking 2 P

计数好题。

## 题意解析

对于一个序列 $a$，值域为 $[1, 10^9]$，给定一个正整数 $m$ 和序列 $q_{i \in [m, n]} = \min_{j = i - m + 1}^{i} a_j$（即滑动窗口），问原序列 $a$ 有多少种取值方法。$n \le 10^5$。

## 解法分析

为了方便处理，这里把 $q$ 的下标范围定为 $[m, n]$。

看到滑动窗口，自然想到对于相邻两项进行分析：

- 若 $q_i > q_{i-1}$，则 $a_{i - m} = q_{i-1}$；

- 若 $q_i < q_{i-1}$，则 $a_i = q_{i}$；

- 若 $q_i = q_{i-1}$，则我们什么也确定不了。

由于前两种情况都可以确定一些值，我们考虑以这些已知的点进行分段，对每一段进行 DP。

很显然，分段以后，每一段都满足一个性质：对应的 $q_i$ 都是相等的。记这个值为 $v$。

设 $dp_i$ 表示对于一个序列前 $i$ 个元素满足对应 $\forall q_x = v$ 的情况下的方案数。发现这样子对 $dp_{i < m}$ 不好转移，因此考虑更改状态。

设 $dp_i$ 表示**对于一个序列前 $i$ 个元素钦定 $a_i = v$ 且满足对应 $\forall q_x = v$ 的情况下的方案数**。由于暴力转移不可行，考虑容斥转移：

$$
dp_i = dp_{i-1} \times (10^9 - v + 1) - dp_{i - m - 1} \times (10^9 - v)^m [i - m - 1 \ge 0]
$$

这是容易证明的，就是将全部情况减去不满足条件的情况。

为了统计到 $a_n \neq v$ 的情况，我们取答案为 $dp_{n+1}$。

知道了每一段的方案数，我们只需要把每一段方案数乘起来就可以了。

::::success[AC CODE]

```cpp
#include<iostream>
#include<cstring>
using namespace std;
constexpr int N = 1e5+5;
using ll = long long;
constexpr ll mod = 1e9+7;
ll a[N];
ll dp[N];
ll m;
ll fpow(ll x, ll y)
{
	ll res = 1;
	while(y)
	{
		if(y & 1)
			res = res * x % mod;
		x = x * x % mod;
		y >>= 1;
	}
	return res;
}
ll fun(ll n, ll v)
{
	n++;
	memset(dp, 0, sizeof(dp));
	ll i, temp = fpow(v, m);
	dp[0] = dp[1] = 1;
	for(i = 2; i <= n; i++)
	{
		dp[i] = dp[i-1] * (v + 1) % mod;
		if(i - m - 1 >= 0)
			dp[i] = (dp[i] - temp * dp[i - m - 1] % mod + mod) % mod;
	}
	return dp[n];
}
int main()
{
	ll n, i, ans=1, last=0;
	cin >> n >> m;
	for(i = m; i <= n; i++)
		cin >> a[i];
	for(i = m+1; i <= n; i++)
	{
		if(a[i] != a[i-1])
		{
			if(a[i] > a[i-1])
			{
				ans = ans * fun(i - m - 1 - last, 1e9 - a[i-1]) % mod;
				last = i - m;
			}
			else
			{
				ans = ans * fun(i - 1 - last, 1e9 - a[i-1]) % mod;
				last = i;
			}
		}
	}
	if(last != n)
		ans = ans * fun(n - last, 1e9 - a[n]) % mod;
	cout << ans;
	return 0;
}

```

::::
