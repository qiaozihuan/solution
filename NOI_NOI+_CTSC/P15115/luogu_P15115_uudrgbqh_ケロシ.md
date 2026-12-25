考虑维护某一时刻的矩形 $x$ 轴上的最大值，还有 $x$ 轴最小值，$y$ 轴最值同理。

那么就是一堆一次函数，求最大值。

这是一个经典问题，最大值函数构成了一个凸包。

考虑用单调栈维护出这个凸包，对所有线的斜率从小到大排序，新加入一条边，就看看其于栈顶的交点是不是能弹掉这个栈顶。

然后整个 $t$ 就被我们分成了 $O(n)$ 段，每一段都是一次函数。

对于同一段，不难发现答案只能在段的两个端点取到。

瓶颈在排序，时间复杂度 $O(n \log n)$。

```cpp
const int N = 1e6 + 5;
int n;
struct Meteor {
	ll x, y, vx, vy;
} a[N];
struct Line {
	ll k, b;
	double get(double x) {
		return x * k + b;
	}
};
pair<double, Line> stk[N];
int tp;
VC<pair<double, Line>> F[4];
VC<Line> f;
VC<double> e;
void insert(Line line) {
	while(tp) {
		Line h = SE(stk[tp]);
		if(h.k == line.k) {
			if(line.b <= h.b) return;
			tp --;
			continue;
		}
		double val = double(line.b - h.b) / (h.k - line.k);
		if(val >= FI(stk[tp])) {
			stk[++ tp] = {val, line};
			return;
		}
		tp --;
	}
	stk[++ tp] = {0, line};
}
void slv(int k) {
	sort(begin(f), end(f), [&] (Line x, Line y) {
		return x.k < y.k;
	});
	tp = 0;
	for(auto h : f) insert(h);
	FOR(i, 1, tp) F[k].pb(stk[i]);
	FOR(i, 1, tp) e.pb(FI(stk[i]));
	f.clear();
}
void solve() {
	read(n);
	FOR(i, 1, n) read(a[i].x, a[i].y, a[i].vx, a[i].vy);
	FOR(i, 1, n) f.pb({a[i].vx, a[i].x}); slv(0);
	FOR(i, 1, n) f.pb({- a[i].vx, - a[i].x}); slv(1);
	FOR(i, 1, n) f.pb({a[i].vy, a[i].y}); slv(2);
	FOR(i, 1, n) f.pb({- a[i].vy, - a[i].y}); slv(3);
	sort(begin(e), end(e));
	reverse(begin(e), end(e));
	double ans = 1e30;
	for(double x : e) {
		REP(i, 4) while(FI(F[i].back()) > x) F[i].pop_back();
		double L = SE(F[0].back()).get(x) + SE(F[1].back()).get(x);
		double R = SE(F[2].back()).get(x) + SE(F[3].back()).get(x);
		chmin(ans, L * R);
	}
	cout << fixed << setprecision(10);
	print(ans);
}
```
