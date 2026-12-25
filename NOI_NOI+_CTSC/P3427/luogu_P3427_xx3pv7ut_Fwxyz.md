这个题感觉还是需要一定的注意力的，但是难点在于读题（？）。

### 题目大意

给出 $n$ 个点和 $m$ 条边，求将其划分为二分图使得所有与一个点有连边的点都不在其同侧，且不出现边在中间交叉的点的相对顺序数量（在两侧视为两种不同的相对顺序）。

### 解题思路
发现显然是不能有环的，有环就意味着会有两条有连边的点在同侧。

那么这就变成了一个森林。对于一颗树考虑，最后再把贡献乘起来，然后阶乘算一下相对顺序。先考虑一个菊花，那么根的所有儿子都可以随便排，贡献为儿子数量的阶乘。

不妨给这棵树钦定一个根。我们把菊花的做法扩展到树上，发现一个非根的位置不能出现超过 1 个儿子不是叶子，因为要是有两个必然会有一个儿子再连的时候与当前的边重合。根能有两个的原因是可以往上和下扩展，但是也不能再多了。

发现这样子对于非根的点，非叶子的儿子的顺序是一定的，一定是最靠外的那个，而叶子的贡献计算也是平凡的。对于根，叶子肯定是夹在中间，发现除非根儿子全是叶子，否则非叶子儿子的顺序只有两种，如下图。

```
         son1
root     leaves
         son2


         son2
root     leaves
         son1
```

或者是

```
root     son
        leaves

root    leaves
         son
```

当然图中展示的是相对顺序。

显然这一部分容易计算。最后再乘 2 表示根放左边还是放右边。

但是我们发现作为根是有限定条件的，因为你需要保证根的孙子跟根个相对顺序是一定的，不然就会漏算，所以保证根度数大于 1 即可。

那么要是这个联通块没有度数大于 1 的点呢？第一种情况是两个连了一条边的点，这个显然只有两种相对顺序。

第二种情况是单点，这个东西你就不能把它计入联通块个数，因为它的插入没有限制，所以不满足联通块之间的相对顺序。我们直接把这个数量统计出来，最后往里面插再算方案数就是了。

### 具体实现
```cpp
#include <bits/stdc++.h>
#define filetestin
#define filetestout
using i64 = long long;
using ui64 = unsigned long long;
const int N = 1e6 + 5;
int T = 1, n, m, mod, u, v;
int d[N];
std::vector <int> e[N];
int fac[N];

bool fl = 1;
int f[N];
int Find (int x)
	{return f[x] ^ x ? f[x] = Find (f[x]) : x;}
void merge (int u, int v)
{
	int fu = Find (u), fv = Find (v);
	if (fu == fv)
		fl = 0;
	f[fu] = fv;
}
std::vector <int> bl[N];
int leaves[N];
int res = 1;
void dfs (int u, int fa)
{
	leaves[u] = 0;
	int dd = 0;
	for (int v : e[u])
		if (v ^ fa)
			++ dd,
			leaves[u] += (d[v] == 1),
			dfs (v, u);
	if ((fa && abs (leaves[u] - dd) > 1) || (! fa && abs (leaves[u] - dd) > 2))
		res = 0;
}
void solve ()
{
	std::cin >> n >> m >> mod;
	fac[0] = 1;
	for (int i = 1; i <= n; ++ i)
		fac[i] = 1ll * fac[i - 1] * i % mod,
		f[i] = i;
	for (int i = 1; i <= m; ++ i)
		std::cin >> u >> v,
		merge (u, v),
		e[u].push_back (v),
		e[v].push_back (u),
		++ d[u],
		++ d[v];
	if (! fl)
		return std::cout << "0\n", void ();
	int rtc = 0;
	for (int i = 1; i <= n; ++ i)
		bl[Find (i)].push_back (i);
	int nodec = 0;
	for (int i = 1; i <= n; ++ i)
		if (Find (i) == i)
		{
			++ rtc;
			int rt = -1;
			for (int u : bl[i])
				if (d[u] > 1)
					rt = u;
			if (rt == -1)
			{
				if (bl[i].size () ^ 1)
					res = 2ll * res % mod;
				else
					-- rtc,
					++ nodec;
				continue;
			}
			dfs (rt, 0);
			res = 2ll * res % mod;
			if (leaves[rt] ^ d[rt])
				res = 2ll * res % mod;
			for (int u : bl[i])
				res = 1ll * res * fac[leaves[u]] % mod;
		}
	for (int i = 0; i < nodec; ++ i)
		res = 1ll * res * (n + 1 - i) % mod;
	std::cout << 1ll * res * fac[rtc] % mod << '\n';
}
signed main ()
{
	std::ios::sync_with_stdio (0);
	std::cin.tie (0);
	#ifdef filetestin
		freopen ("data.in", "r", stdin);
	#endif
	#ifdef filetestout
		freopen ("data.out", "w", stdout);
	#endif
	#ifdef tests
		std::cin >> T;
	#endif
	while (T --)
		solve ();
	return 0;
}
```
