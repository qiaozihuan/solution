## [P3580 ZAL-Freight](https://www.luogu.com.cn/problem/P3580)

教练说这题才蓝（？

至少是我在模拟赛中第一次做出紫题……

## 思路

一个不难得到的思路是使用 dp。

在 dp 之前，我们可以先处理一下 $t_i$ 的值。

虽然题目中有给到 $t_i \le t_{i+1}$，事实上，$t_{i+1}$ 不能等于 $t_i$。所以，我们可以在输入 $t_i$ 的时候处理一下 $t_i \gets \max\{t_i, t_{i - 1} + 1\}$。

那么对于 dp，我们可以令 $f(i)$ 表示前 $i$ 辆列车完成一个循环的用时，且假定 $f(0) = 0$。那么 $f(i)$ 一定能表示为 $\min_{j = 0}^{i - 1}g(i, j)$，其中 $g$ 是一个转移方程。

那么，我们可以令 $g(i, j)$ 表示从 $f(j)$ 递推到 $f(i)$ 的用时。那么有

$$
g(i, j) = \max_{k = j + 1}^i\{k\text{ 能开始传的时间}\} + s + (i - j) + s - 1
$$

我们可以对它化简：

$$
g(i, j) = 2s - 1 + \max\{t_i, \max_{j = 0}^{i - 1}\{f(j) + i + j - 1\}\} + i - j
$$

注意到一个比较玄学的东西，就是 $f(j) \ge 2 + f(j - 1)$。要靠感官证明（？

那么我们定义一个所谓的斜率 $k(\text{something})$。

可以发现，$k(t_i) = 0$，并且有 $k(f(j)) \ge 2$。也就是说 $k(f(j) + i + j - 1) \ge 1$。那么，我们把 $\max\{t_i, f(j) + i - j - 1\} + i - j$ 画出来后一定是一个像 V 的东西。这个 V 的底端就是我们想要的。

注意到这个底端是在 $t_i$ 和 $f(j) + i - j - 1$ 非常接近的地方（如刚好大于或刚好小于）。那么我们可以用二分把这个东西算出来，把左右的值都更新一下就可以了。

最后的答案就是 $f(n)$，时间复杂度为 $O(n\log n)$

## 代码

```cpp
#include <iostream>
#include <algorithm>
using namespace std;

#define MAXN 1000006

using ll = long long;

ll dp[MAXN];

int n;

ll s;
ll t[MAXN];

int main()
{
	cin >> n >> s;
	for (int i = 1; i <= n; i++)
	{
		cin >> t[i];
		t[i] = max(t[i], t[i - 1] + 1);
		dp[i] = 1145141919810ll;
	}
	for (int i = 1; i <= n; i++)
	{
		// find the first j that dp[j] + i - j + 1 is greater than t[i]
		if (dp[i - 1] < t[i]) // it doesn't exist
		{
			dp[i] = t[i] + 2 * s;
		}
		else // it does
		{
			int l = 0, r = i - 1;
			while (l < r)
			{
				int m = (l + r) >> 1;
				if (dp[m] + i - m - 1 > t[i]) // this may be what I want
				{
					r = m;
				}
				else // this isn't
				{
					l = m + 1;
				}
			}
			dp[i] = dp[l] + 2 * (i - l - 1 + s);
			if (l)
			{
				dp[i] = min(dp[i], t[i] + 2 * s + i - l);
			}
		}
	}
	cout << dp[n] << endl;
}

```
