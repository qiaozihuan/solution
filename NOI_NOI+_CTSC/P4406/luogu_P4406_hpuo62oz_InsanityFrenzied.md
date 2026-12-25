看到“面积并”，想到扫描线。

首先，为了方便计算两条扫描线之间的面积，我们肯定不希望两条扫描线之间出现折线之类的玩意。比如下图，红色是扫描线：

![](https://i.postimg.cc/kMvpg12D/image.png)

绿色部分就是折线，这样折线的出现会影响我们的面积计算。

怎么避免扫描线间折线的出现呢？我们只要在所有“折线”的“折点”处都加一条扫描线即可。什么地方会出现“折点”呢？就是**所有三角形端点和三角形边的交点**处。比如上图，我们应该在所有红线处添加扫描线：

![](https://i.postimg.cc/7Y6hBRzj/image.png)

可以看到，如果我们像这样设置扫描线，就不会有折线的出现了。

然后接下来就是计算两扫描线 $x=x_i$ 和 $x=x_{i+1}$ 之间的面积（此处假设 $x_i<x_{i+1}$）。其他题解用了一车诸如梯形公式的玩意，我觉得太麻烦了，其实可以直接计算直线 $x=\dfrac{x_i+x_{i+1}}{2}$ 的被覆盖面积，然后乘以 $(x_{i+1}-x_i)$ 即可。由于没有折线，所以这种中位数算法是对的。

至于计算被覆盖面积，我们把 $n$ 个三角形覆盖这条直线的 $y$ 坐标区间处理出来，设为 $[l_1,r_1],[l_2,r_2],\dots,[l_n,r_n]$。求这些区间的并，就是把有交集的区间并到一起，分开处理。我们先把区间按照左端点为第一关键字、右端点为第二关键字排序，并设我们已经处理出了与区间 $[l_{i-1},r_{i-1}]$ 连通的区间的最小左端点 $L$ 和最大右端点 $R$。
-	如果 $l_{i}\le R$，那么更新 $R$ 为 $\max(R,r_i)$。不用更新 $L$，因为区间已按 $l$ 排序。
-	否则，把区间长度 $R-L$ 计算到贡献中，并把 $L$ 更新为 $l_i$，把 $R$ 更新为 $r_i$，其意思是区间 $[l_i,r_i]$ 与前面的所有区间都不连通，所以要新开一段。

那么新问题又来了：怎么计算一个三角形覆盖直线 $x=x_0$ 的 $y$ 坐标区间？这可以通过计算直线 $x=x_0$ 和三角形的三边交点来轻易实现。于是本题思路完成。

接下来计算复杂度。三角形一共 $n$ 个，那么一共 $O(n)$ 条边，也就是最多 $O(n^2)$ 个交点，也就是最多 $O(n^2)$ 条扫描线，对于每两条相邻的扫描线要对 $n$ 个三角形执行一次计算，然后还要对计算得到的区间排序，时间复杂度 $O(n^3\log n)$。

```cpp
#include <cmath>
#include <cstdio>
#include <vector>
#include <algorithm>
const long double eps = 1e-10L, PI = atanl(1) * 4;
struct Comp // 直接抄的复数（向量）模板，所以实际上很多运算是没有用到的
{
	long double x, y;
	Comp(long double _x = 0, long double _y = 0) { x = _x, y = _y; }
	inline long double sqr() const { return x * x + y * y; }
	inline long double operator!() const { return sqrtl(sqr()); }
	inline Comp operator~() const { return {x, -y}; }
	inline Comp operator-() const { return {-x, -y}; }
	inline Comp operator*(const long double &rhs) const { return {x * rhs, y * rhs}; }
	inline Comp operator*=(const long double &rhs) { return *this = *this * rhs; }
	inline Comp operator/(const long double &rhs) const { return {x / rhs, y / rhs}; }
	inline Comp operator/=(const long double &rhs) { return *this = *this / rhs; }
	inline Comp operator+(const Comp &rhs) const { return {x + rhs.x, y + rhs.y}; }
	inline Comp operator+=(const Comp &rhs) { return *this = *this + rhs; }
	inline Comp operator-(const Comp &rhs) const { return {x - rhs.x, y - rhs.y}; }
	inline Comp operator-=(const Comp &rhs) { return *this = *this - rhs; }
	inline Comp operator*(const Comp &rhs) const { return {x * rhs.x - y * rhs.y, x * rhs.y + y * rhs.x}; }
	inline Comp operator*=(const Comp &rhs) { return *this = *this * rhs; }
	inline Comp operator/(const Comp &rhs) const { return (Comp){x * rhs.x + y * rhs.y, y * rhs.x - x * rhs.y} / rhs.sqr(); }
	inline Comp operator/=(const Comp &rhs) { return *this = *this / rhs; }
	inline long double operator|(const Comp &rhs) const { return x * rhs.x + y * rhs.y; }
	inline long double operator&(const Comp &rhs) const { return x * rhs.y - y * rhs.x; } // 叉乘
	inline long double arg() const { long double ang = atan2l(y, x); return ang < -PI + eps ? ang + 2 * PI : ang; }
	inline Comp rot(const long double &ang) const { return *this * (Comp){cosl(ang), sinl(ang)}; }
} p[307];
struct Segment
{
	Comp p, v; // 线段的起点，线段的方向向量
	inline long double operator!() const { return !v; }
	inline Comp operator~() const { return p + v; } // 线段的终点
	inline Comp operator^(const Segment &rhs) const // 计算两条线段所在直线的交点
	{
		long double v1 = v & (rhs.p - p), v2 = -(v & ((~rhs) - p));
		return (rhs.p * v2 + (~rhs) * v1) / (v1 + v2); // 通过定比分点公式计算
	}
	inline bool contain(const Comp &P) const { return fabsl((P - p) & v) < eps /* 共线 */ && P.x - std::min(p.x, (~(*this)).x) > -eps && P.x - std::max(p.x, (~(*this)).x) < eps && P.y - std::min(p.y, (~(*this)).y) > -eps && P.y - std::max(p.y, (~(*this)).y) < eps; } // 判断点是否在线段上
} sg[307];
int n;
long double ans;
std::vector<long double> pt; // 所有扫描线对应的 x 坐标
std::vector<std::pair<long double, long double>> vec;
int main()
{
	scanf("%d", &n); // 读入 n
	for (int i = 1; i <= n; ++i) // 处理每个三角形的点和线段
		scanf("%Lf%Lf%Lf%Lf%Lf%Lf", &p[i * 3 - 2].x, &p[i * 3 - 2].y, &p[i * 3 - 1].x, &p[i * 3 - 1].y, &p[i * 3].x, &p[i * 3].y), // 读入三角形的三个点
		sg[i * 3 - 2] = {p[i * 3 - 2], p[i * 3 - 1] - p[i * 3 - 2]}, sg[i * 3 - 1] = {p[i * 3 - 1], p[i * 3] - p[i * 3 - 1]}, sg[i * 3] = {p[i * 3], p[i * 3 - 2] - p[i * 3]}; // 计算出三角形的三条边
	for (int i = 1; i < 3 * n; ++i) // 枚举一条线段
		for (int j = i + 1; j <= 3 * n; ++j) // 枚举另一条线段
			p[0] = sg[i] ^ sg[j], sg[i].contain(p[0]) && sg[j].contain(p[0]) && (pt.push_back(p[0].x), true); // 由于三角形的端点也是线段交点，所以开始没有加三角形端点，放到这里了，但是如果这样写，记得 eps 开大点
	std::sort(pt.begin(), pt.end()); // 把扫描线按照 x 排序
	for (int i = 1; i < (int)(pt.size()); ++i) // 对于每两条相邻扫描线 x = pt[i - 1] 和 x = pt[i]
	{
		if (pt[i] - pt[i - 1] < eps) // 如果两条扫描线夹太紧了
			continue; // 当面积为 0 处理
		sg[0] = {{(pt[i - 1] + pt[i]) / 2, 0.0L}, {0.0L, 1.0L}}, vec.clear(); // sg[0] 代表一条 x = (pt[i - 1] + pt[i]) / 2 的直线，也即中位线
		long double yl, yr; // 对于每个三角形，记录交点 y 的最小值 yl 和最大值 yr
		for (int j = 1; j <= n && (yl = 1e18L, yr = -1e18L, true); ++j) // 初始化为空区间
			p[0] = sg[0] ^ sg[j * 3 - 2], sg[j * 3 - 2].contain(p[0]) && (yl = std::min(yl, p[0].y), yr = std::max(yr, p[0].y), true),
			p[0] = sg[0] ^ sg[j * 3 - 1], sg[j * 3 - 1].contain(p[0]) && (yl = std::min(yl, p[0].y), yr = std::max(yr, p[0].y), true),
			p[0] = sg[0] ^ sg[j * 3], sg[j * 3].contain(p[0]) && (yl = std::min(yl, p[0].y), yr = std::max(yr, p[0].y), true), // 如果有交点就记入 yl 和 yr，否则就不管
			(yr - yl > eps) && (vec.emplace_back(yl, yr), true); // 如果不为空区间，记入贡献
		if (vec.empty()) // 没有交就算了：这种情况是可能的，因为有可能只和一个三角形端点有交，区间长度为 0
			continue;
		std::sort(vec.begin(), vec.end()); // 排序区间，std::pair 会自动按左端点为第一关键字右端点为第二关键字排序
		long double l = vec[0].first, r = vec[0].second, sum = 0; // 为了防止麻烦，直接从 1 开始统计
		for (int j = 1; j < (int)(vec.size()); ++j)
			if (vec[j].first < r + eps) // 如果与前面的区间连通
				r = std::max(r, vec[j].second); // 更新 r
			else // 如果不连通
				sum += r - l, l = vec[j].first, r = vec[j].second; // 计算贡献并新开一段，更新 l 和 r
		ans += (sum + r - l) * (pt[i] - pt[i - 1]); // 最后一段的贡献不要忘了加上
	}
	printf("%.2Lf", ans); // 输出答案
	return 0;
}
```
