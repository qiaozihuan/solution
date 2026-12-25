### 解题思路

感受以下最后的串应该是若干个相同的段拼成的，容易证明这样不劣。

设 $f_i$ 为前 $i$ 个的最小答案。根据上面猜的那个东西，有转移方程 $f_i= f_j+(i-j)C+(a_i\oplus a_j)$，可以令 $a_0=a_{n+1}=0$。然后由于其实是少用了段数次操作，所以可以写成 $f_i=f_j-C+(a_i\oplus a_j)$。

但是这个式子不是特别好优化，看上去可以用字典树优化，但是实际上应该做不到 $\log$。

我们发现异或操作的每位是独立的，于是我们可以预处理高 9 位，查询时枚举低 9 位平衡复杂度，于是可以做到 $\mathcal{O}(n\sqrt{V})$。

### 具体实现
```cpp
#include <bits/stdc++.h>
using i64 = long long;
using ui64 = unsigned long long;
#define tests
// #define filetestin
// #define filestestout
const int N = 1e5 + 5, sqrtV = 525;
int T = 1, n, C, a[N];

i64 f[N], g[sqrtV][sqrtV];
void solve ()
{
	std::cin >> n >> C;
	for (int i = 1; i <= n; ++ i)
		std::cin >> a[i],
		f[i] = (1ll << 60);
	f[n + 1] = (1ll << 60);
	a[0] = a[n + 1] = 0;
	for (int i = 0; i < (1 << 9); ++ i)
		for (int j = 0; j < (1 << 9); ++ j)
			g[i][j] = (1ll << 60);
	for (int j = 0; j < (1 << 9); ++ j)
		g[0][j] = j;
	for (int i = 1; i <= n + 1; ++ i)
	{
		for (int j = 0; j < (1 << 9); ++ j)
			f[i] = std::min (g[j][a[i] & 511] + (((a[i] >> 9) ^ j) << 9) - C, f[i]);
		for (int j = 0; j < (1 << 9); ++ j)
			g[a[i] >> 9][j] = std::min (g[a[i] >> 9][j], f[i] + ((a[i] & 511) ^ j));
	}
	std::cout << f[n + 1] + 1ll * (n + 1) * C << '\n';
}
void clear ()
{
}
signed main ()
{
	std::ios::sync_with_stdio (0);
	std::cin.tie (0);
#ifdef filetestin
	freopen (".in", "r", stdin);
#endif
#ifdef filestestout
	freopen (".out", "w", stdout);
#endif
#ifdef tests
	std::cin >> T;
#endif
	while (T --)
		solve (),
		clear ();
	return 0;
}
```
