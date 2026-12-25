### 题目大意

有一个长度为 $n$ 的字符串，每一位只会是 $p$ 或 $j$。求一个最长子串，使得不管是从左往右还是从右往左取，都保证每时每刻已取出的 $p$ 的个数不小于 $j$ 的个数。

$1\le n \le 10^6$。

### 题目类型

线段树，并查集，二分，单调队列，深度优先搜索，最大字段和。

### 解题思路

显然 $p$ 为正贡献，可以先将字符串转化成 $1,-1$ 类型数组，$p$ 代表 $1$，$j$ 代表 $-1$。那么问题就转化成了求最长子段，使其任何一位的前缀和与后缀和的值都是非负数。

对于如何解决这个问题，题解区已经有不少优秀的解法，而这里要介绍的是似乎还未出现的解法：暴力搜索。

首先我们可以从头到尾做类似最大子段和的处理，定义起始点 $res$ 与前缀和 $sum$，遍历到第 $i$ 个点时，如果 $sum$ 非负，那么从 $res$ 到 $i$ 这一段都是前缀合法的，否则更新 $res$，同时将这一段拿出来，从后往前进行上述处理。这样一步一步搜索，直到前缀和与后缀和都合法的子段出现，记录答案。

本以为 $n=10^6$ 的情况会超时，没想到稍稍优化一下，总耗时 $44ms$，~~简直快的飞起~~，数据弱是一方面，可能也有某些小结论在里边吧。

### code

```cpp
#include <bits/stdc++.h>
#define ll int
using namespace std;
ll n, a = 0, b = 1, num[1000100];
ll ans = 0;
void find(ll l, ll r, ll k)
{
	if (k == 0)//从前往后遍历
	{
		ll res = r, sum = 0;
		for (int i = r; i >= l; i--)
		{
			if (sum < 0)
			{
				for (int j = i + 1; j <= res; j++)
					if (num[j] == 1)
					{
						find(j, res, b);
						break;
					}
				sum = 0;
				res = i;
			}
			sum += num[i];
		}

		if (res == r)
		{
			ans = max(ans, r - l + 1);
			return;
		}

		if (sum >= 0)
			find(l, res, b);
	}
	else//从后往前遍历
	{
		ll res = l, sum = 0;
		for (int i = l; i <= r; i++)
		{
			if (sum < 0)
			{
				for (int j = i - 1; j >= res; j--)
					if (num[j] == 1)
					{
						find(res, j, a);
						break;
					}
				res = i;
				sum = 0;
			}
			sum += num[i];
		}

		if (res == l)
		{
			ans = max(ans, r - l + 1);
			return;
		}
		if (sum >= 0)
			find(res, r, a);
	}
	return;
}
void solve()
{
	string s;
	cin >> n >> s;
	for (int i = 0; i < n; i++)
		if (s[i] == 'p')
			num[i] = 1;
		else
			num[i] = -1;
	ll l = 0, sum = 0;
	for (int i = 0; i < n; i++)
	{
		if (sum < 0)
		{
			find(l, i - 1, a);
			l = i;
			sum = 0;
		}

		sum += num[i];
	}
	find(l, n - 1, a);
	cout << ans << '\n';
	return;
}
int main()
{
	ios::sync_with_stdio(false);
	cin.tie(0);
	cout.tie(0);
	int t = 1;
	// cin >> t;
	while (t--)
	{
		solve();
	}
	return 0;
}
```
