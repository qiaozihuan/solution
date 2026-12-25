如果你做过这题的弱化版 [P6146](https://www.luogu.com.cn/problem/P6146) 就有一种非常自然并且好想好写的做法。

首先对于区间并集联块，就算直接模拟也不好快速维护连通块个数，更别说打暴力了。不难发现，对于一个集合如果我们新加入的区间满足一定条件在足够右的地方，那么这个并集的连通块个数要么不变，要么加一。不难发现这个足够右的地方就是满足加入的区间左端点一定要大于第二右连通块的右端点。区间之间右端点与左端点的偏序关系是不好维护的，但是我们发现第二右的连通块右端点一定在最右联通块左端点的左边，而连通块左端点一定是某一个区间集合的左端点，所以我们只要满足加入的左端点单调就能维护上述这个优良的性质，此时直接对左端点排序即可。

上述废话了这么多，其实是为了大家更加直观的明白这题与弱化版为什么要按左端点排序的原因。

现在我们思考一下为什么这题不能像弱化版一般直接开一个桶做。原因是我们的确能维护联通块个数 $k$ 次方和，但是在次方下我们想要加一就歇菜了。

首先我们要解决的问题是怎么做到这个加一然后套用弱化版做法。一个非常 naive 的想法就是直接维护每个答案的出现次数，但这样答案的上限是 $n$ 的，不可取。对于 $\sum (a+1)^k$ 这样的式子，由于 $k$ 的范围小，我们可以把式子拆分为 $\sum \sum_{i=0}^{k}\binom{k}{i}a^i$，然后我们把第二个求和提前为 $\sum_{i=0}^{k}\binom{k}{i}\sum a^i$。于是我们发现我们只需要维护联通块个数 $[1,k]$ 次方和就能 $O(k)$ 转移。

在弱化版中，从上一步能直接乘二转移的原因是这个东西对于任何一种情况都能直接做加法，加入这个新线段对于以前每种情况都可选或不可选这条线段，然后额外计算这条线段能产生多少加一贡献即可。但是我们上面废老大劲就为了解决这个加一的转移，已经说明其不能直接做加法，而我们发现这个加一的东西只跟与最后一段选的区间的关系有关，为了方便转移，我们钦定所有情况在其右端点处计算贡献。于是我们分类讨论（注意我们满足左端点加入的顺序单调，才能进行以下的讨论，对于下文可以准备画图理解）。

设加入的区间为 $p$，我们对所有右端点最右在 $q$ 的位置的子集总和进行讨论，且加入区间的左右端点为 $l$ 和 $r$。由于题目满足所有区间左右端点均不等，于是这里对于偏序关系是否带等于号没有做精细处理。

对于 $q<l$ 时，这时所有子集在加入这条线段后均会使得连通块个数加一，并且最右右端点变为 $r$。那么我们直接套用上述维护加一的转移即可。

对于 $l<q<r$ 时，这时所有子集在加入这条线段会使得连通块个数不变，并且最右右端点变为 $r$。此时直接对于每个幂做累和即可。

对于 $r<q$ 时，这时所有子集在加入这条线段会使得连通块个数不变，但此时最右右端点**仍为 $q$ 处**。这时我们不能直接修改 $r$ 位置上的值了，我们要对在 $q$ 上的值乘二。

最后，对于从空集加入一条边的转移，我们钦定所有位置上维护的幂和都不包括空集的情况，而是在最后统计的时候对于 $r$ 上所有幂次都加一表示只存在这一个区间的情况，这样可以有效防止出现 $0^0$ 未定义的行为。

然后统计一下我们要做什么操作。区间和查询，区间做乘法，单点赋值。线段树经典操作，直接维护即可，时间复杂度 $O(nk \log n+nk^2)$。

```cpp
#include <bits/stdc++.h>
#define N 100010
#define M N << 3
#define mod 1000000007
#define int long long
#define ls nw << 1
#define rs nw << 1 | 1
using namespace std;
int C[15][15];
int n, k;
pair<int, int> p[N];
int seg[15][M], tag[M], val[15];
void build(int nw, const int& l, const int& r)
{
	tag[nw] = 1;
	if (l == r) return;
	int mid = (l + r) >> 1;
	build(ls, l, mid);
	build(rs, mid + 1, r);
}
inline void upda(const int& nw) { for (int i = 0; i <= k; i++) seg[i][nw] = (seg[i][ls] + seg[i][rs]) % mod; }
inline void tms(const int& nw, const int& v) { tag[nw] = tag[nw] * v % mod; for (int i = 0; i <= k; i++) seg[i][nw] = seg[i][nw] * v % mod; }
inline void pud(const int& nw) { if (tag[nw] != 1) tms(ls, tag[nw]), tms(rs, tag[nw]), tag[nw] = 1; }
void chg(int nw, const int& l, const int& r, const int& p)
{
	if (l == r) { for (int i = 0; i <= k; i++) seg[i][nw] = val[i]; return; }
	int mid = (l + r) >> 1; pud(nw);
	if (p <= mid) chg(ls, l, mid, p);
	else chg(rs, mid + 1, r, p);
	upda(nw);
}
void modify(int nw, const int& l, const int& r, const int& pl, const int& pr)
{
	if (pl <= l && r <= pr) return tms(nw, 2);
	int mid = (l + r) >> 1; pud(nw);
	if (pl <= mid) modify(ls, l, mid, pl, pr);
	if (mid < pr) modify(rs, mid + 1, r, pl, pr);
	upda(nw);
}
int res[15];
void query(int nw, const int& l, const int& r, const int& pl, const int& pr, int res[])
{
	if (pl <= l && r <= pr) { for (int i = 0; i <= k; i++) res[i] = (res[i] + seg[i][nw]) % mod; return; }
	int mid = (l + r) >> 1; pud(nw);
	if (pl <= mid) query(ls, l, mid, pl, pr, res);
	if (mid < pr) query(rs, mid + 1, r, pl, pr, res);
}
signed main()
{
	cin >> n >> k;
	for (int i = 1; i <= n; i++) cin >> p[i].first >> p[i].second;
	for (int i = 0; i <= k; i++)
	{
		C[i][0] = 1;
		for (int j = 1; j <= i; j++) C[i][j] = (C[i - 1][j] + C[i - 1][j - 1]) % mod;
	}
	build(1, 1, 2 * n);
	sort(p + 1, p + 1 + n);
	for (int i = 1; i <= n; i++)
	{
		modify(1, 1, 2 * n, p[i].second, 2 * n);
		for (int i = 0; i <= k; i++) val[i] = 1;
		query(1, 1, 2 * n, p[i].first, p[i].second, val);
		memset(res, 0, sizeof res);
		query(1, 1, 2 * n, 1, p[i].first, res);
		for (int p = 0; p <= k; p++)
			for (int q = 0; q <= p; q++)
				val[p] = (val[p] + C[p][q] * res[q]) % mod;
		chg(1, 1, 2 * n, p[i].second);
	}
	cout << seg[k][1];
	return 0;
}
```
