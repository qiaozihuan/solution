比较套路传统的 dp 练手题。

首先考虑最朴素的 dp：设 $f_{i, j}$ 表示前 $i$ 种鸟，划分成 $j$ 个区块的最小代价。容易列出朴素的转移方程：

$$f_{i, j} = \min_{j \leq k \leq i} \{ f_{k - 1, j - 1} + \text {dep of } LCA (a_{k \cdots i}) \}$$

其中 $LCA (a_{k \cdots i})$ 表示这个区块的最近公共祖先。所求即为 $f_{m, k}$。

深度这一项看起来很烦，考虑转化一下。根据 P11364，设 $b_i = \text {dep of } LCA (a_i, a_{i + 1})$，那么对于 $k < i$，我们有：

$$\text {dep of } LCA (a_{k \cdots i}) = \min \{ b_{k \cdots i - 1} \}$$

$k = i$ 的情况易处理；对于 $k < i$ 的部分，可以单调栈处理，于是得到了一个 $\mathcal {O} (mk)$ 的做法。

:::info[$k < i$ 的具体处理方法]

在单调栈中维护若干 $f_{min} + b_{min}$ 的形式，表示后缀最小值为 $b_{min}$ 中的最小代价。考虑在枚举 $i$ 时插入 $i - 1$ 的贡献：

1. 首先将所有 $b_{min} \leq b_{i - 1}$ 的元素弹出栈，表示更新了一段后缀最小值；

2. 取出被弹出的 $f_{min}$ 和 $f_{i - 2}$ 中的较小值组成新插入的元素对，用它淘汰栈中不优的元素。

可以参考代码理解。

:::

令 $F (x) = f_{m, x}$，我们发现 $F (x)$ 是下凸的。可以感性理解或者打表观察得到。

:::info[严格证明]

首先请查看[这一部分](https://oi-wiki.org/dp/opt/quadrangle/#%E5%8C%BA%E9%97%B4%E5%88%86%E6%8B%86%E9%97%AE%E9%A2%98)。

根据定理 3，我们考虑证明区间代价函数 $w (i, j)$ 满足四边形不等式。此处，$w (i, j)$ 即为 $a_{i \cdots j}$ 最近公共祖先的深度。

考虑 $l_0 < l_1 \leq r_1 < r_0$。令 $x, y, z$ 分别表示区间 $[l_0, l_1), [l_1, r_1], (r_1, r_0]$ 的
最近公共祖先。设 $D$ 表示若干点最近公共祖先的深度，则：

$$D (x, y) + D (y, z) \leq D (y) + D (x, y, z)$$

考虑再设 $p, q$ 分别为 $LCA (x, y), LCA (y, z)$：

$$D (p) + D (q) \leq D (y) + D (p, q) $$

不难发现 $p, q$ 均为 $y$ 的祖先，不妨钦定 $p$ 深度较小：

$$D (p) + D (q) \leq D (y) + D (p)$$

显然成立。

每一步均为等价转化。于是 $w$ 满足四边形不等式，$F (x)$ 存在凸性。

:::

于是套 wqs 二分即可，时间复杂度 $\mathcal {O} (m \log V)$。

```cpp
%:include <bits/stdc++.h>
using namespace std;

// ...

constexpr int N = 1e6 + 5;
constexpr int Lg= 21;

constexpr int INF = 1e9;

int n, m, kn, a [N], b [N];
vector <int> edg [N];

int dep [N], dfn [N], rnk [N], tim;
int g [Lg][N];

void pre_dfs (int u, int fa) {
	rnk [dfn [u] = ++tim] = u;
	g [0][dfn [u]] = fa;
	if (u > 1)
		dep [u] = dep [fa] + 1;
	for (const int &v : edg [u]) {
		if (v == fa) continue ;
		pre_dfs (v, u);
	}
}

# define GET(x, y) (dfn [(x)] < dfn [(y)] ? (x) : (y))

void init () {
	for (int i = 1; (1 << i) <= n; i++) {
		for (int j = 1; j + (1 << i) - 1 <= n; j++) {
			g [i][j] = GET (g [i - 1][j], g [i - 1][j + (1 << i - 1)]);
		}
	}
}

il int lca (int u, int v) {
	if (u == v) return u;
	if ((u = dfn [u]) > (v = dfn [v])) swap (u, v);
	const int k = __lg (v - u++);
	return GET (g [k][u], g [k][v - (1 << k) + 1]);
}

# define fi first
# define se second
using Stat = pair <i64, int>;

Stat f [N], vm [N];
int stk [N], tp;

il Stat operator + (const Stat &x, const Stat &y) {
	if (x.fi == y.fi) {
		return Stat { x.fi, max (x.se, y.se) };
	}
	return x.fi < y.fi ? x : y;
}

// G (x) = F (x) - x * cost
void solve (i64 cost) {
	f [0] = Stat { 0, 0 }, tp = 0;
	for (int i = 1; i <= m; i++) {

		if (i >= 2) {
			Stat res = f [i - 2];
			while (tp && b [stk [tp]] >= b [i - 1]) {
				res = res + vm [tp];
				--tp;
			}
			
			const i64 val = res.fi + b [i - 1];
			while (tp) {
				const int j = stk [tp];
				const i64 w = vm [tp].fi + b [j];
				if (w < val || w == val && f [j - 1].se > res.se)
					break ;
				--tp;
			}
			
			stk [++tp] = i - 1;
			vm [tp] = res;
		}

		f [i] = {
			f [i - 1].fi + dep [a [i]] - cost,
			f [i - 1].se + 1 };
		
		if (tp) {
			const Stat tmp (
				vm [1].fi + b [stk [1]] - cost,
				vm [1].se + 1);
			f [i] = f [i] + tmp;
		}
	}
}

int main ( /* QAQ */ ) {

	# ifndef ONLINE_JUDGE

	freopen ("ex_celebration_6.in", "r", stdin);
	freopen ("tmp.out", "w", stdout);
	freopen ("err.txt", "w", stderr);

	# endif

	io.read (n), io.read (m), io.read (kn);

	for (int i = 1; i <= m; i++)
		io.read (a [i]);
	for (int i = 1, u, v; i < n; i++) {
		io.read (u), io.read (v);
		edg [u].emplace_back (v);
		edg [v].emplace_back (u);
	}

	pre_dfs (1, 0);
	init ();

	for (int i = 1; i < m; i++) {
		b [i] = dep [lca (a [i], a [i + 1])];
		// fprintf (stderr, "b [%d] = %d\n", i, b [i]);
	}

	i64 l = 0, r = n;
	i64 ans_k, ans_b;

	while (l <= r) {
		const i64 mid = l + r >> 1;
		solve (mid);

		if (f [m].se >= kn) {
			r = mid - 1;
			ans_k = mid;
			ans_b = f [m].fi;
		}
		else {
			l = mid + 1;
		}
	}

	// fprintf (stderr, "%lld + %lld * %d\n", ans_b, ans_k, kn);

	io.write (ans_b + ans_k * kn);
	io.nl ();

	fprintf (stderr, "%.3lf second (s)\n",
		1. * clock () / CLOCKS_PER_SEC);
	return 0;
}
```
