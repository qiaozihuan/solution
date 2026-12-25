假设 $p \leq q$。

建立一个有向图，顶点编号为 $[0,q)$，对于每个点 $i$，连唯一有向边 $i \rightarrow (i+p) \bmod q$。

这个图有若干性质：

1. 图由若干环构成。

   证明：每个点 $i$ 有唯一出边 $(i+p) \bmod q$ 和唯一入边 $(i-p) \bmod q$。所以图必然由若干环构成。
   
2. 每个环长度均相等，为 $\dfrac{\operatorname{lcm}(p,q)}{p}$。

   证明：考察 $i$ 经过多少步会重新变为 $i$。显然是方程 $i+kp \equiv i \pmod q$ 的最小正整数数解，进一步 $q \mid kp$，容易发现 $k_{min} = \dfrac{\operatorname{lcm}(p,q)}{p}$。

考虑原题怎么在图上做。对于每个 $a_i$，我们找到图上所对应的点 $a_i$。那么从这个点开始走若干步，会到达所有 $a_i+kp$ 对 $q$ 取模的结果，即 $\bmod p=a_i$ 的所有点。我们要求出这些点中不超过 $T$ 且在 $b$ 中出现过的点数量。显然这里的 $k$ 可以根据 $a_i+kp < T$ 解出范围，进一步等价与在环上走若干整数圈之后走若干步。维护每个环的总和与前缀和即可快速计算答案。特别地，$a_i \geq T$ 时直接跳过，否则可能会在第二个包获得 WA。

时间复杂度 $O(p+q)$。

代码：


```cpp
#include <iostream>
#include <cstdio>
#include <algorithm>
#include <cmath>
#include <cstring>
#include <string>
#include <vector>
#include <queue>
#include <numeric>
using namespace std;

using ll = long long;

const int N = 2e6 + 5;

int p, q, n, m, a[N], b[N];
ll t;
bool v[N], vis[N], v2[N];
ll sum[N];

int main()
{
	ios::sync_with_stdio(0), cin.tie(0);
	cin >> p >> q >> n >> m >> t;
	if (p > q)
	{
		swap(p, q), swap(n, m);
		for (int i = 1; i <= m; i++) cin >> b[i];
		for (int i = 1; i <= n; i++) cin >> a[i];
	}
	else
	{
		for (int i = 1; i <= n; i++) cin >> a[i];
		for (int i = 1; i <= m; i++) cin >> b[i];
	}
	for (int i = 1; i <= n; i++) v[a[i]] = 1;
	for (int i = 1; i <= m; i++) v2[b[i]] = 1;
	ll ans = 0ll;
	for (int i = 0; i < q; i++)
	{
		if (vis[i]) continue;
		if (i > t) continue;
		if ((i + p) % q == i)
		{
			vis[i] = 1;
			if (v2[i] && v[i])
			{
				ll l = 0, r = (t - i) / p;
				if ((t - i) % p == 0) r--;
				ans += max(0ll, r - l + 1);
			}
			continue;
		}
		vector<int> cir;
		int len = 0, j = i, s = 0;
		do
		{
			vis[j] = 1;
			cir.emplace_back(j);
			len++, j = (j + p) % q;
		} while (j != i);
		for (int x = 0; x < cir.size(); x++)
		{
			sum[x] = ((x == 0 ? 0 : sum[x - 1]) + v2[cir[x]]);
			s += v2[cir[x]];
		}
		for (int x = cir.size(); x < 2 * cir.size(); x++)
		{
			sum[x] = sum[x - 1] + v2[cir[x - cir.size()]];
		}
		for (int x = 0; x < cir.size(); x++)
		{
			int j = cir[x];
			if (!v[j] || j > t) continue;
			ll l = 0, r = (t - j) / p;
			if ((t - j) % p == 0) r--;
			if (r < l) continue;
			ll k = r / len + 1;
			if (k) ans += 1ll * (k - 1) * s;
			ll lft = r - (k ? (k - 1) * len : 0);
			ans += sum[x + lft] - (x != 0 ? sum[x - 1] : 0ll);
		}
	}
	cout << ans << "\n";
	return 0;
}
```
