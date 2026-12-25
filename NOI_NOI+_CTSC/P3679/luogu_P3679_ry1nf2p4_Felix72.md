考虑这样一个问题：

> 有一个二分图，由左部点集合 $L$，右部点集合 $R$ 和边集 $E$ 组成。求一个匹配，覆盖左部的一个子集 $fl$ 和右部的一个子集 $fr$。

先对 $fl$ 和 $R$ 做匹配得到边集 $e_1$，对 $L$ 和 $fr$ 做匹配得到 $e_2$（如果其中有一个匹配不完备则说明无解）。定义 $e_3 = e_1 + e_2$，$e_3$ 一定由若干环或者链构成，其中环一定是偶环，链如果长度为奇数则必有一段不是必选点，我们隔一条边选一条。这样一定能构造出合法的方案。

那么这个题只要点集在左边和右边分别满足有匹配即可。预处理出来再考虑拼起来，双指针扫描即可。

```cpp
/* Good Game, Well Play. */
#include <bits/stdc++.h>
#define int long long
#define lowbit(x) ((x) & (-(x)))
using namespace std;

const int N = 25;
int n[2], lim, f[2][N], w[2][N]; bool mp[N][N], g[2][(1 << 20) + 5];
int p[2][2000010], pn[2]; long long res;

signed main()
{
//	freopen("text.in", "r", stdin);
//	freopen("prog.out", "w", stdout);
	ios::sync_with_stdio(false);
	cin.tie(0), cout.tie(0);
	cin >> n[0] >> n[1];
	for(char i = 1, c; i <= n[0]; ++i)
		for(int j = 1; j <= n[1]; ++j)
			cin >> c, mp[i][j] = c - '0', f[0][i] |= (1 << (j - 1)) * mp[i][j], f[1][j] |= (1 << (i - 1)) * mp[i][j];
	for(int op = 0; op <= 1; ++op)
		for(int i = 1; i <= n[op]; ++i)
			cin >> w[op][i];
	cin >> lim;
	for(int op = 0; op <= 1; ++op)
	{
		for(int mask = 0; mask < (1 << n[op]); ++mask)
		{
			int match = 0, sig = 0;
			g[op][mask] = true;
			for(int i = 1; i <= n[op]; ++i)
				if(mask & (1 << (i - 1)))
					match |= f[op][i], sig += w[op][i], g[op][mask] &= g[op][mask - (1 << (i - 1))];
			g[op][mask] &= (__builtin_popcount(mask) <= __builtin_popcount(match));
			if(g[op][mask]) p[op][++pn[op]] = sig;
		}
		sort(p[op] + 1, p[op] + pn[op] + 1);
	}
	for(int i = pn[0], j = 1; i >= 1; --i)
	{
		while(j <= pn[1] && p[0][i] + p[1][j] < lim) ++j;
		res += (pn[1] - j + 1);
	}
	cout << res << '\n';
	return 0;
}
/*

*/
```
