动态凸包（壳）。

首先把所有询问离线之后倒着做，删点变为加点。

考虑做一个凸包的过程，现在主流的 Andrew 算法的思想在于，按 $x$ 排序后依次维护单调栈加入其中。

下面默认维护上凸壳。那么我们现在加入一个点 $u$，找到凸壳中其 $x$ 的前驱 $pre$ 与后继 $nxt$，要么它在凸壳下边（即 $pre\to u\to nxt$ 叉积 $\le 0$），不需要加入，直接返回；否则它在凸壳上面，此时我们左右两边都要更新。维护一个指针，从 $pre$ 一直向前找并且删掉不合法的边，直到合法退出，右边同理。

这是一个图形化的过程：

![](https://cdn.luogu.com.cn/upload/image_hosting/b6jk2y6z.png)

具体地，我们发现只需要快速找到一个前驱和后继即可。于是使用一个 set 进行维护。

容易发现，这样暴力去判断并且删点，每个点最多被加一次，删一次。所以总复杂度 $\Theta(n\log n)$。

---

对代码进行一些解释：

```cpp
typedef double db;
const db inf = 1e100;
const db fni = 1e10;
struct Point {
	db x, y;
	bool isLim = 0;
	Point() = default;
	Point(db x, db y): x(x), y(y) {}
	Point operator+ (Point b) { return {x + b.x, y + b.y}; }
	Point operator- (Point b) { return {x - b.x, y - b.y}; }
	db operator* (Point b) { return x * b.x + y * b.y; }
	bool operator< (Point b) const { return x != b.x ? x < b.x : y < b.y; }
};
typedef pair<db, Point> pd;
db cross(Point u, Point v) { return u.x * v.y - u.y * v.x; }
db cross(Point u, Point v, Point w) { return cross(w - v, v - u); }
db slope(Point u, Point v) { return (v.y - u.y) / (v.x - u.x); }

set<Point> p;
db C = 0;

void init() {
	p.clear();
	Point L = {-fni, -inf}, R = {fni, -inf};
	L.isLim = R.isLim = true;
	p.insert(L), p.insert(R);
}
```

为了防止 set 中 `prev(s.begin())` 此类的野指针出现，我们添加两个边界点，使其恒保持在 set 的最左端和最右端，这样挪动指针时会方便一点，细节更好处理；而对这两个点我们也要打上标记，避免算凸包周长时被计入答案。

代码中 `cross` 表示叉积。`C` 表示实时维护的周长，`init` 表示把边界点加入凸壳中。

```cpp
void update(Point u, Point v, int sgn) {
	if (u.isLim || v.isLim) return;
	C += sgn * sqrt((u - v).x * (u - v).x + (u - v).y * (u - v).y);
}
```

更新凸壳周长，即将 $u,v$ 之间的距离从总周长中加上/减去，同时特判了边界点的情况。

```cpp
void insert(Point u) {
	p.insert(u);
	auto it = p.find(u);
	auto pre = prev(it), nxt = next(it);
	if (cross(*pre, *it, *nxt) <= 0) {
		p.erase(it);
		return;
	}
	update(*pre, *nxt, -1);
	update(*pre, *it, 1);
	update(*it, *nxt, 1);
	while (pre != p.begin()) {
		auto pp = prev(pre);
		if (cross(*pp, *pre, *it) <= 0) {
			update(*pp, *it, 1);
			update(*pp, *pre, -1);
			update(*pre, *it, -1);
			p.erase(pre);
		} else break;
		pre = pp;
	}
	while (nxt != --p.end()) {
		auto qq = next(nxt);
		if (cross(*it, *nxt, *qq) <= 0) {
			update(*it, *qq, 1);
			update(*it, *nxt, -1);
			update(*nxt, *qq, -1);
			p.erase(nxt);
		} else break;
		nxt = qq;
	}
}
```

插入一个点，两边都用指针去更新凸包和周长。

完整代码：

```cpp
#include <bits/stdc++.h>
#define int long long

using namespace std;

const int maxn = 1e6 + 10;

struct CvHull {
	typedef double db;
	const db inf = 1e100;
	const db fni = 1e10;
	struct Point {
		db x, y;
		bool isLim = 0;
		Point() = default;
		Point(db x, db y): x(x), y(y) {}
		Point operator+ (Point b) { return {x + b.x, y + b.y}; }
		Point operator- (Point b) { return {x - b.x, y - b.y}; }
		db operator* (Point b) { return x * b.x + y * b.y; }
		bool operator< (Point b) const { return x != b.x ? x < b.x : y < b.y; }
	};
	typedef pair<db, Point> pd;
	db cross(Point u, Point v) { return u.x * v.y - u.y * v.x; }
	db cross(Point u, Point v, Point w) { return cross(w - v, v - u); }
	db slope(Point u, Point v) { return (v.y - u.y) / (v.x - u.x); }
	
	set<Point> p;
	db C = 0;
	
	void init() {
		p.clear();
		Point L = {-fni, -inf}, R = {fni, -inf};
		L.isLim = R.isLim = true;
		p.insert(L), p.insert(R);
	}
	
	void update(Point u, Point v, int sgn) {
		if (u.isLim || v.isLim) return;
		C += sgn * sqrt((u - v).x * (u - v).x + (u - v).y * (u - v).y);
	}
	
	void insert(Point u) {
		p.insert(u);
		auto it = p.find(u);
		auto pre = prev(it), nxt = next(it);
		if (cross(*pre, *it, *nxt) <= 0) {
			p.erase(it);
			return;
		}
		update(*pre, *nxt, -1);
		update(*pre, *it, 1);
		update(*it, *nxt, 1);
		while (pre != p.begin()) {
			auto pp = prev(pre);
			if (cross(*pp, *pre, *it) <= 0) {
				update(*pp, *it, 1);
				update(*pp, *pre, -1);
				update(*pre, *it, -1);
				p.erase(pre);
			} else break;
			pre = pp;
		}
		while (nxt != --p.end()) {
			auto qq = next(nxt);
			if (cross(*it, *nxt, *qq) <= 0) {
				update(*it, *qq, 1);
				update(*it, *nxt, -1);
				update(*nxt, *qq, -1);
				p.erase(nxt);
			} else break;
			nxt = qq;
		}
	}
} G;

struct query {
	int op, x;
	double ans;
};

int n, x, y;
int m, q;
CvHull::Point a[maxn]; 
int vis[maxn];
query qs[maxn];

signed main() {
	cin >> n >> x >> y;
	G.init();
	G.insert({0, 0});
	G.insert({n, 0});
	G.insert({x, y});
	cin >> m;
	for (int i = 1; i <= m; i++) cin >> a[i].x >> a[i].y, vis[i] = 1;
	cin >> q;
	for (int i = 1; i <= q; i++) {
		cin >> qs[i].op;
		if (qs[i].op == 1) {
			cin >> qs[i].x;
			vis[qs[i].x] = 0;
		}
	}
	for (int i = 1; i <= m; i++) if (vis[i]) G.insert(a[i]);
	for (int i = q; i; i--) {
		if (qs[i].op == 1) {
			vis[qs[i].x] = 1;
			G.insert(a[qs[i].x]);
		} else {
			qs[i].ans = G.C;
		}
	}
	for (int i = 1; i <= q; i++) {
		if (qs[i].op == 2) cout << fixed << setprecision(2) << qs[i].ans << endl;
	}
	return 0;
}
```
