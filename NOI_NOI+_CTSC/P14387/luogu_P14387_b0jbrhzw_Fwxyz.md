好题啊。

### 解题思路

这个题目显然的图论建模，容易做到 $n^2$ 建边。发现每次把等级尽量升高是不劣的，因此我们使用单调栈把不本质的边去掉，只留下每个位置和前后第一个大于等于它的位置的边，边权为一，这样子与原图等价。那么这样子就可以跑 bfs 做到 $\mathcal{O}(nq)$ 了。

我们发现这样子转化出来根本不可做，因为你的全源最短路即使用 bfs 实现依然是 $n^2$ 的，所以我们考虑建出来这个图的性质。

我们思考一下，对于建边过程，每个点只会连出两条边，分别往两个方向连边。所以我们两个建边过程中建出来的本质上是两颗树。并且还有一个关键的事情，就是你其实只会往上面跳，因为等级肯定是越大越好，同时你往下跳可以变成下面的跳上来，所以你往下面走肯定是不必要的。

那么现在问题就变成了：给你两颗树，可以往上跳，对应点之间有无代价连边，求 $dist(x,y)$ 。发现变成树之后相对图来说会更好做，但是仍然无法很好的处理在两颗树之间的转移。由于这两颗树上父子节点的编号满足拟序关系，这个时候我们就有一个朴素的想法就是对于较左的尽量往右边跳，右边往左边跳（**此处指编号上**），然后最后再合并。

这个东西可以通过两个倍增来维护，注意一点就是跳 $2^j$ 步能到的最左位置不一定是由左端点转移，也有可能从右端点转移。

在此简单说明一下左边先扩张到不包含右边的最大区间，右边再扩张到不包含左边的最大区间的正确性：发现两边本质上是到达了最左/右的等级最高的位置，并且等级尽量高本身不劣。这两个位置都满足再扩张就会包含对方，都不会越过中间的断点，所以本质上跟先后顺序无关。

当然，如果您觉得我在放屁，欢迎指正。


### 具体实现
```cpp
#include <bits/stdc++.h>
using i64 = long long;
using ui64 = unsigned long long;
const int N = 1e5 + 5;
int T = 1, n, k, q;
int a[N];
int st[N], tp;
int l[N][20], r[N][20];
int x, y;
void prework ()
{
}
void solve ()
{
	std::cin >> n >> k >> q;
	for (int i = 1; i <= n; ++ i)
		std::cin >> a[i];
	st[tp = 1] = 1;
	for (int i = 2; i <= n; ++ i)
	{
		while (tp && a[st[tp]] < a[i])
			-- tp;
		l[i][0] = st[tp];
		st[++ tp] = i;
	}
	st[tp = 1] = n;
	for (int i = n - 1; i; -- i)
	{
		while (tp && a[st[tp]] < a[i])
			-- tp;
		r[i][0] = st[tp];
		st[++ tp] = i;
	}
	l[1][0] = 1;
	r[n][0] = n;
	int t;
	for (int j = 1, tmp = 2; tmp <= n; ++ j, tmp <<= 1)
		for (int i = 1; i <= n; ++ i)
			t = j,
			l[i][j] = std::min (l[l[i][j - 1]][j - 1], l[r[i][j - 1]][j - 1]),
			r[i][j] = std::max (r[l[i][j - 1]][j - 1], r[r[i][j - 1]][j - 1]);
	while (q --)
	{
		std::cin >> x >> y;
		if (x > y)
			std::swap (x, y);
		int res = 0;
		int ll = x, rr = x;
		for (int i = t; i >= 0; -- i)
		{
			int L = std::min (l[ll][i], l[rr][i]), R = std::max (r[ll][i], r[rr][i]);
			if (R < y)
				res += (1 << i),
				ll = L,
				rr = R;
		}
		x = rr;
		ll = rr = y;
		for (int i = t; i >= 0; -- i)
		{
			int L = std::min (l[ll][i], l[rr][i]), R = std::max (r[ll][i], r[rr][i]);
			if (L > x)
				res += (1 << i),
				ll = L,
				rr = R;
		}
		std::cout << res << '\n';
	}
}
void clear ()
{
}
signed main ()
{
	std::ios::sync_with_stdio (0);
	std::cin.tie (0);
#ifdef filetestin
	freopen ("railway.in", "r", stdin);
#endif
#ifdef filetestout
	freopen ("railway.out", "w", stdout);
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
