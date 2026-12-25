容斥以下，并且用森林刻画包含关系，答案是 $\sum r_i (-1)^{dep_i}$，其中 $dep_{root}=1$。

将每个圆分成上下两个半圆。从左到右扫描线，可以发现在同一横坐标下的两个圆，与这个 $x=l$ 的竖线的交点可以确定它们的关系。具体地，设当前扫到的交点是与圆 $i$ 的交点 $(x,y)$，在 $(x,y)$ 上方的第一个交点是 $(x_1,y_1)$。若 $(x_1,y_1)$ 在某个圆 $j$ 的下半部分，则 $i$ 和 $j$ 相离，且他们的父亲一样；若是 $j$ 的上半部分，则 $i$ 被 $j$ 包含，即 $i$ 的父亲是 $j$。

实现时，用 set 维护交点，注意它们的大小关系不会随着 $l$ 的改变而改变。

```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long double ld; typedef long long ll;
const ld eps = 1e-9; const int N = 2e5 + 5;
int l, n, q[N<<1], X[N], Y[N], R[N], dep[N], fa[N];
ld _2(ld x) { return x * x; }
struct point {
	int id, x, y, r; bool t;
	bool operator < (const point &b) const {
		ld u = (abs(l - x) == r) ? y : (y + (t ? 1 : -1) * sqrt(_2(r) - _2(l - x)));
		ld v = (abs(l - b.x) == b.r) ? b.y : (b.y + (b.t ? 1 : -1) * sqrt(_2(b.r) - _2(l - b.x)));
		if(t) u += eps; if(b.t) v += eps;
		return u < v;
	}
}; set <point> s;
bool cmp(int a, int b) {
	int u = a > 0 ? X[a] - R[a] : X[-a] + R[-a];
	int v = b > 0 ? X[b] - R[b] : X[-b] + R[-b];
	return u < v;
}
int main() {
	scanf("%d", &n); int tot = 0;
	for(int i = 1; i <= n; i++) {
		scanf("%d%d%d", &X[i], &Y[i], &R[i]);
		q[++tot] = i, q[++tot] = -i;
	}
	sort(q + 1, q + tot + 1, cmp);
	ll ans = 0;
	for(int i = 1; i <= tot; i++) {
		int o = q[i], id = abs(o), x = X[id], y = Y[id], r = R[id]; l = o > 0 ? x - r : x + r;
		point a = {id, x, y, r, 1}, b = {id, x, y, r, 0};
		if(o > 0) {
			auto it = s.lower_bound(a);
			if(it == s.end()) fa[id] = 0; else fa[id] = (*it).t ? (*it).id : fa[(*it).id];
			s.insert(a); s.insert(b); dep[id] = dep[fa[id]] + 1;
		}
		else s.erase(a), s.erase(b);
	}
	for(int i = 1; i <= n; i++) ans += R[i] * 1ll * R[i] * (dep[i] % 2 == 1 ? 1 : -1);
	printf("%lld\n", ans);
	return 0;
}
```
