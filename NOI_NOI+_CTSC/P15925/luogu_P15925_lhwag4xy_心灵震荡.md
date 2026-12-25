考虑容斥。钦定一个位置集合 $S$，表示 $\forall u \in S, (u, u+1)$ 出现错误，剩下的位置任意。

考虑错误的位置只会有两类：

- 一个数只出现一次，且相邻的一个空位也填了它。
- 一个没有出现的数，填在相邻的两个空位中。

考虑 DP，设 $f_{i, j, k}$ 表示考虑 $1 \sim i$，出现了 $j$ 个第一类错误，$k$ 个第二类错误，钦定的所有集合的贡献和乘上容斥系数 $(-1)^{j+k}$。

那么答案显然是

$$
\sum f_{2n, j, k} \times (cnt_A - j + 2(cnt_B - k))! \times \frac{1}{2^{cnt_B - k}}
$$

其中 $cnt_A, cnt_B$ 分别表示出现一次、零次的数的个数，$(cnt_A - j + 2(cnt_B - k))$ 是钦定完错误位置集合后剩下的位置和数的个数。而出现两次的数会被阶乘算两次，所以要除掉 $2^{cnt_B - k}$。

```cpp
#include <bits/stdc++.h>
using namespace std;

#define int long long
const int N = 205, mod = 1e9 + 7;

int n, a[N], cA, cB, f[N][N][N], ans, fac[N], ipw2[N], cnt[N];

inline void cadd(int &x, int y)
{
	x = (x + y) % mod;
}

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

void solve()
{
	cin >> n;
	cA = cB = ans = 0;
	for(int i = 1; i <= n; i++) cnt[i] = 0;
	for(int i = 1; i <= n * 2; i++) cin >> a[i], cnt[a[i]]++;
	for(int i = 1; i <= n; i++) cA += (cnt[i] == 1), cB += (cnt[i] == 0);
	memset(f, 0, sizeof f);
	f[0][0][0] = 1;
	for(int i = 0; i <= 2 * n; i++)
	for(int j = 0; j <= 2 * n; j++)
	for(int k = 0; k <= 2 * n; k++)
	{
		if(i + 2 <= 2 * n)
		{
			if(!a[i + 1] && !a[i + 2])
				cadd(f[i + 2][j][k + 1], -f[i][j][k] * (cB - k) % mod);
			if(!a[i + 1] && a[i + 2] && cnt[a[i + 2]] == 1
				|| !a[i + 2] && a[i + 1] && cnt[a[i + 1]] == 1)
			{
				cadd(f[i + 2][j + 1][k], -f[i][j][k]);
			}
		}
		if(i + 1 <= 2 * n) cadd(f[i + 1][j][k], f[i][j][k]);
	}
	for(int i = 0; i <= cA; i++)
	for(int j = 0; j <= cB; j++)
		cadd(ans, f[n * 2][i][j] * fac[cA - i + 2 * (cB - j)] % mod * ipw2[cB - j] % mod);
	cout << (ans + mod) % mod << '\n';
	return;
}

signed main()
{
	ios :: sync_with_stdio(false);
	cin.tie(0), cout.tie(0);
	fac[0] = 1;
	for(int i = 1; i <= 200; i++)
		fac[i] = fac[i - 1] * i % mod;
	ipw2[0] = 1, ipw2[1] = ksm(2, mod - 2);
	// cout << ipw2[1];
	for(int i = 2; i <= 200; i++)
		ipw2[i] = ipw2[i - 1] * ipw2[1] % mod;
	int t; cin >> t;
	while(t--) solve();
	return 0;
}
```
