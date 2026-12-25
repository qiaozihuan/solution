记最终每个元素被选的次数是 $c_1, \cdots, c_n$，考虑这个序列在什么条件下才能被操作得到：

- 要么最大值出现至少两次；
- 要么最大值出现恰好一次（记为 $c_i$），且存在一个 $j>i$ 满足 $c_j = c_i - 1$。

容易发现上面条件是充要的。

考虑整体减不合法。

整体情况相当于 $n$ 个盒子放 $k$ 个球，使每个盒子不超过 $m$ 个球的方案数。枚举有多少个盒子中超出并容斥即可，有

$$
tot = \sum_i (-1)^{i} {n \choose i} {k-i(m+1)+n-1 \choose n-1}
$$

不合法情况相当于，最大值出现恰好一次，且不存在 $j>i$ 满足 $c_j = c_i - 1$ 的方案数。这相当于要求 $i$ 前面都 $\le (c_i-1)$，后面都 $\le (c_i-2)$。

把 $c_i$ 减掉 $1$，你发现会和所有长度为 $n$、总和为 $(k-1)$、值全部 $\le (m-1)$ 的序列一一对应。为什么？你考虑一个这样的序列一定恰好能选出一个最靠右的最大值作为 $c_i$，其他位置都不行。

于是不合法情况也是好算的。算完之后两者相减即可。

```cpp
#include <bits/stdc++.h>
using namespace std;

#define int long long
const int mod = 998244353, N = 2e6 + 5;

int ans, n, k, m, fac[N], ifac[N];

inline int ksm(int x, int y)
{
	int res = 1;
	while(y)
	{
		if(y & 1) res = res * x % mod;
		y >>= 1, x = x * x % mod;
	}
	return res;
}

inline void cadd(int &x, int y)
{
	x = (x + y) % mod;
}

inline int C(int n, int m)
{
	if(n < 0 || m < 0 || n < m) return 0;
	return fac[n] * ifac[m] % mod * ifac[n - m] % mod;
}

signed main()
{
	ios :: sync_with_stdio(false);
	cin.tie(0), cout.tie(0);
	cin >> n >> k >> m;
	fac[0] = 1;
	for(int i = 1; i <= 2e6; i++)
		fac[i] = fac[i - 1] * i % mod;
	ifac[(int) 2e6] = ksm(fac[(int) 2e6], mod - 2);
	for(int i = 2e6; i >= 1; i--)
		ifac[i - 1] = ifac[i] * i % mod;
		
	for(int i = 0; i <= n; i++) // 总方案数
		cadd(ans, C(n, i) * C(k - i * (m + 1) + n - 1, n - 1) % mod * ((i & 1) ? -1ll : 1ll) % mod);
	
	for(int i = 0; i <= n; i++) // 不合法方案数
		cadd(ans, C(n, i) * C(k - 1 - i * m + n - 1, n - 1) % mod * ((i & 1) ? 1ll : -1ll) % mod);
	cout << (ans + mod) % mod;
	return 0;
}
```
