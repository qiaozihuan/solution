细节藏条件。

关注这句话**保证强化牌上的数字都大于 $1$**，直接标黑了，说明很重要。

经过手 Van\~ 后发现，最优的情况一定是把能强化的全部放了，但是至少留一张攻击。证明是简单的，注意到把一张最拉的攻击换成强化，在至少留一张攻击的情况下，当前的攻击总值最多减半，而强化连乘至少翻倍。

于是考虑枚举用了多少张强化牌。发现一个方案的贡献可以根据乘法原理拆分为强化的贡献和攻击的贡献。

问题转化为了求选 $x$ 张牌，求前 $k$ 大的累加或累积的和。

发现当 $x=k$ 的时候就是个普及组背包。对于前 $k$ 大，考虑枚举最小的加入的数，那么剩下的数只要比这个数更小就行了，且我们不关心这些数的值，所以可以直接用组合数计算。更一般的，由于我们要枚举最小加入的数，所以直接把数从大到小排序，那么背包加入的就是一段前缀，加完 $i$ 后存一下当前的背包就好了。

然后就做完了。

后注：事实上，存在 $1$ 的强化牌也是能做的，枚举 $1$ 的强化牌的数量，上述拆贡献和计算的过程本质上都是卷积，于是直接 NTT 可以在 $O(n^2\log n)$ 内实现。

```cpp
#include <bits/stdc++.h>
#define N 3010
#define mod 998244353
#define int long long
using namespace std;
int C[N][N];
int n, m, k;
int a[N], b[N];
int dp1[N][N], dp2[N][N], pre1[N], pre2[N];
int ans;
inline void Main()
{
	ans = 0;
	memset(dp1, 0, sizeof dp1);
	memset(dp2, 0, sizeof dp2);
	memset(pre1, 0, sizeof pre1);
	memset(pre2, 0, sizeof pre2);
	cin >> n >> m >> k;
	for (int i = 1; i <= n; i++) cin >> a[i];
	for (int i = 1; i <= n; i++) cin >> b[i];
	sort(a + 1, a + 1 + n, greater<int>());
	sort(b + 1, b + 1 + n, greater<int>());
	dp1[0][0] = pre1[0] = 1;
	for (int i = 1; i <= n; i++)
		for (int j = n; j; j--)
			dp1[i][j] = pre1[j - 1] * a[i] % mod, pre1[j] = (pre1[j] + dp1[i][j]) % mod;
	for (int i = 1; i <= n; i++)
		for (int j = n; j; j--)
			dp2[i][j] = (pre2[j - 1] + C[i - 1][j - 1] * b[i]) % mod, pre2[j] = (pre2[j] + dp2[i][j]) % mod;
	int res = 0, res2 = 0;
	for (int i = max(0ll, m - n); i <= min(n, m); i++)
	{
		if (i < k)
		{
			res = 0;
			for (int j = 1; j <= n; j++)
				res = (res + dp2[j][k - i] * C[n - j][m - k]) % mod;
			ans = (ans + res * pre1[i]) % mod;
		}
		else
		{
			res = 0;
			for (int j = 1; j <= n; j++) res = (res + b[j] * C[n - j][m - i - 1]) % mod;
			if (k == 1) res2 = C[n][i];
			else
			{
				res2 = 0;
				for (int j = 1; j <= n; j++)
					res2 = (res2 + dp1[j][k - 1] * C[n - j][i - k + 1]) % mod;
			}
			ans = (ans + res * res2) % mod;
		}
	}
	cout << ans << '\n';
}
signed main()
{
	for (int i = 0; i <= 3000; i++)
	{
		C[i][0] = 1;
		for (int j = 1; j <= i; j++) C[i][j] = (C[i - 1][j] + C[i - 1][j - 1]) % mod;
	}
	int t;
	cin >> t;
	while (t--) Main();
	return 0;
}
```
