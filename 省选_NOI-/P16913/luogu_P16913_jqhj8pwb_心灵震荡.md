题意：多组询问，每次给定 $N$，找到最大的 $k$ 满足 $R(k)|N$。其中 $\sum |N| \le 5\times 10^5$。

考虑 $R(k) = \frac{10^k - 1}{9}$，因此题目条件可以转化成 $(10^k - 1) | 9N$。以下直接令 $N \gets 9N$。

小学数学里学过，一个数被 $9$ 整除的条件是，各位数之和 $\bmod 9=0$。

事实上，一个数被 $10^k-1 = 99\cdots 9$（共 $k$ 个 $9$）整除，当且仅当将这个数从低位到高位按长度 $k$ 划段后，每一段内的值之和是 $(10^k-1)$ 的倍数。形式化地，这个东西是：

$$
\sum a_i \cdot 10^{(i-1) \bmod k} \equiv 0 \pmod{(10^k - 1)}
$$

枚举 $k$，只要能快速算出每个段内的这一段值 $\bmod (10^k - 1)$ 是多少就可以了。

由于所有值的总和不会超过 $(10^k - 1) \times \left\lceil\frac{|N|}{k}\right\rceil$，我们可以直接枚举总和是 $(10^k - 1)$ 的 $p$ 倍，然后判断总和是否和 $p(10^k - 1)$ 相等。这里就可以哈希判了。单哈希正确率其实就很高，如果害怕不保险可以双哈希一下。

```cpp
#include <bits/stdc++.h>
using namespace std;

#define int long long
const int N = 5e5 + 5, mod = 998244353;

char s[N];
int n, hs[N], pw[N], a[N], ipw[N];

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

inline int calc(int l, int r)
{
	return (hs[r] - hs[l - 1]) % mod * ipw[l] % mod;
}

void solve()
{
	cin >> (s + 1);
	int n = strlen(s + 1);
	for(int i = 1; i <= n + 3; i++) a[i] = 0;
	for(int i = 1; i <= n; i++) a[i] = s[n - i + 1] - '0';
	for(int i = 1; i <= n; i++) a[i] *= 9;
	for(int i = 1; i <= n; i++)
	{
		int v = a[i];
		a[i] = v % 10, a[i + 1] += v / 10;
		if(i == n && v >= 10) n++;
	}
	
	int ps = ksm(10, mod - 2);
	pw[0] = 1, ipw[0] = 1;
	for(int i = 1; i <= n; i++)
	{
		pw[i] = pw[i - 1] * 10ll % mod;
		ipw[i] = ipw[i - 1] * ps % mod;
		hs[i] = (hs[i - 1] + pw[i] * a[i] % mod) % mod;
	}
		
	for(int k = n; k >= 1; k--)
	{
		int rs = 0, sr = 0;
		for(int i = 1; i <= n; i += k)
		{
			int r = min(n, i + k - 1);
			rs = (rs + calc(i, r)) % mod;
		}
		rs = (rs + mod) % mod;
		if(sr == rs) return (void) (cout << k << '\n');
		for(int j = 1; j <= n / k + 1; j++)
		{
			sr = ((sr + pw[k] - 1) % mod + mod) % mod;
			if(sr == rs) return (void) (cout << k << '\n');
		}
	}
	return;
}

signed main()
{
	ios :: sync_with_stdio(false);
	cin.tie(0), cout.tie(0);
	int t; cin >> t;
	while(t--) solve();
	return 0;
}
```
