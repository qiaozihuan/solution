非常好搜题。

考虑如何对一个排列求总和。实际上每个 $p_i$ 会被 $i(n-i+1)$ 个不同的区间算进去，所以总和为 $\sum f(p_i)\times i(n-i+1)$。

先考虑 $n$ 较小时暴力的做法。考虑到 $f$ 值相同的数有很多，不同的只有 $\log n$ 种。所以可以考虑一个 $dp_{c_1,c_2,\cdots,c_x,T}$，表示当前 $f(p_i)=j$ 的数填了 $c_j$ 个，当前填完的总和为 $T$ 的方案数。直接暴力转移出来即可。时间、空间复杂度为 $O(n^{\log_2 n}V)$，其中 $V$ 是待定常数。大概可以通过 $n\le 32$ 的数据。

考虑 $n>32$ 怎么做。实际上，我们可以发现，$f$ 值相同的数可以任意轮换，并且两个位置关于中心对称的数也可以互换，所以一个值的方案数至少为 $\prod c_i!$。这个数实际上是很大的，通过简单实验可以得知，最小值的方案数在 $n>28$ 时就会 $\ge10^{18}$。所以我们只需要求出最小值即可。

最小值怎么算呢？一个数对全局的贡献显然只和他的位置有关，所以我们可以按照 $f$ 值从小到大，从中间往两边放，得到的值就是最小值。这个可以用数学方法快速计算。时间、空间复杂度为 $O(\log n)$。

# AC 代码

```cpp
#include <bits/stdc++.h>

using namespace std;

typedef long long ll;

const int mod = 998244353;
const int inv2 = mod + 1 >> 1;
const int inv6 = (mod + 1) / 6;

ll dp[15][8][5][3][2][5983];

ll dfs(int n, int t1, int t2, int t3, int t4, int t5, int k) {
	if (k < 0 || t1 < 0 || t2 < 0 || t3 < 0 || t4 < 0 || t5 < 0) return 0;
	if (!k) return t1 || t2 || t3 || t4 || t5 ? 0 : 1;
	ll &ans = dp[t1][t2][t3][t4][t5][k];
	if (~ans) return ans; ans = 0;
	int p = t1 + t2 + t3 + t4 + t5; p = p * (n - p + 1);
	ans += dfs(n, t1 - 1, t2, t3, t4, t5, k - 1 * p);
	ans += dfs(n, t1, t2 - 1, t3, t4, t5, k - 2 * p);
	ans += dfs(n, t1, t2, t3 - 1, t4, t5, k - 3 * p);
	ans += dfs(n, t1, t2, t3, t4 - 1, t5, k - 4 * p);
	ans += dfs(n, t1, t2, t3, t4, t5 - 1, k - 5 * p);
	return ans;
}

inline 
ll calc(ll n, ll m) {
	n %= mod, m %= mod;
	ll ans = (n + 1) * m % mod * (m + 1) % mod * inv2 % mod;
	ans -= m * (m + 1) % mod * (2 * m + 1) % mod * inv6 % mod;
	return (ans + mod) % mod;
}

ll cnt[61];

inline 
ll calc(ll n) {
	ll m = n >> 1, ans = 0;
	for (int i = 0; i < 60; i++) cnt[i + 1] = n >> i;
	for (int i = 1; i < 60; i++) cnt[i] -= cnt[i + 1];
	if (n & 1) ans = (m + 1) % mod * ((n - m) % mod) % mod, cnt[1]--;
	for (int i = 1; i <= 60; i++) {
		ll t = cnt[i] >> 1; m -= t;
		ans = (ans + 2 * (calc(n, m + t) - calc(n, m) + mod) % mod * i % mod) % mod;
		if (cnt[i] & 1) {
			ans = (ans + m % mod * ((n - m + 1) % mod) % mod * i % mod) % mod;
			ans = (ans + m % mod * ((n - m + 1) % mod) % mod * (i + 1) % mod) % mod;
			cnt[i + 1]--, m--;
		}
	}
	for (int i = 0; i < 60; i++) cnt[i + 1] = n >> i;
	for (int i = 1; i < 60; i++) cnt[i] -= cnt[i + 1];
	return ans;
}

ll fac[16];

int t; ll n, k, x, y;

int main() {
	*fac = 1;
	for (int i = 1; i <= 15; i++) fac[i] = fac[i - 1] * i;
	for (scanf("%d", &t); t--;) {
		scanf("%lld%lld", &n, &k), x = calc(n);
		if (n > 28) { printf("%lld\n", x); continue; }
		for (int i = 1; i <= 5; i++) k = (k - 1) / fac[cnt[i]] + 1;
		for (memset(dp, 0xff, sizeof dp); ;) {
			y = dfs(n, cnt[1], cnt[2], cnt[3], cnt[4], cnt[5], x);
			if (y >= k) { printf("%lld\n", x); break; } k -= y, x++;
		}
	}
}
```
