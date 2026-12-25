首先把选手按照真实分数降序排列，然后想到一个简易 dp：设 $f_{i,j}$ 表示前 $i$ 名选手公开了 $j$ 道题、且公开的方案合法时，第 $j$ 名选手的分数下界最高是多少。

在阅读下文之前，首先你需要知道：如果一名选手公布了 $j$ 道题，这些题的分数总和为 $s$，那么这名选手的可能分数区间是 $[s,s+(m-j)K]$。

下令 $a_{i,j}$ 表示**排序后**第 $i$ 个人第 $j$ 道题的得分，$n$ 表示原题的 $N$，$m$ 表示原题的 $M$，**$K$ 表示原题的 $K$**，$id_i$ 表示**排序后**第 $i$ 名选手**原来的序号**。容易有转移：

$$
f_{i,j}=\max_{0\le k\le \min(m,j)}\max_{S\subseteq\{1,2,\dots,m\}\wedge|S|=k}\left\{\sum_{p\in S}a_{i,p}\ \Big|\ \sum_{p\in S}a_{i,p}+(m-k)K\le f_{i-1,j-k}-[id_{i-1}>id_i]
\right\}
$$

我们来逐项拆解：
-	$\displaystyle\max_{0\le k\le \min(m,j)}$ 表示当前选手公布了 $k$ 道题；
-	$\displaystyle\max_{S\subseteq\{1,2,\dots,m\}\wedge|S|=k}$ 表示当前选手公布了 $S$ 中的题；
-	$f_{i-1,j-k}-[id_{i-1}>id_i]$ 表示当前选手分数最高上界，$\displaystyle\sum_{p\in S} a_{i,p}+(m-k)K$ 表示当前选手分数实际上界；
-	$\sum_{p\in S}a_{i,p}$ 表示当前选手分数下界。

由于 $f_{i-1,j-k}-[id_{i-1}>id_i]$ 这一项和 $S$ 无关，所以这个转移式子可以正确使用背包处理，背包大小是 $O(mK)$ 的，枚举 $k$ 又要多一个 $m$，总复杂度 $O(nm^2K)$。为了缩小背包大小，如果当前人下界大于下一个人的分数总和（也即下一个人的最低分数上界），那这个方案就是不合法的，可以跳过，那么所有 $n$ 个人的背包总大小就是 $O(mK)$ 的，这样总复杂度 $O(nmK)$，自信的小朋友们可以开始写了。

但是我非常的不自信，我认为这个常数令人感到恐惧，于是思考了怎么优化。我们能不能在算法上也把 $f$ 和背包分开呢？答案是可以的。记 $b_{k,j}$ 表示能否找到 $j$ 道题使得他们的分数之和为 $k$，这个可以用 $01$ 背包简单在 $O\left(\dfrac{nmK}{\omega}\right)$ 的总时间复杂度内维护；又记 $mxlb_{j,k}$ 表示 $\max\{k'\mid b_{k',j}\wedge k'\le k\}$，就是用 $j$ 个数能凑出来的小于 $k$ 的最大数。

这样，每次转移时，计算出 $f_{i-1,j-k}-[id_{i-1}>id_i]$ 后，就可以用 $mxlb_{k,f_{i-1,j-k}-[id_{i-1}>id_i]-(m-k)K}$ 直接转移了。时间复杂度依然 $O(nmK)$，但是由于背包的时间复杂度变为了 $O\left(\dfrac{nmK}{\omega}\right)$，所以可以通过。

代码（当时我写的 $f_{i,j}$ 表示的是前 $i$ 名选手隐藏了 $j$ 道题，为了便于讲解换成了前 $i$ 名选手公开了 $j$ 道题，但是实际上本质不变）：

```cpp
#include <bitset>
#include <cstdio>
#include <algorithm>
const int inf = 1e9;
inline void read(int &x)
{
	x = 0;
	char c = getchar();
	while (c < '0' || c > '9')
		c = getchar();
	for (; c >= '0' && c <= '9'; c = getchar())
		x = (x << 3) + (x << 1) + (c & 15);
}
struct Grade { int i, a[107]; } a[20007];
int n, m, K, V, ans, f[2][107], mxlb[107][10007];
std::bitset<107> b[2][10007];
int main()
{
	read(n), read(m), read(K), V = m * K;
	for (int i = 1; i <= n; a[i].i = i, ++i)
		for (int j = 1; j <= m; ++j)
			read(a[i].a[j]), a[i].a[0] += a[i].a[j];
	std::sort(a + 1, a + n + 1, [&](const Grade &x, const Grade &y) { return x.a[0] == y.a[0] ? x.i < y.i : x.a[0] > y.a[0]; });
	for (int i = 0; i <= m; ++i)
		f[0][i] = -inf;
	f[0][0] = V;
	for (int i = 1, L; i <= n; ++i)
	{
		L = a[i].a[0] - a[i + 1].a[0];
		for (int j = 0; j <= L; ++j)
			b[0][j].reset();
		b[0][L].set(0);
		for (int j = 1; j <= m; ++j) // 01 背包，用 bitset 优化
		{
			for (int k = 0; k <= L; ++k)
				b[1][k].reset();
			for (int k = 0; k <= L; ++k)
				if (b[0][k].any()) // 考虑剪枝
					b[1][k] |= b[0][k], k - a[i].a[j] >= 0 && (b[1][k - a[i].a[j]] |= (b[0][k] << 1), true); // 注意这里 b[k][j] 的意思是隐藏了 j 道题
			for (int k = 0; k <= L; ++k)
				std::swap(b[0][k], b[1][k]);
		}
		for (int j = 0, mx; j <= m && (mx = -inf); ++j)
			for (int k = 0; k <= L; ++k)
				b[0][k].test(j) && (mx = a[i + 1].a[0] + k), mxlb[j][k] = mx; // 计算 mxlb，同理这里的 j 也是隐藏了 j 道题
		for (int j = 0; j <= m; ++j)
			f[1][j] = -inf;
		for (int j = 0, mxk; j <= m; ++j)
			if ((mxk = f[0][j] - (a[i - 1].i > a[i].i) - a[i + 1].a[0]) >= 0 && (mxk = std::min(m - j, mxk / K), true))
				for (int k = 0, ub; k <= mxk; ++k) // ub 表示下界的最大值，也即选 j 个数的 Σa 允许达到的最大值
					ub = f[0][j] - (a[i - 1].i > a[i].i) - k * K, f[1][j + k] = std::max(f[1][j + k], mxlb[k][ub >= a[i].a[0] ? L : ub - a[i + 1].a[0]]);
		std::swap(f[0], f[1]);
	}
	for (int i = m; i; --i)
		if (f[0][i] > -inf && (ans = i))
			break;
	printf("%d", n * m - ans);
	return 0;
}
```
