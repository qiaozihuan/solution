计算几何入门题。

不难证明答案一定取在凸包上，证明考虑若取在凸包内部则可调整到外部。

也就是要对 $n$ 个凸包求闵可夫斯基和，分治即可。

注意细节，额外注意判断共线等情况。


```cpp
#include <bits/stdc++.h>
using namespace std;

#define QwQ01AwA return 0
#define ll long long
#define debug(x) cerr << #x << " = " << x << '\n'
#define look_time cerr << 1.0 * clock() / CLOCKS_PER_SEC << '\n'
template <typename T> void ckmax(T &x, const T y) {x = max(x, y);}
template <typename T> void ckmin(T &x, const T y) {x = min(x, y);}

struct Point {
	int x, y;
	Point () {}
	Point (int _x, int _y) {x = _x, y = _y;}
	Point operator + (Point rhs) const {return Point(x + rhs.x, y + rhs.y);}
	Point operator - (Point rhs) const {return Point(x - rhs.x, y - rhs.y);}
	ll norm() {return 1ll * x * x + 1ll * y * y;}
	friend ll cross(Point a, Point b) {return 1ll * a.x * b.y - 1ll * a.y * b.x;}
} ;
const int N = 2e5 + 5;
Point stk[N], sa[N], sb[N]; int top;
void Convex(vector <Point> &p) {
	int n = p.size();
	sort(p.begin(), p.end(), [&](auto u, auto v) {return u.x == v.x ? u.y < v.y : u.x < v.x;});
	sort(p.begin() + 1, p.end(), [&](auto u, auto v) {return cross(u - p[0], v - p[0]) == 0 ? u.norm() > v.norm() : cross(u - p[0], v - p[0]) > 0;});
	top = 0;
	stk[++top] = p[0];
	for (int i = 1; i < n; i++) {
		while (top >= 2 && cross(stk[top] - stk[top - 1], p[i] - stk[top]) < 0) top--;
		stk[++top] = p[i];
	}
	p.clear();
	for (int i = 1; i <= top; i++) p.push_back(stk[i]);
}
vector <Point> Minkowski(vector <Point> a, vector <Point> b) {
	int n = a.size(), m = b.size();
	for (int i = 1; i < n; i++) sa[i] = a[i] - a[i - 1];
	for (int i = 1; i < m; i++) sb[i] = b[i] - b[i - 1];
	sa[n] = a[0] - a[n - 1], sb[m] = b[0] - b[m - 1];
	top = 0;
	int ia = 1, ib = 1;
	while (ia <= n && ib <= m) {
		if (cross(sa[ia], sb[ib]) > 0 || (cross(sa[ia], sb[ib]) == 0 && sa[ia].x > sb[ib].x)) stk[++top] = sa[ia++];
		else stk[++top] = sb[ib++];
	}
	while (ia <= n) stk[++top] = sa[ia++];
	while (ib <= m) stk[++top] = sb[ib++];
	vector <Point> c;
	Point st = a[0] + b[0];
	c.push_back(st);
	for (int i = 1; i < top; i++) st = st + stk[i], c.push_back(st);
	return c;
}
int n;
vector <Point> p[N];
vector <Point> solve(int l, int r) {
	if (l == r) return p[l];
	int mid = (l + r) / 2;
	return Minkowski(solve(l, mid), solve(mid + 1, r));
}

signed main() {
	ios::sync_with_stdio(0);
	cin.tie(0);
	cin >> n;
	for (int i = 1, m; i <= n; i++) {
		cin >> m;
		for (int j = 1, x, y; j <= m; j++) {
			cin >> x >> y;
			p[i].push_back(Point(x, y));
		}
		Convex(p[i]);
	}
	vector <Point> res = solve(1, n);
	ll ans = 0;
	for (auto p : res) ckmax(ans, p.norm());
	cout << ans << '\n';
	QwQ01AwA;
}
```
