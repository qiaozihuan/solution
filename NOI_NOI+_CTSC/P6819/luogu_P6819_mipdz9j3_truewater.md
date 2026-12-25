根据操作推性质，首先把除掉末尾后的 0 的元素相同的分成一组，容易发现组之间互不影响。

考虑转化给定的问题到我们熟悉的问题上：题目的操作意味着：$x 2^p \oplus x$，每次操作的自由元有 $x$ 和 $p$，那么可以转化成每组数都是其 $p$ 的 nim 游戏。将选取 $p$ 的过程表示成取石子，对着 $x 2^p$ 到 $x$ 操作的过程可以转化成 $x=x-p$。由于异或的性质（如果 $x-p$ 本来就存在，这两个数同时删除与同时保留不影响 SG 值），可以构造出双射。（这一步也可以打表）。

先拆贡献，设 $f(x)$ 表示 $x$ 下末尾 0 的个数，答案即是 $\oplus_{i=1}^n f(i)$，对这个东西再拆，考虑满足 $f(i)=j$ 的个数有 $\lfloor \frac{n}{2^j}\rfloor-\lfloor \frac{n}{2^{j+1}}\rfloor$ 个，我们只需要考虑这个东西的奇偶性，手玩一下可发现这个东西取决于 $n$ 的第 $j$ 位和第 $j+1$ 位是否相同。

然后随便二分一下 $mid$，找出小于 $mid$ 的合法数量，数位 dp 一下即可，设 $dp_{i,j,fl1,fl2}$ 表示满足当前前 $i$ 位，异或和为 $j$，前一位填的 $fl1$，当前是否顶着 mid 的上界，这样我们就得到了一个 $O(\log^3 ans)$ 的做法。

但是模拟赛题面搬的是多测+$k \le 10^{15}$，3 log 看起来就没道理能过，考虑优化数位 dp，利用异或的性质，令 $j$ 的贡献是 $j\oplus (j-1)$，这样如果前后相同就会抵消中间的贡献，省去了记录 $fl1$。

设 $dp_{i,j}$ 表示前面填了 $i$ 位，异或和为 $j$ 的合法前缀数量。因为要求 SG 值为 0，所以如果当前从
高到低填了一些位，那么可以快速得到剩余的需要填的异或和。根据这个性质可以想到预处理一下 dp 数组，用类似线段树二分的做法将单次询问压到 $O(\log ans)$。

复杂度 $O(\log^2 ans+T\log ans)$，到这题里面就是 $O(\log^2 ans)$。

:::info[code]
```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
const ll N = 130, M = 65, inf = 1e18, mod = 998244353;
ll dp[M][N], pw[N];
int main()
{
	dp[0][0] = 1;
	for (ll i = 1; i < M; i++)
	{
		for (ll j = 0; j < N; j++)
		{
			int cost = 0;
			if (i != 1)
				cost = (i - 1) ^ (i - 2);
			dp[i][j] = min(dp[i - 1][j] + dp[i - 1][j ^ cost], inf);
		}
	}
	pw[0] = 1;
	for (int i = 1; i < M; i++)
		pw[i] = pw[i - 1] * 2;
	ll k;
	cin >> k;
	k++;
	ll now = 0, ans = 0;
	for (ll i = M - 1; i; i--)
	{
		if (dp[i - 1][now] >= k)
			continue;
		k -= dp[i - 1][now];
		ans += pw[i - 1];
		int cost = 0;
		if (i != 1)
			cost = (i - 1) ^ (i - 2);
		now ^= cost;
	}
	cout << ans << "\n";
}
```


:::
