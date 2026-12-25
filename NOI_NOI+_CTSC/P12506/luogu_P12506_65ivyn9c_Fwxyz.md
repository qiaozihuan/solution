### 解题思路
发现可以对互相可以到达的两点连边，那么直接用扩展域并查集判奇环，那么你就会了 $n^2$。

考虑什么情况下会出现奇环：显然只有某 3 个点能互相到达（更多的也是一样的）才会出现奇环，那么我们对于坐标系分块，一个块内的点可以互相到达。

容易发现酱紫就只用考虑周围一圈的块的连边了。考虑分讨块内点的个数：若小于 3 个，则称为小块，否则称为大块。大块和大块相连的块的答案为 1。但是你会发现可能会有大块连大块，这样的连边是没有意义的，所以我们可以直接不连这种边，那么只有小块连小块和小块连大块，那么复杂度和边数均为 $\mathcal{O}(n)$ 级别，可以通过。

注意往周围块连边时需要判断块内是否有点，像用 `map` 维护块的话如果不判就会每次新开很多块导致空间炸飞。

### 具体实现
```cpp
#include <bits/stdc++.h>
using i64 = long long;
using ui64 = unsigned long long;
using namespace std;
const int N = 1e5 + 5;
int T = 1, n, len, f[N << 1];
i64 x[N], y[N], r;
#define pii pair <int, int>
#define fi first
#define se second
map <pii, vector <int> > vis;
int Find (int x)
	{return f[x] ^ x ? f[x] = Find (f[x]) : x;}
void merge (int x, int y)
{
	int fx = Find (x), fy = Find (y);
	if (fx ^ fy)
		f[fx] = fy;
}
void solve ()
{
	cin >> n >> r;
	len = r / 2 + 1;
	for (int i = 1; i <= n; ++ i)
	{
		cin >> x[i] >> y[i];
		vis[{(x[i] + len - 1) / len, (y[i] + len - 1) / len}].push_back (i);
	}
	for (int i = 1; i <= 2 * n; ++ i)
		f[i] = i;
	for (auto u : vis)
	{
		int siz = (int)u.se.size ();
		if (siz < 3)
		{
			for (int dx = -2; dx < 3; ++ dx)
				for (int dy = -2; dy < 3; ++ dy)
					if (vis.count ({u.fi.fi + dx, u.fi.se + dy}))
						for (int j : u.se)
							for (int k : vis[{u.fi.fi + dx, u.fi.se + dy}])
								if (j ^ k && (x[j] - x[k]) * (x[j] - x[k]) + (y[j] - y[k]) * (y[j] - y[k]) <= r * r)
									merge (j, k + n),
									merge (j + n, k);
		}
		else
			for (int j : u.se)
				merge (j, j + n);
	}
	for (int i = 1; i <= n; ++ i)
		cout << (Find (i) == Find (i + n));
}
signed main ()
{
	ios::sync_with_stdio (0);
	cin.tie (0);
	#ifdef filetestin
		freopen (".in", "r", stdin);
	#endif
	#ifdef filetestout
		freopen (".out", "w", stdout);
	#endif
	#ifdef tests
		cin >> T;
	#endif
	while (T --)
		solve ();
	return 0;
}
```
