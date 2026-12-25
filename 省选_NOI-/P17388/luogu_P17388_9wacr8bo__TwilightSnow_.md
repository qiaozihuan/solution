[更好的食用方式？](https://www.cnblogs.com/blogs-of-TwilightSnow/p/23291262)

模拟赛的时候考到了这一题，虽然没有写出来正解，~~但是还是靠神秘剪枝创过去了~~。

但是正解还是很有必要学的。

很容易想到，先让 $n \ge m$，那么此时 $m \le 20$，可以状压 DP。设 $f_{i, S}$ 表示前 $i$ 开启的最多的服务器，$g_{i,S}$ 记录其方案数。转移方程式：

$$ f_{i, S_1} = \max\{f_{i-1, S_2} + \operatorname{Count}(S_1)\}. $$

$$ g_{i, S_1} = \begin{cases}
   g_{i-1,S_2} &\text{if } f_{i, S_1} < f_{i-1, S_2} + \operatorname{Count}(S_1) \\
   g_{i, S_1} + g_{i-1, S_2} &\text{if } f_{i, S_1} = f_{i-1, S_2} + \operatorname{Count}(S_1) \\  g_{i, S_1} &\text{otherwise}
\end{cases} $$

其中，$\operatorname{Count}(S_1)$ 表示 $S_1$ 二进制下的 $1$ 的个数。并且 $S_1, S_2$ 满足 $S_1$ 是合法的，$S_2$ 是合法的，并且他们之间没有相同的一位都是 $1$（即 $S_1 \land S_2 = 0$）。

时间复杂度 $O(n 4^{m})$，无法通过。

发现满足 $S_1 \land S_2 = 0$ 的 $S_2$ 必须是 $S_1$ 的补集的子集，那么改为枚举子集，时间复杂度降到 $O(n3^m)$。但是仍然无法通过。

通过刚才的思考我们想到，是否可以记录一个类似前缀和的子集前缀和，来辅助我们计算，以达到降低时间复杂度的方法。这就这就不得不引入 SOS DP。

:::info[SOS DP]{open}

发现如果要快速计算子集和，我们必须要在每个状态之间建立某些关系。设计一个状态 $f_{S, i}$ 表示 $s$ 的所有满足和 $s$ 不同的位置小于 $i$ 子集，即 $\{x | x \in S \land s \oplus x < 2^{i+1} \}$。

那么分类讨论：

1. 若第 $i$ 位为 $0$，那么 $S$ 和 $x$ 这一位都是 $0$，直接看前一位即可，$f_{S,i} \gets f_{S, i-1}$。
2. 若第 $i$ 为为 $1$，那么这一位 $x$ 是 $0$ 是 $1$ 都行，所以：
   1. $f_{S,i} \gets f_{S, i-1}$。
   2. $f_{S, i} \gets f_{S \oplus 2^{i}, i-1}$。

这样未免有点浪费内存，所以我们再滚动数组一下就得到了我们常见的 SOS DP 写法。时间复杂度 $O(|S|2^{|S|})$。

给个好图（从[codeforces](https://codeforces.com/blog/entry/45223)博客上~~盗~~的，侵删）。

![](https://codeforces.com/predownloaded/b2/de/b2deb315ff5f2d3ecc27eea26f2ae2e5d10d47c3.png)

:::

那么，仿照刚才的思路，我们对 $f_{i, S}$ 和 $g_{i, S}$ 计算出它的子集前缀和即可。发现还可以滚动数组优化一维，并提前筛出对于这一行可行的状态（不优化也可以）。

```
#include <bits/stdc++.h>
using namespace std;
#define rep(i, s, t) for (int i = s; i <= t; i++)
#define pre(i, s, t) for (int i = s; i >= t; i--)
namespace OI {
#ifdef _WIN32
#define gc _getchar_nolock
#define pc _putchar_nolock
#else
#define gc getchar_unlocked
#define pc putchar_unlocked
#endif
	inline int rd() {
		int x = 0, f = 1; char c = gc();
		while (!isdigit(c)) { if (c == '-') f = -1; c = gc(); }
		while (isdigit(c)) x = (x << 3) + (x << 1) + c - '0', c = gc();
		return x * f;
	}
	inline void wt(int x) {
		if (x == 0) return pc('0'), void();
		if (x < 0) pc('-'), x = -x;
		string str;
		while (x) str.push_back(x % 10 + '0'), x /= 10;
		pre(i, str.size() - 1, 0) pc(str[i]);
	}
	inline void wt(string str) { for (char &c : str) pc(c); }
}
using namespace OI;
#define V vector
const int MD = 998244353;
signed main() {
//	freopen("square.in", "r", stdin);
//	freopen("square.out", "w", stdout);
	int n = rd(), m = rd(), tot = 0, mx = max(n, m);
	V<V<char>> a(mx + 1, V<char>(mx + 1, 0)), t(mx + 1, V<char>(mx + 1, 0));
	V<V<int>> sta(mx + 1, V<int>{});
	rep(i, 1, n) rep(j, 1, m) {
		a[i][j] = gc();
		while (a[i][j] < '0' || a[i][j] > '2') a[i][j] = gc();
		tot += a[i][j] == '2';
	}
	if (n < m) {
		rep(i, 1, n) rep(j, 1, m) t[j][i] = a[i][m - j + 1];
		swap(n, m);
		rep(i, 1, n) rep(j, 1, m) a[i][j] = t[i][j];
	}
	int full = (1 << m) - 1;
	V<V<int>> f(2, V<int>(1 << m, 0)), g(2, V<int>(1 << m, 0));
	auto join = [&](int p, int x) {
		rep(i, 1, m) if (a[p][i] == '0' && ((x >> (i - 1)) & 1)) return;
		rep(i, 1, m) if (a[p][i] == '2' && !((x >> (i - 1)) & 1)) return;
		rep(i, 2, m) if (((x >> (i - 1)) & 1) && ((x >> (i - 2)) & 1)) return;
		sta[p].push_back(x);
	};	
	rep(i, 1, n) rep(x, 0, full) join(i, x);
	fill(begin(f[0]), end(f[0]), 0);
	fill(begin(g[0]), end(g[0]), 1);
	rep(cur, 1, n) {
		int i = cur & 1, lt = !i;
		fill(begin(f[i]), end(f[i]), -1);
		fill(begin(g[i]), end(g[i]), 0);
		for (int s1 : sta[cur]) {
			int nw = __builtin_popcount(s1), s2 = full ^ s1;
			if (f[lt][s2] == -1) continue;
			if (f[i][s1] == f[lt][s2] + nw) g[i][s1] = (1ll * g[i][s1] + g[lt][s2]) % MD;
			else if (f[i][s1] < f[lt][s2] + nw) f[i][s1] = f[lt][s2] + nw, g[i][s1] = g[lt][s2];
		}
		rep(j, 0, m - 1) rep(s, 0, full) if ((s >> j) & 1) {
			int ss = s ^ (1 << j);
			if (f[i][s] == f[i][ss]) g[i][s] = (1ll * g[i][s] + g[i][ss]) % MD;
			else if (f[i][s] < f[i][ss]) f[i][s] = f[i][ss], g[i][s] = g[i][ss];
		}
	}
	wt(f[n & 1][full] - tot), wt(" "), wt(g[n & 1][full]), wt("\n"); // 要减去已经打开的
	return 0;
}
/*
2 3
111
101
*/
```
