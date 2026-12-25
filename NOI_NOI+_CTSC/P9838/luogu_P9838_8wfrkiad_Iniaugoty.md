正解是数据分治的题真的是太吊了。~~也可能是我见识太少。~~

#### $n \le 10$

直接枚举全排列。

#### $k \le 2$

根据定义，具有相同 $f(x)$ 值的数一定是很多的，随便交换其中几个都能得到一样的优美度，那么应当有好几个最小值。那么求最小值就行了。

拆贡献，显然有 $\displaystyle \sum _ {l = 1} ^ {n} \sum _ {r = l} ^ {n} \sum _ {i = l} ^ r f(p _ i) = \sum _ {i = 1} ^ {n} f(p _ i) \times i (n - i + 1)$（也就是满足 $l \in [1, i], r \in [i, n]$ 的有序对 $(l, r)$ 一共有 $i (n - i + 1)$ 个）。

设 $a _ i = f(i), b _ i = i  (n - i + 1)$，即对 $a, b$ 排序最小化 $\displaystyle \sum _ {i = 1} ^ {n} a _ i \times b _ i$。先对 $a$ 升序排序，考虑要怎样的 $b$。若 $a _ i \times b _ i + a _ j \times b _ j < a _ i \times b _ j +  a _ j \times b _ i$ 则 $b _ i$ 是在 $b _ j$ 前面的。移项得 $(a _ i - a _ j) \times b _ i < (a _ i - a _ j) \times b _ j$，由于 $a _ i < a _ j$，直接约掉得 $b _ i > b _ j$。即对 $a$ 升序排序，对 $b$ 降序排序，可以得到最小值。

#### $n \in [10 ^ 5, 10 ^ 6]$

相当诈骗。将 $f(1) \sim f(n)$ 的值写出来，可以得到一个 $1, 2, 1, 3, 1, 2, 1, 4, 1, 2, 1, 3, 1, 2, 1, 5, \cdots$ 这样的数列。观察可以发现，$1$ 出现了约 $\dfrac{n}{2}$ 次，$2$ 出现了约 $\dfrac {n} {4}$ 次，$i$ 出现了约 $\dfrac {n} {2 ^ i}$ 次。那么相同的优美度应当有至少 $\displaystyle \prod _ {i = 1} ^ {\log _ 2 n} (\dfrac {n} {2 _ i}) !$ 个。当 $n \ge 29$ 时，这个值就已远大于 $10 ^ {18}$，但 $k \le 10 ^ {18}$。那么在 $n \ge 29$ 时答案就与 $k$ 无关，更何况 $10 ^5$，直接用上一部分的方法求最小值即可。

#### $n \le 10 ^ 6$

比上一部分多了一个 $n \le 28$ 要解决。考虑 DP。

由于 $a$ 中出现的数字种类很少，最多只有到 $\lceil \log _ 2 28 \rceil=5$ 种，可以考虑枚举每个数的出现次数。又由于优美度的值域较小，经过计算，发现只有 $10 ^ 4$ 左右，可以求出得到每种优美度的排列数。
设 $dp _ {a, b, c, d, e, s}$ 表示前 $f = a + b + c + d + e$ 个数中有 $a$ 个 $1$，$b$ 个 $2$，$c$ 个 $3$，$d$ 个 $4$，$e$ 个 $5$，优美度为 $s$ 的方案数。这样只要找到最小的 $i$ 满足 $\displaystyle \sum _ {j = 1} ^ {i} dp _ {a, b, c, d, e, j} \ge k$ 即为答案。

转移显然，枚举第 $f$ 位是什么数，但比较繁琐：

$$dp _ {a, b, c, d, e, s} =
\begin{aligned}
& dp _ {a - 1, b, c, d, e, s - f(n - f + 1)} \times (ct _ {1} - a + 1) \\
&+ dp _ {a, b - 1, c, d, e, s - 2 f(n - f + 1)} \times (ct _ {2} - b + 1) \\
&+ dp _ {a, b, c - 1, d, e, s - 3 f(n - f + 1)} \times (ct _ {3} - c + 1) \\
&+ dp _ {a, b, c, d - 1, e, s - 4 f(n - f + 1)} \times (ct _ {4} - d + 1) \\
&+ dp _ {a, b, c, d, e - 1, s - 5 f(n - f + 1)} \times (ct _ {5} - e + 1) \\
\end{aligned} $$

其中 $ct _ i$ 表示序列 $a$ 中数字 $i$ 的出现次数。

注意要处理一下不合法状态越界问题。

时间复杂度不太好分析，你可以认为有约 $16 \times 9 \times 5 \times 3 \times 2 \times 10 ^ 4 \times 5$ 的计算次数。

#### $n \le 10 ^ {18}$

$n \le 28$ 的情况还是照上一部分来做，$n \ge 29$ 的情况下求最小值的过程需要优化。

那种搞法是将 $a, b$ 两数组排序，实际上可以 $\mathcal O (n)$ 的模拟，把 $a$ 中的数从大到小、从两边到中间放，这样大数对应了 $b$ 的小数，小数对应了大数。这里要加速这个过程。

一个数字在 $a$ 中的出现次数很好求，找找规律就出来了，那样就很好搞一搞某个数对应的 $b$ 的区间（可能是左右两个），对优美度的贡献也很好算。设 $x$ 对应了区间 $[l, r]$，那么其贡献就是 $x \times \displaystyle \sum _ {i = l} ^ {r} b _ i$。

$\displaystyle \sum _ {i = l} ^ {r} b _ i$ 要推一推。具体地，

$$\begin{aligned} \sum _ {i = l} ^ {r} b _ i
&=\sum _ {i = l} ^ {r} i(n - i + 1)\\
&= (n \times \sum _ {i = l} ^ {r} i) - (\sum _ {i = l} ^ {r} i ^ 2) + (\sum _ {i = l} ^ {r} i)\\
&= \frac{(n + 1)(l + r)(r - l + 1)}{2} - \frac{r (r + 1) (2r + 1) - l (l - 1) (2l - 1)}{6}
\end{aligned}$$

~~这么好看的式子就不用再化简了吧~~。

时间复杂度是 $\mathcal O (\log n)$，即 $a$ 中不同数字个数。

***

完整代码如下，实现对我这种啥笔来说还是很有细节的，调了好久：

```cpp
#include <bits/stdc++.h>

#define int LL
#define F(i, a, b) for(int i = a; i <= (b); ++i)
#define dF(i, a, b) for(int i = a; i >= (b); --i)

using namespace std;
typedef long long LL;
typedef unsigned long long ull;
const int mod = 998244353;
const int inv2 = 499122177;
const int inv6 = 166374059;
const int M = 1e4;

int _, n, k, ans;

int ct[6], dp[16][9][5][3][2][M + 5];
int lowbit(int x) { return x & -x; }
int f(int x) { return log2(lowbit(x)) + 1; }
void Solve1() {
	dp[0][0][0][0][0][0] = 1;
	F(i, 1, 5) ct[i] = 0;
	F(i, 1, n) ++ct[f(i)];
	F(a, 0, ct[1]) F(b, 0, ct[2]) F(c, 0, ct[3]) F(d, 0, ct[4]) F(e, 0, ct[5]) F(s, 1, M) {
		int f = a + b + c + d + e;
		f = f * (n - f + 1);
		dp[a][b][c][d][e][s] = 0;
		if (a && s >= 1 * f) dp[a][b][c][d][e][s] += dp[a - 1][b][c][d][e][s - 1 * f] * (ct[1] - a + 1);
		if (b && s >= 2 * f) dp[a][b][c][d][e][s] += dp[a][b - 1][c][d][e][s - 2 * f] * (ct[2] - b + 1);
		if (c && s >= 3 * f) dp[a][b][c][d][e][s] += dp[a][b][c - 1][d][e][s - 3 * f] * (ct[3] - c + 1);
		if (d && s >= 4 * f) dp[a][b][c][d][e][s] += dp[a][b][c][d - 1][e][s - 4 * f] * (ct[4] - d + 1);
		if (e && s >= 5 * f) dp[a][b][c][d][e][s] += dp[a][b][c][d][e - 1][s - 5 * f] * (ct[5] - e + 1);
	}
	int sum = 0;
	F(i, 1, M) {
		sum += dp[ct[1]][ct[2]][ct[3]][ct[4]][ct[5]][i];
		if (sum >= k) { ans = i; break; }
	}
	return ;
}

int sum(int l, int r) {
	if (l > r) return 0;
	l %= mod, r %= mod;
	int s1 = (n + 1) % mod * (l + r) % mod * (r - l + 1) % mod * inv2 % mod;
	int s2 = r * (r + 1) % mod * (2 * r + 1) % mod * inv6 % mod;
	int s3 = l * (l - 1) % mod * (2 * l - 1) % mod * inv6 % mod;
	return ((s1 - s2 + s3) % mod + mod) % mod;
}
void Solve2() {
	int l = 1, r = n, c, dl, dr;
	dF(i, log2(n) + 1, 1) {
		c = (n >> i - 1) - (n >> i);
		dl = c >> 1, dr = c - dl;
		if (l < n - r + 1) swap(dl, dr);
		ans = (ans + i * sum(l, l + dl - 1)) % mod,
		ans = (ans + i * sum(r - dr + 1, r)) % mod;
		l += dl, r -= dr;
	}
	return ;
}

signed main() {
	freopen("npc.in", "r", stdin);
	freopen("npc.out", "w", stdout);
	ios::sync_with_stdio(0);
	cin.tie(0), cout.tie(0);
	cin >> _;
	while (_--) {
		cin >> n >> k;
		ans = 0;
		if (n >= 29 || k <= 2) Solve2();
		else Solve1();
		cout << ans << "\n";
	}
	return 0;
}
```
