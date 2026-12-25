### 解题思路
首先发现只要不是能和终点连同的白格子全都是等价的。

然后我们考虑计算在白格子上到达终点的期望，设为 $E$。

那么魔法少女有 2 种决策：

1. 继续在白格子上随机跳；

2. 如果跳到了和能直接进入终点的连通块的白格子，直接进，走 $d_{x,y}$（即到终点的距离，如果不能到达可以视为距离无穷大）；

关于决策 1，我们需要细化，因为可能一个白格子需要走一个来回才能继续随机跳，所以设 $t_{x,y}$ 为**白格子** $(x,y)$ 走多少步才能继续跳。

由于是独立均匀随机，所以可以写出式子（$c$ 为白格子数）：

$$E=\frac{\sum\min(E+t_{x,y},d_{x,y})}{c}$$

由于 $t,d$ 我们都可以求出，相当于去解一个关于 $E$ 的方程。

我们考虑移项，变为 $\sum\min(E,d_{x,y}-t_{x,y}) + \sum t_{x,y}$，然后经典地排序后变成一段前缀取 $d_{x,y}-t_{x,y}$，剩下的都取 $E$，设第一个取 $E$ 的位置为 $j$，那么原式变为：

$$E=\frac{\sum_{l=1}^{j-1}(d_{x,y}-t_{x,y})+(c-j+1)E+\sum t_{x,y}}{c}$$

解得 $E=\frac{\sum_{l=1}^{j-1}(d_{x,y}-t_{x,y})+\sum t_{x,y}}{j-1}$，考虑枚举 $j$，发现如果不满足的情况一定不优，于是直接取 $\min$ 计算答案即可。

### 具体实现
```cpp
#include <bits/stdc++.h>
using i64 = long long;
using ui64 = unsigned long long;
#define tests
// #define filetestin
// #define filestestout
#define tx (x + dx[i])
#define ty (y + dy[i])
const int N = 1005;
int T = 1, n, m;

int c;
bool a[N][N];
std::string sssss;

int dep[N][N];
int dx[] = {1, 0, -1, 0}, dy[] = {0, 1, 0, -1};

i64 gcd (i64 a, i64 b)
	{return b ? gcd (b, a % b) : a;}
void write (std::pair <i64, i64> xx)
{
	i64 a = xx.first, b = xx.second;
	i64 x = gcd (a, b);
	std::cout << a / x << '/' << b / x << '\n';
}

std::pair <i64, i64> min (std::pair <i64, i64> a, std::pair <i64, i64> b)
	{return ((__int128)a.first * b.second < (__int128)b.first * a.second ? a : b);}

int t[N][N], tt[N][N];
int val[N * N], s, cnt;
void solve ()
{
	std::cin >> n >> m;
	for (int i = 1; i <= n; ++ i)
	{
		std::cin >> sssss;
		for (int j = 1; j <= m; ++ j)
			a[i][j] = (sssss[j - 1] == 'C'),
			c += a[i][j];
	}
	c = n * m - c;
	if (c == 0)
		return write ({n + m - 2, 1ll});
	std::queue <std::pair <int, int> > q;
	while (q.size ())
		q.pop ();
	for (int i = 1; i <= n; ++ i)
		for (int j = 1; j <= m; ++ j)
			dep[i][j] = -1;
	q.push ({1, 1});
	dep[1][1] = 0;
	int dd;
	while (q.size ())
	{
		auto pr = q.front ();
		q.pop ();
		int x = pr.first, y = pr.second;
		if (! a[x][y])
		{
			dd = dep[x][y];
			break;
		}
		for (int i = 0; i < 4; ++ i)
			if (1 <= tx && tx <= n && 1 <= ty && ty <= m && dep[tx][ty] == -1)
				q.push ({tx, ty}),
				dep[tx][ty] = dep[x][y] + 1;
	}
	while (q.size ())
		q.pop ();
	for (int i = 1; i <= n; ++ i)
		for (int j = 1; j <= m; ++ j)
			dep[i][j] = -1;
	dep[1][1] = 0;
	q.push ({1, 1});
	while (q.size ())
	{
		auto pr = q.front ();
		q.pop ();
		int x = pr.first, y = pr.second;
		for (int i = 0; i < 4; ++ i)
			if (1 <= tx && tx <= n && 1 <= ty && ty <= m && dep[tx][ty] == -1 && a[tx][ty])
				q.push ({tx, ty}),
				dep[tx][ty] = dep[x][y] + 1;
	}
	std::pair <i64, i64> ans = {1e10, 1};
	if (dep[n][m] != -1)
		ans = {dep[n][m], 1};
	for (int i = 1; i <= n; ++ i)
		for (int j = 1; j <= m; ++ j)
			dep[i][j] = -1;
	q.push ({n, m});
	dep[n][m] = 0;
	while (q.size ())
	{
		auto pr = q.front ();
		q.pop ();
		int x = pr.first, y = pr.second;
		for (int i = 0; i < 4; ++ i)
			if (1 <= tx && tx <= n && 1 <= ty && ty <= m && dep[tx][ty] == -1 && a[tx][ty])
				q.push ({tx, ty}),
				dep[tx][ty] = dep[x][y] + 1;
	}
	for (int x = 1; x <= n; ++ x)
		for (int y = 1; y <= m; ++ y)
			if (! a[x][y])
			{
				int fl = 1;
				for (int i = 0; i < 4; ++ i)
					if (1 <= tx && tx <= n && 1 <= ty && ty <= m)
						fl &= a[tx][ty];
				tt[x][y] = 2e9;
				for (int i = 0; i < 4; ++ i)
					if (1 <= tx && tx <= n && 1 <= ty && ty <= m && dep[tx][ty] != -1)
						tt[x][y] = std::min (tt[x][y], dep[tx][ty] + 1);
				t[x][y] = fl + 1;
				s += fl + 1;
				val[++ cnt] = tt[x][y] - t[x][y];
			}
	std::sort (val + 1, val + cnt + 1);
	i64 sum = 0;
	for (int j = 1; j <= cnt; ++ j)
		sum += val[j],
		ans = min (ans, {sum + s + 1ll * j * dd, j});
	write (ans);
}
void clear ()
{
	cnt = 0;
	s = 0;
	c = 0;
}
signed main ()
{
	std::ios::sync_with_stdio (0);
	std::cin.tie (0);
	#ifdef filetestin
		freopen ("path.in", "r", stdin);
	#endif
	#ifdef filestestout
		freopen ("path.out", "w", stdout);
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
