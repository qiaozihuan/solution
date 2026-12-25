这里介绍一种 $O(n\log^2n)$ 的做法。十分直观，所以多个 $\log$。

枚举水晶柱肯定不好处理，考虑枚举中心点。

首先我们要知道：一个中心点对应的最多结界层数，等于它上下左右四个方向上水晶柱最少的一个方向上水晶柱的个数。比如：

![](https://i.postimg.cc/L64HGbMK/image.png)

这个时候以 $O$ 点为中心的最多结界层数为 $1$，因为它下面只有一个水晶柱，就算其它方向上的水晶柱再多，也最多只能构成一层。

这启示我们用扫描线。把所有水晶柱按 $x$ 排序，对于在同一直线 $x=x_0$ 上的所有水晶柱 $(x_0,y_1),(x_0,y_2),(x_0,y_3),\dots,(x_0,y_m)$（其中 $y_1<y_2<y_3<\dots<y_m$，因为没有任何两个水晶柱重合），我们考虑把这条直线划分成 $m-1$ 个区间 $(y_1,y_2),(y_2,y_3),\dots,(y_{m-1},y_m)$ 来处理。注意是开区间，因为水晶柱不能作为中心。

我们考虑如何求出一个区间 $(y_{i},y_{i+1})$ 内以每个点为中心能达到的最大结界层数，以及有多少种方案。对于竖直方向（$x$ 相等的方向）上，我们知道这个区间内的每个点下面有多少个水晶柱，上面有多少个水晶柱，把这两个值取小者得到 $b_1$；对于水平方向（$y$ 相等的方向）上，我们先维护两个桶 $c_0$ 和 $c_1$，其中 $c_{0,y_0}$ 表示满足 $x'<x_0$（即在当前竖线之左）的点 $(x',y')$ 有多少个满足 $y'=y_0$，其中 $c_{1,y_0}$ 表示满足 $x'\ge x_0$（即在当前竖线之右）的点 $(x',y')$ 有多少个满足 $y'=y_0$。然后把 $\min(c_0,c_1)$ 放到线段树上维护，就可以轻松查询区间最大值。

现在我们得到了区间最大值 $b_2$，那么这段区间中的点能达到的最大结界层数是 $b=\min(b_1,b_2)$，我们要查询区间内有多少个点能达到这个最大结界层数。这就相当于查询：区间内，有多少个点满足 $\min(c_0,c_1)\ge b$ 且 $b_1\ge b$。第二个条件自动满足，我们只用考虑第一个条件。如果我们把每个 $(j,\min(c_{0,j},c_{1,j}))$ 看作另一张二维平面上的二维点，那么就相当于查询另一张二维平面上的矩形 $[y_{i}+1,y_{i+1}-1]\times[b,+\infin]$ 中有多少个点。这可以用二维树状数组轻松解决。

这样我们就得到了一个区间对应的最大结界层数和方案数，我们用这两个数据去更新答案即可。于是本题结束。

代码为了防止 $\log^2$ 被卡常，加了大量剪枝。具体看代码。

```cpp
#include <cstdio>
#include <algorithm>
#include <unordered_map>
#define lowbit(x) ((x) & (-(x)))
inline void read(int &x) // 快读
{
	x = 0;
	char c = getchar();
	while (c < '0' || c > '9')
		c = getchar();
	for (; c >= '0' && c <= '9'; c = getchar())
		x = (x << 3) + (x << 1) + (c & 15);
}
const int MAXN = 3e5 + 7;
struct Point { int x, y; } p[MAXN]; // 存点
struct MaxValue
{
	int mx, cnt; // mx 表示最大结界层数，cnt 表示方案数
	MaxValue(int _mx = 0, int _cnt = 0) { mx = _mx, cnt = _cnt; }
	inline MaxValue operator+(const MaxValue &rhs) const {return mx == rhs.mx ? (MaxValue){mx, cnt + rhs.cnt} : (mx > rhs.mx ? *this : rhs); }
} ans;
int n, m, typ, b[MAXN], c[2][MAXN];
namespace BIT // 二维树状数组
{
	std::unordered_map<int, int> c[MAXN];
	inline void add(int x, int y, int v) // 添加一个二维点
	{
		++x, ++y;
		for (int i = x; i < MAXN; i += lowbit(i))
			for (int j = y; j < MAXN; j += lowbit(j))
				c[i][j] += v;
	}
	inline int query(int x, int y) // 询问矩形 [1, x] × [1, y] 中有多少个二维点
	{
		int res = 0; ++x, ++y;
		for (int i = x; i; i &= (i - 1))
			for (int j = y; j; j &= (j - 1))
				if (c[i].count(j))
					res += c[i][j];
		return res;
	}
	inline int query(int l, int r, int k) { return query(r, n + 5 - k) - query(l - 1, n + 5 - k); }
}
namespace SgT // 维护 min(c[0], c[1]) 的线段树
{
	MaxValue tr[MAXN << 2];
	#define ls rt << 1
	#define rs (rt << 1) | 1
	#define lson l, mid, rt << 1
	#define rson mid + 1, r, (rt << 1) | 1
	void build(int l, int r, int rt)
	{
		if (l == r)
			return (void)(tr[rt] = {0, 1});
		int mid = (l + r) >> 1;
		build(lson), build(rson), tr[rt] = tr[ls] + tr[rs];
	}
	void update(int pos, int val, int l, int r, int rt)
	{
		if (l == r)
			return (void)(tr[rt].mx = val);
		int mid = (l + r) >> 1;
		pos <= mid ? update(pos, val, lson) : update(pos, val, rson);
		tr[rt] = tr[ls] + tr[rs];
	}
	MaxValue query(int L, int R, int l, int r, int rt)
	{
		if (L <= l && r <= R)
			return tr[rt];
		int mid = (l + r) >> 1;
		MaxValue res = {0, 0};
		if (L <= mid)
			res = res + query(L, R, lson);
		if (R > mid)
			res = res + query(L, R, rson);
		return res;
	}
};
int main()
{
	read(n); // 读入 n
	for (int i = 1; i <= n; ++i) // 读入每个点
		read(p[i].x), read(p[i].y);
	for (int i = 1; i <= n; ++i) // 离散化 x 坐标部分
		b[i] = p[i].x;
	std::sort(b + 1, b + n + 1), m = std::unique(b + 1, b + n + 1) - b - 1;
	for (int i = 1; i <= n; ++i)
		p[i].x = std::lower_bound(b + 1, b + m + 1, p[i].x) - b;
	for (int i = 1; i <= n; ++i) // 离散化 y 坐标部分
		b[i] = p[i].y;
	std::sort(b + 1, b + n + 1), m = std::unique(b + 1, b + n + 1) - b - 1;
	for (int i = 1; i <= n; ++i)
		p[i].y = std::lower_bound(b + 1, b + m + 1, p[i].y) - b;
	std::sort(p + 1, p + n + 1, [&](const Point &x, const Point &y) { return x.x == y.x ? x.y < y.y : x.x < y.x; }); // 按照 x 为第一关键字，y 为第二关键字排序
	for (int i = 1; i <= n; ++i) // 初始化 c[1]
		++c[1][p[i].y], BIT::add(p[i].y, n + 5, 1); // n + 5 的意思是 n + 5 - 0 = n + 5 - min(c[0], c[1])，反转坐标，这样就把 [b, +∞] 转化为了 [1, n + 5 - b]
	SgT::build(1, m, 1);
	for (int i = 1, j; i <= n; i = j)
	{
//		printf("%d\n", BIT::query(1, m, 0));
		for (j = i; p[i].x == p[j].x; ++j); // 找到所有 x 相等的点
		for (int k = i; k < j - 1; ++k) // 处理区间 [y[k], y[k + 1]]
			if (p[k + 1].y - p[k].y > 1) // 第一个剪枝：区间不能为空
			{
				int Xmax = std::min(j - 1 - k/*上面有多少个点*/, k - i + 1/*下面有多少个点*/);
				if (Xmax < ans.mx) // 第二个剪枝：如果 Xmax 都小于 ans.mx 了，就不用更新了
					continue;
				MaxValue val = SgT::query(p[k].y + 1, p[k + 1].y - 1, 1, m, 1); // 取出区间最大值，以及有多少格区间最大值
				if (Xmax >= val.mx) // 第三个剪枝：如果 Xmax >= Ymax，那么区间方案数就是区间最大值个数
					ans = ans + val;
				else
					val.mx = std::min(val.mx, Xmax), val.cnt = BIT::query(p[k].y + 1, p[k + 1].y - 1, val.mx), ans = ans + val; // 否则就必须要矩阵查询
			}
		for (int k = i; k < j; ++k)
			BIT::add(p[k].y, n + 5 - std::min(c[0][p[k].y], c[1][p[k].y]), -1), // 删掉原来的点
			++c[0][p[k].y], --c[1][p[k].y], SgT::update(p[k].y, std::min(c[0][p[k].y], c[1][p[k].y]), 1, m, 1),
			BIT::add(p[k].y, n + 5 - std::min(c[0][p[k].y], c[1][p[k].y]), 1); // 加入更新 c[0], c[1] 后的点
	}
	if (ans.mx == 0) // 考场上方便对拍的玩意，不用管它，实际上这个分支根本不会进来，因为保证能构成结界
		ans.cnt = 0;
	printf("%d\n%d", ans.mx, ans.cnt); // 输出答案
	return 0;
}
```

洛谷总用时 $3.58\text{s}$，最大点空间 $64.55\text{MB}$，无论是空间还是时间都是最劣解，如果不加剪枝可能过不去（不知道，因为没试过），但是不想动脑筋的小朋友可以试试这个做法。
