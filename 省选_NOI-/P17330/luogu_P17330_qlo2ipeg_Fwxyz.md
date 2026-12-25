这是啥？板子吗？

### 解题思路
$s$ 中的长度大于 $t$ 中的长度，意味着回文中心必然在 $s$ 中，剩下的 $s$ 中的部分倒过来与 $t$ 的一段前缀匹配。

直接把 $s$ 倒过来接在 $t$ 后面，中间加个什么东西分开，然后一遍 Z-Function 一遍 Manacher 跑出来差分出每个位置方案数乘起来。

### 具体实现
```cpp
#include <bits/stdc++.h>
using i64 = long long;
using ui64 = unsigned long long;
// #define filetestin
// #define filestestout
const int N = 1e6 + 5;
void prework ()
{
}
int T = 1, n, m;
std::string s, t;

int z[N << 1], p[N << 1];
int c[N << 1];
void solve ()
{
	std::cin >> s >> t;
	n = s.size ();
	m = t.size ();
	std::reverse (s.begin (), s.end ());
	std::string tmp = t + "#" + s;
	int l = 1, r = 0;
	for (int i = 1; i <= n + m; ++ i)
	{
		if (i <= r && r - i + 1 > z[i - l])
			z[i] = z[i - l];
		else
		{
			z[i] = std::max (r - i + 1, 0);
			while (i + z[i] <= n + m && tmp[z[i]] == tmp[i + z[i]])
				++ z[i];
		}
		if (i + z[i] - 1 > r)
			l = i,
			r = i + z[i] - 1;
	}
	tmp = "$";
	for (char c : s)
		tmp += '#',
        tmp += c;
	tmp += "#&";
	p[0] = 1;
	l = r = 0;
	for (int i = 1; i < tmp.size (); ++ i)
	{
		if (i < r)
			p[i] = std::min (p[(l << 1) - i], r - i);
		else
			p[i] = 1;
		while (tmp[i - p[i]] == tmp[i + p[i]])
			++ p[i];
		if (i + p[i] - 1 > r)
			l = i,
			r = i + p[i] - 1;
		int tc = (p[i] >> 1), ll, rr;
		if (tc)
			rr = ((i + p[i] - 4) >> 1),
			ll = rr - tc + 1,
			++ c[ll],
			-- c[rr + 1];
	}
	i64 res = 0, cur = 0;
	for (int i = 0; i < n - 1; ++ i)
		cur += c[i],
		res += 1ll * cur * z[m + i + 2];
	std::cout << res << '\n';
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
	prework ();
	while (T --)
		solve (),
		clear ();
	return 0;
}
```
