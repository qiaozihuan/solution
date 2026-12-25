题意：

给定 $n,k$ 和长度为 $n$ 的排列 $p_1,p_2,\cdots,p_n$，求有多少 $n$ 阶排列 $q_1,q_2,\cdots,q_n$ 使得 $q^k=p$。答案对 $998244353$ 取模。

多测，$T \leq 10$，$1 \leq n \leq 3000$，$1 \leq k \leq 10^6$。时限 $1$ 秒。

解法：

考虑排列的 $k$ 次方的性质。我们不妨考虑排列置换环 $k$ 次方后的结果。

对于一个长度为 $len$ 的环，其 $k$ 次方后会分为 $\gcd(len,k)$ 个长度均为 $\dfrac{len}{\gcd(len,k)}$ 个环，证明显然。

记 $cnt_i$ 表示 $p$ 中长度为 $i$ 的置换环数量。考察 $cnt_i$ 个长度为 $i$ 的环在原排列中对应多少个数。不难发现若有 $c_1+c_2+\cdots+c_m=cnt_i$，且每 $c_j$ 个环对应原排列一个环，那么我们有 $\dfrac{len}{\gcd(len,k)}=i$ 与 $\gcd(len,k)=c_j$。故 $len=ic_j$。所以事实上这 $cnt_i$ 个环对应原排列共 $i \sum c_j = i \times cnt_i$ 个数。容易发现不同长度环之间不影响，尝试对每种长度环计数，然后乘在一起。

枚举环长度 $i$，问题变为 $c_1+c_2+\cdots+c_m=cnt_i$，将 $cnt_i$ 个环无序划分为 $c_1,c_2,\cdots,c_m$ 这些环，贡献是 $\prod \limits_{j=1}^m (c_j-1)!\times (i-1)^{c_j}$，求贡献总和。$(c_j-1)!\times i^{c_j-1}$ 意义是先将 $c_j$ 个环开头圆排列，然后每个环本身有 $i$ 种循环同构，共 $i^{c_j}$ 种，但是会算重所以除以 $i$。同时还有限制是，对于任意 $j$，有 $\gcd(i \times c_j,k) = c_j$。枚举可行的 $c_j$ 然后背包即可。

代码：


```cpp
#include <iostream>
#include <cstdio>
#include <algorithm>
#include <cmath>
#include <cstring>
#include <numeric>
#include <queue>
#include <set>
#include <map>
#include <array>
using namespace std;

using ll = long long;

constexpr int N = 1e6 + 5;
constexpr ll MOD = 998244353ll;

int t, n, k;
array<int, N> p, vis, cnt;
array<ll, N> fac, ifac, f, g;

inline ll qpow(ll a, ll b)
{
	ll res = 1ll, base = a;
	while (b)
	{
		if (b & 1ll) res = res * base % MOD;
		base = base * base % MOD;
		b >>= 1ll;
	}
	return res;
}

inline ll binom(int n, int m)
{
	if (n < m) exit(-1);
	return fac[n] * ifac[m] % MOD * ifac[n - m] % MOD;
}

int main()
{
	ios::sync_with_stdio(0), cin.tie(0);
	fac[0] = 1ll;
	for (int i = 1; i < N; i++) fac[i] = fac[i - 1] * i % MOD;
	ifac[N - 1] = qpow(fac[N - 1], MOD - 2ll);
	for (int i = N - 2; i >= 0; i--) ifac[i] = ifac[i + 1] * (i + 1) % MOD;
	cin >> t;
	while (t--)
	{
		cin >> n >> k;
		for (int i = 1; i <= n; i++) cin >> p[i], cnt[i] = vis[i] = 0;
		for (int i = 1; i <= n; i++)
		{
			if (vis[i]) continue;
			int c = 1, j = p[i];
			vis[i] = vis[j] = 1;
			while (j ^ i) c++, j = p[j], vis[j] = 1;
			cnt[c]++;
		}
		ll ans = 1ll;
		for (int i = 1; i <= n; i++)
		{
			if (!cnt[i]) continue;
			int plen = i * cnt[i];
			for (int j = 1; j <= n; j++) f[j] = 0;
			f[0] = 1;
			for (int j = 1; j <= cnt[i]; j++)
			{
				if (gcd(j * i, k) != j)
				{
					continue;
				}
				ll nv = fac[j - 1] * qpow(i, j - 1) % MOD, rv = nv, nret = 1ll;
				for (int nj = 0; nj <= cnt[i]; nj++) g[nj] = f[nj];
				for (int nc = 1; nc * j <= cnt[i]; nc++)
				{
					for (int y = nc * j; y <= cnt[i]; y++)
					{
						ll rs = binom(y, nc * j) * nret % MOD;
						f[y] = (f[y] + g[y - nc * j] * nv % MOD * rs % MOD) % MOD;
					}
					nv = nv * rv % MOD;
					nret = nret * binom((nc + 1) * j, j) % MOD * fac[nc] % MOD * ifac[nc + 1] % MOD;
				}
			}
			//cout << "!!!: " << i << " " << f[cnt[i]] << "\n";
			ans = ans * f[cnt[i]] % MOD;
		}
		cout << ans << "\n";
	}
	return 0;
}

/*
1
5 814135
1 2 3 4 5
*/
```
