有惊无险拿到了 $100$ 分。

考虑枚举 $m \bmod n$ 的值，设为 $i$，这样 $m$ 就可以写成 $nM + i(M \geq 0)$ 的形式了，考虑 check。

我们发现所有的 $x'$ 都 $\geq 0$ 或都 $\leq 0$，否则不优，所有的 $y'$ 同理。

设 $\displaystyle X_m = \sum_{i = 0}^{m}x_i, Y_m = \sum_{i = 0}^{m}y_i, sx = X_{n - 1}, sy = Y_{n - 1}$。

利用上面发现的性质，我们发现 $\displaystyle |\sum x'| = |sx \times M + X_i - x|, |\sum y'| = |sy \times M + Y_i - y|$，可以推出充分必要条件 $\displaystyle |\sum x'| + |\sum y'| \leq (nM + i)k$。

现在考虑暴力拆绝对值，因为 $|a| \leq b$ 等价于 $a \leq b$ 且 $-a \leq b$，所以只需要对于任意的 $0 \leq c, d \leq 1$ 满足 $\displaystyle (-1)^c\left(\sum x'\right) + (-1)^d\left(\sum y'\right) \leq (nM + i)k$ 即可。

剩下的就是 $4$ 种情况推一推不等式了，具体可以见代码注释。

剩下唯一的事情就是解 $ax \geq b(a, b \in \mathbb{Z})$ 了，只需要分类讨论下就好，只是细节稍多而已，没啥技术含量。

给出考场代码，自认为写的还行，只写了 40min：

```cpp
#include <bits/stdc++.h>
typedef long long i64;
template < class T > inline void read (T &x) {
	x = 0;
	bool f = false;
	char c = std :: getchar ();
	for ( ; c < '0' || c > '9' ; c = std :: getchar ()) f |= (c == '-');
	for ( ; c >= '0' && c <= '9' ; c = std :: getchar ()) x = (x << 1) + (x << 3) + (c & 15);
	x = (!f) ? x : -x;
	return ;
}
char buf[65];
inline void writeln (__int128 x) {
	int cnt = 0;
	if (x < 0) {
		std :: putchar ('-');
		x = -x;
	}
	if (!x) {
		std :: putchar ('0');
		std :: putchar ('\n');
		return ;
	}
	while (x > 0) {
		buf[++ cnt] = (char) (x % 10 + '0');
		x /= 10;
	}
	for (int i = cnt;i >= 1; -- i) std :: putchar (buf[i]);
	std :: putchar ('\n');
	return ;
}
bool Mbeqwq;
//#define debug(fmt, ...) fprintf(stderr, fmt, ##__VA_ARGS__)
template < class T > void chkmax (T &x, T y) {x = std :: max (x, y); return ;}
template < class T > void chkmin (T &x, T y) {x = std :: min (x, y); return ;}
const int N = 1e5 + 45;
const i64 inf = 4e18;
namespace subtask1 {
	// false -> x >= y
	//  true -> x <= y
	std :: pair < i64, bool > query (i64 a, i64 b) {
//		debug ("%lld * x >= %lld\n", a, b);
		// ax >= b
		if (!a) {
			if (b <= 0) return std :: make_pair (0, false);
			else return std :: make_pair (-1, true);
		}
		if (!b) {
			if (a > 0) return std :: make_pair (0, false);
			else return std :: make_pair (0, true);
		}
		if (a > 0) {
			if (b > 0) return std :: make_pair ((b + a - 1) / a, false);
			else return std :: make_pair (0, false);
		}
		else {
			a = -a;
			b = -b;
			// ax <= b
			if (b > 0) return std :: make_pair (b / a, true);
			else return std :: make_pair (-1, true);
		}
	}
	i64 n, k, x, y, a[N], b[N], suma[N], sumb[N];
	void solve () {
		read (n), read (k), read (x), read (y);
		for (int i = 0;i < n; ++ i) read (a[i]), read (b[i]);
		if (!x && !y) {
			printf ("0\n");
			return ;
		}
		suma[0] = a[0], sumb[0] = b[0];
		for (int i = 1;i < n; ++ i) {
			suma[i] = suma[i - 1] + a[i];
			sumb[i] = sumb[i - 1] + b[i]; 
		}
		i64 tota = suma[n - 1];
		i64 totb = sumb[n - 1];
		bool flag = false;
		__int128 ans = -1;
		for (int i = 0;i < n; ++ i) {
			i64 goalx = x - suma[i];
			i64 goaly = y - sumb[i];
			__int128 d = (__int128) (i + 1);
			i64 D = 0, U = inf;
			// goalx - M * tota + goaly - M * totb <= (M * n + d) * k
			// goalx + goaly - d * k <= M * (nk + tota + totb)
			auto res = query (n * k + tota + totb, goalx + goaly - d * k); 
			if (!res.second) chkmax (D, res.first);
			else chkmin (U, res.first);
			// goalx - M * tota + M * totb - goaly <= (M * n + d) * k
			// goalx - goaly - d * k <= M * (nk - totb + tota)
			res = query (n * k - totb + tota, goalx - goaly - d * k);
			if (!res.second) chkmax (D, res.first);
			else chkmin (U, res.first);			
			// M * tota - goalx + goaly - M * totb <= (M * n + d) * k
			// -goalx + goaly - d * k <= M * (nk - tota + totb)
			res = query (n * k - tota + totb, goaly - goalx - d * k);
			if (!res.second) chkmax (D, res.first);
			else chkmin (U, res.first);		
			// M * tota - goalx + M * totb - goaly <= (M * n + d) * k
			// -goalx - goaly - d * k <= M * (nk - tota - totb)
			res = query (n * k - tota - totb, -goalx - goaly - d * k);
			if (!res.second) chkmax (D, res.first);
			else chkmin (U, res.first);
			if (D <= U) {
				__int128 qwq = (__int128) (D);
				__int128 n_ = (__int128) (n);
				if (!flag) flag = true, ans = qwq * n_ + d;
				else chkmin (ans, qwq * n_ + d);
			}
		}
		writeln (ans);
		return ;
	}
}
bool Medqwq;
signed main () {
//	debug ("%.8lf MB\n", (&Mbeqwq - &Medqwq) / 1048576.0);
	freopen ("wind.in", "r", stdin);
	freopen ("wind.out", "w", stdout);
	int _;
	read (_);
	while (_ --) {
		subtask1 :: solve ();
	}
//	debug ("%.8lf ms\n", 1e3 * clock () / CLOCKS_PER_SEC);
	return 0;
}
// test only          : g++ wind.cpp -o wind -std=c++14 -O2 -Wall -Wextra -Wshadow
// check runtime error: g++ wind.cpp -o wind -std=c++14 -O2 -Wall -Wextra -Wshadow -fsanitize=address,undefined
```
