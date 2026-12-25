简单哈希题

----------

可以发现对于任意一个矩阵 $(x_1, y_1, x_2, y_2)$，有四种范围选择方式：

+ $\{ (x, y) \mid x \in (x_1, x_2) \land y \in (y_1, y_2)\}$
+ $\{ (x, y) \mid x \in (x_1, x_2) \land y \not\in (y_1, y_2)\}$
+ $\{ (x, y) \mid x \not\in (x_1, x_2) \land y \in (y_1, y_2)\}$
+ $\{ (x, y) \mid x \not\in (x_1, x_2) \land y \not\in (y_1, y_2)\}$

（$x_1, y_1, x_2, y_2$ 是格点坐标，而 $x, y$ 是格子坐标，两者意义不一致，所以上面的括号仅仅表示区间而不表示开闭，意会即可。下同）

然后还可以发现，最终得到的区域一定可以通过平移，得到一个完整的矩形。

这个拼凑出的答案矩形的宽度只和每个矩形覆盖 $x$ 范围的选择（选择 $\in$ 还是 $\not\in$）有关，而与覆盖 $y$ 范围的选择无关；同样地，其高度也只与 $y$ 覆盖范围有关。

因此，矩形横纵坐标的选择互不干扰。我们完全可以分别求出宽度的最大值和高度的最大值，再直接乘起来即可。

那么二维问题就被转化成了一维问题，以 $x$ 轴为例：

> 有 $n$ 个区间 $(x_1, x_2)$，每个区间可以选择以 $(x_1, x_2)$ 形式或者 $(0, x_1) \cup (x_2, X)$ 覆盖在长为 $X$ 的区间上。
>
> 求在所有 $2^n$ 种覆盖方式选择方案中，使得总区间上被所有区间覆盖的段的最大长度。

----------

想到这样一种方法是容易的：

> 对于总区间上的每一个段 $i$，找出其被哪些区间以 $(x_1, x_2)$ 方式覆盖，设覆盖它的区间集合为 $S_i$。
>
> 那么将所有的 $S_i$ 存下来，出现次数最多的集合就是最优选择方案（此集合中出现的区间选择原形态，否则选择反形态），它出现的次数就是答案。

然而，这样做即使离散化并且用 `bitset` 表示集合，时空复杂度也是 $O(\frac{n^2}{\omega})$ 级别的，无法接受。

----------

上面做法的瓶颈在于，每一个 $S_i$ 都需要 $O(n)$ 级别的时空复杂度来构建和储存。

要优化掉这一点，我们需要**随机化哈希**。

仍然是先将总区间上的段全部离散化，然后对于每一个区间 $(x_1, y_1)$，我们都给它赋一个随机的哈希值。

那么要表示一个 $S_i$，我们只需要存下它的里面区间哈希值的和（或者异或和）就行了。这样不同的集合哈希值相同的概率极小，具体多小可以参考 @[agicy](https://www.luogu.com.cn/user/38502) 大佬的[题解](https://www.luogu.com.cn/article/e37huuox)，~~因为我也不会算~~。

如此一来，空间复杂度被缩成了 $O(1)$，至于时间复杂度也好解决，只需要使用差分即可，毕竟是离线的区间加法单点查询。

最后用一个 `map`/`unordered_map` 即可统计每一个哈希值的出现次数并找到最大值。

----------

时间复杂度 $O(n \log n)$，那一个 $\log$ 来自离散化排序。

```cpp
#include <random>
#include <iostream>
#include <algorithm>
#include <unordered_map>
using namespace std;

typedef pair<int, int> PII;
typedef unsigned long long ULL;
constexpr int MAXQ = 5e5 + 5;
int q, n, m;
PII rx[MAXQ], ry[MAXQ];

int disc[MAXQ * 2], dlen;
ULL rval[MAXQ];
ULL dif[MAXQ * 2], sum[MAXQ * 2];
int Calc(PII r[], int l)
{
	dlen = 0;
	for (int i = 1; i <= q; i++)
	{
		disc[++dlen] = r[i].first;
		disc[++dlen] = r[i].second;
	}
	disc[++dlen] = l;
	sort(disc + 1, disc + dlen + 1);
	dlen = unique(disc + 1, disc + dlen + 1) - (disc + 1);
	
	mt19937_64 engine(random_device{}());
	fill(dif + 1, dif + dlen + 1, 0);
	for (int i = 1; i <= q; i++)
	{
		rval[i] = engine();
		r[i].first = lower_bound(disc + 1, disc + dlen + 1, r[i].first) - disc;
		r[i].second = lower_bound(disc + 1, disc + dlen + 1, r[i].second) - disc;
		dif[r[i].first + 1] += rval[i], dif[r[i].second + 1] -= rval[i];
	}
	unordered_map<ULL, int> ump;
	int res = 0;
	for (int i = 1; i <= dlen; i++)
	{
		sum[i] = sum[i - 1] + dif[i];
		res = max(res, ump[sum[i]] += disc[i] - disc[i - 1]);
	}
	return res;
}

int main()
{
	ios::sync_with_stdio(false);
	cin.tie(nullptr), cout.tie(nullptr);
	
	cin >> q >> n >> m;
	for (int i = 1; i <= q; i++)
	{
		cin >> rx[i].first >> ry[i].first >> rx[i].second >> ry[i].second;
		if (rx[i].first > rx[i].second) swap(rx[i].first, rx[i].second);
		if (ry[i].first > ry[i].second) swap(ry[i].first, ry[i].second);
	}
	cout << 1LL * Calc(rx, n) * Calc(ry, m) << '\n';
	return 0;
}
```
