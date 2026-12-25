根据 $B$ 分讨。

当 $B = 1$ 时。

排序，然后用双指针维护即可。

当 $B = 2$ 时。

将点 $(x,y)$ 转化为 $(x + y, x - y)$，这样哈曼顿距离就变成了切比雪夫距离（相信这个大家都会），那么现在能互相听见的点对 $((x_1, y_1), (x_2, y_2))$ 就需要满足 $\max\{ |x_1 - x_2|, |y_1 - y_2| \} \le d$。按 $x$ 为关键字排序，用双指针维护出第一维合法的点，然后将其第二维的值扔到树状数组维护即可。

当 $B = 3$ 时。

同样是将点 $(x,y,z)$ 转化为新点使得原点间的哈曼顿距离和新点间的切比雪夫距离相同，已知现在点对 $(x_1, y_1, z_1), (x_2, y_2, z_2)$ 之间的距离是 

$$ |x_1 - x_2| + |y_1 - y_2| + |z_1 - z_2|. $$

对绝对值进行分讨，合并绝对值相同的情况，得到其等于

$$ \max\{ |(x_1 + y_1 + z_1) - (x_2 + y_2 + z_2)|, |(x_1 + y_1 - z_1) - (x_2 + y_2 - z_2)|, |(x_1 - y_1 + z_1) - (x_2 - y_2 + z_2)|, |(x_1 - y_1 - z_1) - (x_2 - y_2 - z_2)| \}. $$

那么新点就是

$$ (x + y + z, x + y - z, x - y + z, x - y - z). $$

发现由于是取绝对值，所以最后一维可以替换为 $-x + y + z$，那么后三维的值域在 $[-m, 2m]$ 间。

那么按第一维排序，同样用双指针算出第一维差值小于等于 $d$ 的点，扔到一个三维树状数组里计算即可。

由于是三维求和，所以像二维时那样加加减减计算会有点麻烦，且容易写错（这个一楼也提到了），所以建议大家直接无脑用容斥式子即可。

:::info[不会容斥式子的看这里]

从学习笔记上摘下来的。

当求一个合法的集合 $S$ 的方案数时，可以将其转化为求不合法的集合 $S'$ 的方案数的和，即

$$ ans = \sum_{s' \subseteq S} (-1)^{|S'|} count(S').$$

$count(S')$ 表示钦定 $S'$ 集合内的所有元素不合法，其它元素任意的方案数。

考虑怎么证明这个柿子。

首先我们考虑拆贡献，设 $F(x)$ 表示有方案 $x$ 中不合法的元素组成的集合，那么 $x$ 被统计的次数为

$$ \sum_{S \subseteq F(x)} (-1)^{|S|}$$

设 $F(x)$ 的大小为 $n$，那么柿子等价于

$$ \sum_{i = 0}^n (-1)^i \begin{pmatrix}  n \\ i \end{pmatrix} $$

即

$$ \sum_{i = 0}^n \begin{pmatrix}  n \\ i \end{pmatrix} (-1)^i 1^{n - i}  $$

由二项式定理得

$$ (-1 + 1)^n = 0^n. $$

那么，只有当 $n = 0$ 时（不存在不合法元素），方案 $x$ 才会被统计。那么最后的加和就是我们要求的合法的方案数。

例题：[P1450 [HAOI2008] 硬币购物](https://www.luogu.com.cn/problem/P1450).

:::success[思路]

发现直接统计合法的方案数不太好做，考虑容斥。

那么答案就是

$$ \sum_{S \subseteq \{c_1, c_2, c_3, c_4\}} (-1)^{|S|} count(S).$$

$c_i$ 不合法当且仅当 $c_i < 0$ 或 $c_i > d_i$，$c_i < 0$ 在我们处理的时候已经考虑，可以忽视，$c_i > d_i$ 可以看作先选 $d_i + 1$ 个 $c_i$，这样无论如何 $c_i$ 都是不合法的。

那么跑一遍背包，然后将 $s$ 减去已经选的值，调用 $f(s)$ 求解即可。
:::

:::success[Code]
```
#include <bits/stdc++.h>
using namespace std;
#define int long long
#define rep(i, s, t) for (int i = s; i <= (int)t; i++)
#define pre(i, s, t) for (int i = s; i >= (int)t; i--)
namespace OI {
#ifdef _WIN32
	#define getchar _getchar_nolock
	#define putchar _putchar_nolock
#else 
	#define getchar getchar_unlocked
	#define putchar putchar_unlocked
#endif
	inline int rd() {
		int x = 0, f = 1; char c = getchar();
		while (!isdigit(c)) { if (c == '-') f = -1; c = getchar(); }
		while (isdigit(c)) x = x * 10 + c - '0', c = getchar();
		return x * f;
	}
	inline void wt(int x) {
		if (x < 0) putchar('-'), x = -x;
		if (x > 9) wt(x / 10);
		putchar(x % 10 + '0');
	}
	inline void wt(string s) { rep(i, 0, s.size() - 1) putchar(s[i]); }
}
using namespace OI;
using A2 = array<int, 2>;
using A4 = array<int, 4>;
const int N = 1e5 + 2;
namespace Sol1 {
	int n, d, m, p[N];
	void sol1() {
		n = rd(), d = rd(), m = rd();
		rep(i, 1, n) p[i] = rd();
		sort(p + 1, p + n + 1); int l = 1, res = 0;
		rep(r, 1, n) {
			while (l <= r && p[r] - p[l] > d) l++;
			res += r - l;
		}
		wt(res);
	}
}
namespace Sol2 {
	const int M = 75001;
	int n, d, m, t[M * 2 + 2];
	A2 p[N];
	inline void add(int p, int v) { for (; p <= m * 2; p += p & -p) t[p] += v; }
	inline int sum(int p) { int res = 0; for (; p; p -= p & -p) res += t[p]; return res; }
	void sol2() {
		n = rd(), d = rd(), m = rd() + 1;
		rep(i, 1, n) {
			int x = rd(), y = rd();
			p[i] = {x + y, x - y + m};
		}
		sort(p + 1, p + n + 1); int l = 1, res = 0;
		rep(r, 1, n) {
			while (l < r && p[r][0] - p[l][0] > d) add(p[l][1], -1), l++;
			res += sum(min(2 * m, p[r][1] + d)) - sum(max(0ll, p[r][1] - d - 1)), add(p[r][1], 1);
		}
		wt(res);
	}
}
namespace Sol3 {
	const int M = 80;
	int n, d, m, t[3 * M + 2][3 * M + 2][3 * M + 2];
	A4 p[N];
	inline void add(int x, int y, int z, int v) {
		for (int i = x; i <= 3 * m; i += i & -i)
			for (int j = y; j <= 3 * m; j += j & -j)
				for (int k = z; k <= 3 * m; k += k & -k)
					t[i][j][k] += v;
	}
	inline int sum(int x, int y, int z) {
		int res = 0;
		for (int i = x; i; i -= i & -i)
			for (int j = y; j; j -= j & -j)
				for (int k = z; k; k -= k & -k)
					res += t[i][j][k];
		return res;
	}
	inline int qry(int x, int y, int z) {
		vector<int> np{min(3ll * m, x), min(3ll * m, y), min(3ll * m, z)}, 
					up{max(0ll, x - 2ll * d - 1), max(0ll, y - 2ll * d - 1), max(0ll, z - 2ll * d - 1)};
		int res = 0;
		rep(i, 0, 7) {
			vector<int> vec;
			rep(j, 0, 2) vec.push_back(((i >> j) & 1) ? up[j] : np[j]);
			res += ((__builtin_popcount(i) & 1) ? -1ll : 1ll) * sum(vec[0], vec[1], vec[2]);
		}
		return res;
	}
	void sol3() {
		n = rd(), d = rd(), m = rd() + 1;
		rep(i, 1, n) {
			int x = rd(), y = rd(), z = rd();
			p[i] = {x + y + z, x + y - z + m, x - y + z + m, -x + y + z + m};
		}
		sort(p + 1, p + n + 1); int l = 1, res = 0;
		rep(r, 1, n) {
			while (l < r && p[r][0] - p[l][0] > d) 
				add(p[l][1], p[l][2], p[l][3], -1), l++;
			res += qry(p[r][1] + d, p[r][2] + d, p[r][3] + d);
			add(p[r][1], p[r][2], p[r][3], 1);
		}
		wt(res);
	}
}
signed main() {
	int B = rd();
	if (B == 1) Sol1::sol1();
	else if (B == 2) Sol2::sol2();
	else Sol3::sol3();
	return 0;
}
```
:::

说着简单，但是写起来还是很麻烦的。
