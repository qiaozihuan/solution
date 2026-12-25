**题目大意：对于一个多边形，若它非凸，则他就是凹的。给定平面上 $n \leq 10^5$ 个点，问能否选择其中的一些或全部点，组成一个凹多边形，并求其面积最小值。**

对所有点 $a$ 求凸包 $b$，并设不在凸包内的点为 $d=a-b$。若 $a$ 和 $b$ 点数相同则不能组成凹多边形。

凹多边形的面积最小时，其一定是凸多边形加上内部的一个点组成的。这个凸多边形越大越好，直接取 $b$。这时就有 $S_{凹多边形}=S_{凸包}-S_{凹进去部分}$。

于是问题转化为在 $d$ 中取一个点 $L$，使其与 $b$ 中的一条边形成的三角形面积最小。注意到这个点越靠“外”越好，则对 $d$ 求凸包 $c$，这时 $b, c$ 均有序，枚举 $b$ 的每一条边，根据单调性，便可以以 $O(n)$ 的均摊时间复杂度找到此时 $c$ 中使得三角形面积最小的那个点。

注意求凸包的时候记得特判点的个数是否 $\leq 2$，凸包板子没特判，找了半天才发现问题……

``` cpp
// 14:52 -> 
#include <stdio.h>
#include <algorithm>
#include <vector>
#include <stack>
#define ll long long
#define veno std:: vector < NODE >

bool ind[100003];
struct NODE {
	ll x, y;
	NODE operator + (const NODE &rhs) const { return NODE { x + rhs.x, y + rhs.y }; }
	NODE operator - (const NODE &rhs) const { return NODE { x - rhs.x, y - rhs.y }; }
	ll operator ^ (const NODE &rhs) const { return x * rhs.y - y * rhs.x; }
};

inline ll cross (const NODE &x, const NODE &y, const NODE &z) { return ((y - x) ^ (z - x)); }

inline bool onleft (const NODE &x, const NODE &y, const NODE &z) {
	if (cross(x, y, z) > 0) return 1; 
	return 0;
}

auto gettb (veno &a) {
	veno tb;
	if (a.size() <= 2) {
		for (int i = 0; i < a.size(); ++i) ind[i] = 0, tb.push_back(a[i]);
		return tb;
	}
	for (int i = 1; i < a.size(); ++i) 
		if (a[i].x == a[0].x && a[i].y < a[0].y || a[i].x < a[0].x) std:: swap(a[0], a[i]);
	std:: sort(a.begin() + 1, a.end(), [&] (const NODE &x, const NODE &y) {
		return ((x - a[0]) ^ (y - a[0])) == 0 ? (x.x == y.x ? x.y < y.y : x.x < y.x) : onleft(a[0], x, y);
	});
	std:: stack < int > s;
	s.push(0), s.push(1);
	for (int i = 2; i < a.size(); ++i) {
		while (s.size() >= 2) {
			int p = s.top(); s.pop();
			int q = s.top();
			if (onleft(a[q], a[p], a[i])) {
				s.push(p); break;
			}
		}
		s.push(i);
	}
	while (s.size()) tb.push_back(a[s.top()]), ind[s.top()] = 0, s.pop();
	std:: reverse(tb.begin(), tb.end());
	return tb;
}

inline void kagari () {
	int n; scanf("%d", &n);
	veno a(n); for (auto &i: a) scanf("%lld %lld", &i.x, &i.y);
	for (int i = 0; i < n; ++i) ind[i] = 1;
	
	auto b = gettb(a);
	if (b.size() == n) {
		puts("-1");
		return;
	}
	veno d; for (int i = 0; i < n; ++i) if (ind[i]) d.push_back(a[i]);
	auto c = gettb(d);
	
	int l = 0; ll ans = 0, ans2 = 0;
	for (int i = 2; i < b.size(); ++i) ans2 += cross(b[0], b[i - 1], b[i]);
	
	ans = ans2;
	
	for (int i = 0; i < c.size(); ++i) {
		ll s = cross(b[0], b[1], c[i]);
		if (s < ans) l = i, ans = s;
	}
	for (int i = 1; i < b.size(); ++i) {
		int t = 0; 
		while (t <= c.size() && 
			cross(b[i], b[(i + 1) % b.size()], c[l % c.size()]) 
		 >= cross(b[i], b[(i + 1) % b.size()], c[(l + 1) % c.size()]))
			++t, ++l;
		ans = std:: min(ans, cross(b[i], b[(i + 1) % b.size()], c[l % c.size()]));
	}
	
	printf("%lld\n", ans2 - ans);
	return;
}
int main () {
	int t; scanf("%d", &t);
	while (t--) kagari();
	return 0;
}
```
