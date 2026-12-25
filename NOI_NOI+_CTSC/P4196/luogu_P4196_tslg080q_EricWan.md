别的题解都是什么高级知识点乱飞做法？

只上过小学四年级，除了一次函数，啥都不知道，那咋办？

---

在做题前，你需要有一些方便用的类。而不是我第一次写这题代码时的 `pair<float, float>` 满地跑。

```cpp
struct point { // 点
	float x, y;
	point(float X = 0, float Y = 0) : x(X), y(Y) {}
	bool operator<(const point &o) const {
		return x < o.x || (x == o.x && y < o.y);
	}
};
struct range { // 区间
	float l, r;
	range(float L = 0, float R = 0) : l(L), r(R) {}
};
struct line { // 一次函数
	float k, b;
	line(float K = 0, float B = 0) : k(K), b(B) {}
	line(point p, point q) : k((q.y - p.y) / (q.x - p.x)), b(p.y - k * p.x) {}
	float operator()(float x) const {
		return k * x + b;
	}
	float operator*(const line &other) const { // 求两个一次函数的交点（的横坐标）
		return (b - other.b) / (other.k - k);
	}
	bool operator<(const line &other) const {
		return k > other.k || (k == other.k && b < other.b);
	}
	line operator-(const line &other) const {
		return line(k - other.k, b - other.b);
	}
	float root() const {
		return -b / k;
	}
};
ostream &operator<<(ostream &os, const line &l) {
	os << "y=" << l.k << "x+" << l.b;
	return os;
}
struct segment { // 空间中的线段，解析式、范围表示。
	range r;
	line f;
	segment(range R = range(), line F = line()) : r(R), f(F) {}
};
```

后文不在复述。

---

第一步，你需要根据表示凸多边形的点求出凸多边型。

想要表示一个凸包，你需要维护一个上凸壳，一个下凸壳还有左右界。把点按横坐标排序，维护表示上凸壳的点凸壳点集的单调栈，枚举每个点，如果栈顶底下的元素、栈顶、新点是凹的，就给栈弹一个元素，直到凸，就把新的元素插入。

点凸包板子就是这个，这个学过小学数学可以随便发明。

```cpp
vector<point> build_upcon(vector<point> &ori) {
	vector<point> upcon;
	for (point &i : ori) {
		if (!upcon.empty() && i.x == upcon.back().x) {
			upcon.pop_back();
		}
		if (upcon.size() <= 1) {
			upcon.push_back(i);
			continue;
		}
		#define x1 upcon.rbegin()[1].x
		#define y1 upcon.rbegin()[1].y
		#define x2 upcon.back().x
		#define y2 upcon.back().y
		#define x3 i.x
		#define y3 i.y
		// 求出 (x3,y3)-(x1,y1) 在 x2 上的取值，如果比 y2 大，说明 (x2,y3) 凹下去了，丢掉。
		while (upcon.size() >= 2 && (x2 - x1) * (y3 - y1) / (x3 - x1) + y1 >= y2) {
			upcon.pop_back();
		}
		upcon.push_back(i);
		#undef x1
		#undef y1
		#undef x2
		#undef y2
		#undef x3
		#undef y3
	}
	return upcon;
}
```

---

第二步，你需要把点凸包转线凸包，具体的，把相邻两个点的直线求出来，按顺序排，成为一个凸包。发现这样做损失了二自由度，小学生的语言来说，就是这样转完，左右两个点的坐标会丢失。因此用上下线凸壳表示凸包需要记录左右界。

到这一步，我们已经建好每一个输入凸包了。

```cpp
float minn = INF, maxn = -INF;
for (int i = 1; i <= n; i++) {
	points.push_back({0, 0});
	cin >> points.back().x >> points.back().y;
	minn = min(minn, points.back().x);
	maxn = max(maxn, points.back().x);
}
maxmin = max(maxmin, minn);
minmax = min(minmax, maxn);
sort(points.begin(), points.end());
vector<point> upcon = build_upcon(points);
for (point &i : points) {
	i.y = -i.y;
}
sort(points.begin(), points.end()); // 点下凸壳建立就是先把每个点的纵坐标取反之后建点上凸壳再取反。
vector<point> downcon = build_upcon(points);
for (point &i : downcon) {
	i.y = -i.y;
}
vector<line> upconl, downconl;
for (int i = 1; i < upcon.size(); i++) {
	upconl.push_back(line(upcon[i - 1], upcon[i]));
}
for (int i = 1; i < downcon.size(); i++) {
	downconl.push_back(line(downcon[i - 1], downcon[i]));
}
```

---

第三步，开始求刚才求出的那堆线，或者说半平面的交集。点凸包没法求交，线凸包可以，这也是为什么我们要把输入转成线凸包。具体的，我们把所有凸包的上凸壳的一次函数放在一起，还是用单调栈由线建立上下凸壳。如果新要插进单调栈的线和栈顶下面的线的交点位置在新要插进单调栈的线和栈顶的交点位置前，就弹栈顶。

```cpp
void build(vector<line> &ori) {
	sort(all(ori));
	vector<line> res;
	for (line &i : ori) {
		if (res.empty()) {
			res.push_back(i);
			continue;
		}
		if (abs(res.back().k - i.k) < 1e-6) {
			continue;
		}
		if (res.size() == 1) {
			res.push_back(i);
			continue;
		}
		while (res.size() >= 2 && res.rbegin()[1] * res.back() >= res.rbegin()[1] * i) {
			res.pop_back();
		}
		res.push_back(i);
	}
	swap(res, ori);
}
```

---

第四步，求面积。我们通过现在的上下凸壳，求出它们圈出的面积，先把每个凸包的点的横坐标求出来，相邻两个点的横坐标划出来的凸包是一个梯形，梯形面积是好求的。注意判断一下最开始处理好的左右界。

先处理出每个一次函数“管辖”的区间。

```cpp
vector<segment> lines2segs(vector<line> &ori) {
	vector<segment> res;
	res.push_back({{-INF, INF}, ori[0]});
	for (int j = 1; j < ori.size(); j++) {
		res.push_back({{0, INF}, ori[j]});
		res.rbegin()[1].r.r = res.back().r.l = ori[j - 1] * ori[j];
	}
	return res;
}
```

（这份代码的 `segment` 其实叫做梯形更好，因为它代表了一段凸包与横坐标轴围出的面积，用于后面做减法。）

之后将上下凸壳相减，使用归并排序线性完成。

```cpp
vector<segment> substract(vector<segment> &a, vector<segment> &b) {
	if (a.empty()) {
		return a;
	}
	if (b.empty()) {
		return b;
	}
	vector<segment> res;
	vector<segment>::iterator ia = a.begin(), ib = b.begin();
	float pre_x = a[0].r.l;
	while (ia != a.end() && ib != b.end()) {
		if (abs(ia->r.r - ib->r.r) <= 1e-6) {
			res.push_back({{pre_x, ia->r.r}, ia->f - ib->f});
			pre_x = ia->r.r;
			ia++;
			ib++;
		} else if (ia->r.r < ib->r.r) {
			res.push_back({{pre_x, ia->r.r}, ia->f - ib->f});
			pre_x = ia->r.r;
			ia++;
		} else {
			res.push_back({{pre_x, ib->r.r}, ia->f - ib->f});
			pre_x = ib->r.r;
			ib++;
		}
	}
	return res;
}
```

然后删掉超出一开始处理的左右界限的位置的凸壳。

```cpp
void cut_left_right(vector<segment> &ori, float l, float r) {
	vector<segment> res;
	for (segment &j : ori) {
		if (j.r.r < l || j.r.l > r) {
			continue;
		}
		if (j.r.l < l) {
			j.r.l = l;
		}
		if (j.r.r > r) {
			j.r.r = r;
		}
		res.push_back(j);
	}
	swap(res, ori);
}
cut_left_right(final_segments, maxmin, minmax);
```

最后枚举答案的每一个梯形，算出面积并求和，注意负面积需要刨去。

```cpp
float nowans = 0;
for (segment &j : final_segments) {
	float len = j.r.r - j.r.l;
	float ly = j.f(j.r.l);
	float ry = j.f(j.r.r);
	if (ly < 0 && ry < 0) {
		continue;
	}
	if (ly < 0) {
		j.r.l = j.f.root();
		ly = 0;
	} else if (ry < 0) {
		j.r.r = j.f.root();
		ry = 0;
	}
	len = j.r.r - j.r.l;
	nowans += len * (ly + ry) / 2;
}
printf("%.3f\n", nowans);
```

---

终于我们没有用任何“向量”“叉积”“三角函数”“极角排序”，发明了凸包交求面积。

完整代码。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define INF 1e10
#define float long double
#define all(x) (x).begin(), (x).end()
#define int long long
int T, n;
struct point {
	float x, y;
	point(float X = 0, float Y = 0) : x(X), y(Y) {}
	bool operator<(const point &o) const {
		return x < o.x || (x == o.x && y < o.y);
	}
};
struct range {
	float l, r;
	range(float L = 0, float R = 0) : l(L), r(R) {}
};
struct line {
	float k, b;
	line(float K = 0, float B = 0) : k(K), b(B) {}
	line(point p, point q) : k((q.y - p.y) / (q.x - p.x)), b(p.y - k * p.x) {}
	float operator()(float x) const {
		return k * x + b;
	}
	float operator*(const line &other) const {
		return (b - other.b) / (other.k - k);
	}
	bool operator<(const line &other) const {
		return k > other.k || (k == other.k && b < other.b);
	}
	line operator-(const line &other) const {
		return line(k - other.k, b - other.b);
	}
	float root() const {
		return -b / k;
	}
};
ostream &operator<<(ostream &os, const line &l) {
	os << "y=" << l.k << "x+" << l.b;
	return os;
}
struct segment {
	range r;
	line f;
	segment(range R = range(), line F = line()) : r(R), f(F) {}
};
vector<point> build_upcon(vector<point> &ori) {
	vector<point> upcon;
	for (point &i : ori) {
		if (!upcon.empty() && i.x == upcon.back().x) {
			upcon.pop_back();
		}
		if (upcon.size() <= 1) {
			upcon.push_back(i);
			continue;
		}
		#define x1 upcon.rbegin()[1].x
		#define y1 upcon.rbegin()[1].y
		#define x2 upcon.back().x
		#define y2 upcon.back().y
		#define x3 i.x
		#define y3 i.y
		while (upcon.size() >= 2 && (x2 - x1) * (y3 - y1) / (x3 - x1) + y1 >= y2) {
			upcon.pop_back();
		}
		upcon.push_back(i);
		#undef x1
		#undef y1
		#undef x2
		#undef y2
		#undef x3
		#undef y3
	}
	return upcon;
}
void build(vector<line> &ori) {
	sort(all(ori));
	vector<line> res;
	for (line &i : ori) {
		if (res.empty()) {
			res.push_back(i);
			continue;
		}
		if (abs(res.back().k - i.k) < 1e-6) {
			continue;
		}
		if (res.size() == 1) {
			res.push_back(i);
			continue;
		}
		while (res.size() >= 2 && res.rbegin()[1] * res.back() >= res.rbegin()[1] * i) {
			res.pop_back();
		}
		res.push_back(i);
	}
	swap(res, ori);
}
vector<segment> lines2segs(vector<line> &ori) {
	vector<segment> res;
	res.push_back({{-INF, INF}, ori[0]});
	for (int j = 1; j < ori.size(); j++) {
		res.push_back({{0, INF}, ori[j]});
		res.rbegin()[1].r.r = res.back().r.l = ori[j - 1] * ori[j];
	}
	return res;
}
void cut_left_right(vector<segment> &ori, float l, float r) {
	vector<segment> res;
	for (segment &j : ori) {
		if (j.r.r < l || j.r.l > r) {
			continue;
		}
		if (j.r.l < l) {
			j.r.l = l;
		}
		if (j.r.r > r) {
			j.r.r = r;
		}
		res.push_back(j);
	}
	swap(res, ori);
}
vector<segment> substract(vector<segment> &a, vector<segment> &b) {
	if (a.empty()) {
		return a;
	}
	if (b.empty()) {
		return b;
	}
	vector<segment> res;
	vector<segment>::iterator ia = a.begin(), ib = b.begin();
	float pre_x = a[0].r.l;
	while (ia != a.end() && ib != b.end()) {
		if (abs(ia->r.r - ib->r.r) <= 1e-6) {
			res.push_back({{pre_x, ia->r.r}, ia->f - ib->f});
			pre_x = ia->r.r;
			ia++;
			ib++;
		} else if (ia->r.r < ib->r.r) {
			res.push_back({{pre_x, ia->r.r}, ia->f - ib->f});
			pre_x = ia->r.r;
			ia++;
		} else {
			res.push_back({{pre_x, ib->r.r}, ia->f - ib->f});
			pre_x = ib->r.r;
			ib++;
		}
	}
	return res;
}
signed main() {
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	cin >> T;
	vector<line> upconlt, downconlt;
	float maxmin = -INF, minmax = INF;
	while (T--) {
		cin >> n;
		vector<point> points;
		float minn = INF, maxn = -INF;
		for (int i = 1; i <= n; i++) {
			points.push_back({0, 0});
			cin >> points.back().x >> points.back().y;
			minn = min(minn, points.back().x);
			maxn = max(maxn, points.back().x);
		}
		maxmin = max(maxmin, minn);
		minmax = min(minmax, maxn);
		sort(points.begin(), points.end());
		vector<point> upcon = build_upcon(points);
		for (point &i : points) {
			i.y = -i.y;
		}
		sort(points.begin(), points.end());
		vector<point> downcon = build_upcon(points);
		for (point &i : downcon) {
			i.y = -i.y;
		}
		vector<line> upconl, downconl;
		for (int i = 1; i < upcon.size(); i++) {
			upconl.push_back(line(upcon[i - 1], upcon[i]));
		}
		for (int i = 1; i < downcon.size(); i++) {
			downconl.push_back(line(downcon[i - 1], downcon[i]));
		}
		upconlt.insert(upconlt.end(), upconl.begin(), upconl.end());
		downconlt.insert(downconlt.end(), downconl.begin(), downconl.end());
	}
	build(upconlt);
	for (line &j : downconlt) {
		j.k *= -1;
		j.b *= -1;
	}
	build(downconlt);
	for (line &j : downconlt) {
		j.k *= -1;
		j.b *= -1;
	}
	vector<segment> upcon_segments = lines2segs(upconlt);
	vector<segment> downcon_segments = lines2segs(downconlt);
	vector<segment> final_segments = substract(upcon_segments, downcon_segments);
	cut_left_right(final_segments, maxmin, minmax);
	float nowans = 0;
	for (segment &j : final_segments) {
		float len = j.r.r - j.r.l;
		float ly = j.f(j.r.l);
		float ry = j.f(j.r.r);
		if (ly < 0 && ry < 0) {
			continue;
		}
		if (ly < 0) {
			j.r.l = j.f.root();
			ly = 0;
		} else if (ry < 0) {
			j.r.r = j.f.root();
			ry = 0;
		}
		len = j.r.r - j.r.l;
		nowans += len * (ly + ry) / 2;
	}
	printf("%.3Lf\n", nowans);
	return 0;
}
```

卡 `float`，记得 `#define float long double`。
