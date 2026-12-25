搜leetcode接雨水时发现的这题。（刚好那个题的做法就是题目的形式化定义）

为了解决此题，显然重点是如何处理

$\sum\limits_{i=1}^n\min(\max\limits_{j=1}^ia_j,\max\limits_{j=i}^na_j)$

同时还要支持单点加操作。

显然，我们可以将 $\min$ 拆开，具体地，上式可以利用艾佛森括号表示如下：

$\sum\limits_{i=1}^n\ \max\limits_{j=i}^n{a_j}[\max\limits_{j=1}^ia_j=\max\limits_{j=1}^na_j] + \sum\limits_{i=1}^n\max\limits_{j=1}^ia_j[\max\limits_{j=1}^ia_j<\max\limits_{j=1}^na_j]$

首先，我们先处理艾佛森括号：

注意到前缀 $\max$ 有单调性，因此可以用一颗线段树维护 $a_n$ 的区间最大值和最小值，然后在其上找到最大的 $k$，使得 $\max\limits_{i=1}^ka_i<\max\limits_{i=1}^na_i$.

具体地，如果左区间的最大值小于全局最大值，且右区间的最小值小于全局最大值，则往右区间递归查找，否则往左区间查找。该时间复杂度为 $O(\log n)$，并且每次修改对其均为单点修改。

接下来，拿到 $k$ 后，上式就为 $\sum\limits_{i=k+1}^n\ \max\limits_{j=i}^n{a_j}+ \sum\limits_{i=1}^k\max\limits_{j=1}^ia_j$

之后，我们再用两个线段树分别维护 $\max\limits_{j=i}^n{a_j}$ 与 $\max\limits_{j=1}^ia_j$ 的区间和，区间最大值和区间最小值。对于一次操作 $a_x←a_x+v$，因为 $v>0$，所以我们可以利用前后缀 $\max$ 的单调性将其转化为区间覆盖问题并以 $O(\log n)$ 的时间复杂度解决。

以前缀 $\max$ 为例，修改操作需要我们将 $[x,n]$ 中维护的所有前缀最大值和 $a_x+v$ 取 $\max$。我们可以利用区间最大值和最小值，将整个区间分为所有元素小于等于 $a_x+v$ 和所有元素大于 $a_x+v$ 的两部分，针对后一部分，我们无需进行操作，而针对前一部分，我们只需要将所有元素替换为 $a_x+v$ 即可。由于前缀和后缀 $\max$ 都具有单调性，因此其时间复杂度为 $O(\log n)$。
```cpp
#include <stdio.h>
#include <algorithm>
using namespace std;
typedef long long i64;
const i64 N = 1e5 + 10, M = 1e11 + 1e6 + 10;
i64 a[N + 1], f[2][N + 1], tre_max[4 * N + 1], tre_min[4 * N + 1], tre[2][4 * N + 1], tre_min1[2][4 * N + 1], tre_max1[2][4 * N + 1], lazy[2][4 * N + 1];
void build(int st, int ed, int p)
{
	if (st == ed)
	{
		tre_max[p] = tre_min[p] = a[st];
		return;
	}
	int m = (st + ed) >> 1;
	build(st, m, p << 1);
	build(m + 1, ed, p << 1 | 1);
	tre_max[p] = max(tre_max[p << 1], tre_max[p << 1 | 1]);
	tre_min[p] = min(tre_min[p << 1], tre_min[p << 1 | 1]);
}
int find_max(int st, int ed, i64 x, int p)
{
	if (st == ed)
		return st;
	int m = (st + ed) >> 1;
	if (tre_max[p << 1] < x && tre_min[p << 1 | 1] < x)
		return find_max(m + 1, ed, x, p << 1 | 1);
	return find_max(st, m, x, p << 1);
}
void update_max(int st, int ed, int k, i64 x, int p)
{
	if (st == ed)
	{
		tre_max[p] = max(tre_max[p], x);
		return;
	}
	int m = (st + ed) >> 1;
	if (k <= m)
		update_max(st, m, k, x, p << 1);
	else
		update_max(m + 1, ed, k, x, p << 1 | 1);
	tre_max[p] = max(tre_max[p << 1], tre_max[p << 1 | 1]);
	tre_min[p] = min(tre_min[p << 1], tre_min[p << 1 | 1]);
}
void build1(int st, int ed, int p)
{
	lazy[0][p] = lazy[1][p] = 0;
	if (st == ed)
	{
		tre[0][p] = f[0][st], tre[1][p] = f[1][st];
		tre_max1[0][p] = f[0][st], tre_max1[1][p] = f[1][st];
		tre_min1[0][p] = f[0][st], tre_min1[1][p] = f[1][st];
		return;
	}
	int m = (st + ed) >> 1;
	build1(st, m, p << 1);
	build1(m + 1, ed, p << 1 | 1);
	tre[0][p] = tre[0][p << 1] + tre[0][p << 1 | 1];
	tre[1][p] = tre[1][p << 1] + tre[1][p << 1 | 1];
	tre_max1[0][p] = max(tre_max1[0][p << 1], tre_max1[0][p << 1 | 1]);
	tre_max1[1][p] = max(tre_max1[1][p << 1], tre_max1[1][p << 1 | 1]);
	tre_min1[0][p] = min(tre_min1[0][p << 1], tre_min1[0][p << 1 | 1]);
	tre_min1[1][p] = min(tre_min1[1][p << 1], tre_min1[1][p << 1 | 1]);
}
void pushdown(int l, int r, int p, int id)
{
	if (!lazy[id][p])
		return;
	int m = (l + r) >> 1;
	i64 lenl = m - l + 1, lenr = r - m;
	tre[id][p << 1] = lenl * lazy[id][p], tre_max1[id][p << 1] = tre_min1[id][p << 1] = lazy[id][p], lazy[id][p << 1] = lazy[id][p];
	tre[id][p << 1 | 1] = lenr * lazy[id][p], tre_max1[id][p << 1 | 1] = tre_min1[id][p << 1 | 1] = lazy[id][p], lazy[id][p << 1 | 1] = lazy[id][p];
	lazy[id][p] = 0;
}
void modify(int st, int ed, int l, int r, i64 x, int p, int id)
{
	if (tre_min1[id][p] > x)
		return;
	if (l <= st && ed <= r && tre_max1[id][p] <= x)
	{
		i64 len = ed - st + 1;
		tre[id][p] = len * x, tre_max1[id][p] = tre_min1[id][p] = x, lazy[id][p] = x;
		return;
	}
	pushdown(st, ed, p, id);
	int m = (st + ed) >> 1;
	if (l <= m)
		modify(st, m, l, r, x, p << 1, id);
	if (m < r)
		modify(m + 1, ed, l, r, x, p << 1 | 1, id);
	tre[id][p] = tre[id][p << 1] + tre[id][p << 1 | 1];
	tre_max1[id][p] = max(tre_max1[id][p << 1], tre_max1[id][p << 1 | 1]);
	tre_min1[id][p] = min(tre_min1[id][p << 1], tre_min1[id][p << 1 | 1]);
}
i64 sum(int st, int ed, int l, int r, int p, int id)
{
	if (l > r)
		return 0;
	if (l <= st && ed <= r)
		return tre[id][p];
	pushdown(st, ed, p, id);
	int m = (st + ed) >> 1;
	i64 ans = 0;
	if (l <= m)
		ans += sum(st, m, l, r, p << 1, id);
	if (m < r)
		ans += sum(m + 1, ed, l, r, p << 1 | 1, id);
	return ans;
}
void solve()
{
	int n;
	scanf("%d", &n);
	i64 s = 0;
	for (int i = 1; i <= n; ++i)
	{
		scanf("%lld", &a[i]);
		f[0][i] = max(f[0][i - 1], a[i]);
		s += a[i];
	}
	for (int i = n; i >= 1; --i)
		f[1][i] = max(f[1][i + 1], a[i]);
	build(0, n, 1);
	build1(1, n, 1);
	int q;
	scanf("%d", &q);
	while (q--)
	{
		int x, v;
		scanf("%d%d", &x, &v);
		a[x] += v, s += v;
		update_max(0, n, x, a[x], 1);
		modify(1, n, x, n, a[x], 1, 0);
		modify(1, n, 1, x, a[x], 1, 1);
		int k = find_max(0, n, tre_max[1], 1);
		i64 ans = sum(1, n, 1, k, 1, 0) + sum(1, n, k + 1, n, 1, 1) - s;
		printf("%lld\n", ans);
	}
	for (int i = 1; i <= n + 1; ++i)
		f[0][i] = f[1][i] = 0;
}
int main(void)
{
	int T;
	scanf("%d", &T);
	while (T--)
		solve();
	return 0;
}
```
