若对圆取上下左右四个点，对三角形、正方形直接取节点，求凸包后，对凸包内所有点求直线距离，则仅有以下两种情况会计算错误的：
1. 圆弧，这时会求成直线的长度
2. 三角形上顶点与圆上顶点相连时，不是一条直线而是直线+圆弧

记录凸包中每个点的类型，便可找到这两种情况。第一种情况的正确长度固定为 $\frac{\pi}{4}$，现在考虑第二种情况怎么办。令 $w$ 为连续的三角形个数，例如 $w=3$ 时形如 ▲▲▲●，凸包中的点就形如最左边的三角形顶点$A(0.5-w, \frac{\sqrt{3}-1}{2})$ 与半径为 $0.5$ 的圆 $B(0.5,0.5)$ 的上顶点。

要求上切点 $C$，可以设 $C(0.5-\cos a, 0.5+ \sin a)$，由于$w < n \leq 30$， 取值较小，可以直接打表（代码在最后）：枚举 $a$，每次加上一个极小值 $EPS$， 使得 $|AC|^2+0.25-|AB|^2 \rightarrow 0$。

得到半径 $BC$ 与 $x$ 轴的夹角 $a$ 之后，正确的长度就是 $|AB|+(\frac{\pi}{2}-a)*0.5$。

整体思路就是先求凸包，再特判凸包中的特殊情况。这种方法的编程思路会更加清晰。

``` cpp
const double EPS = 1e-8;
const double PI = acos(-1.0);
const double sqrt3h = sqrt(3.0) / 2.0;

struct NODE {
	double x, y;
	int k;
	NODE (void) { x = y = 0.0; k = -1; }
	NODE (double xx, double yy, int kk) { x = xx, y = yy, k = kk; }
	NODE operator + (const NODE &rhs) { return NODE { x + rhs.x, y + rhs.y, -1 }; };
	NODE operator - (const NODE &rhs) { return NODE { x - rhs.x, y - rhs.y, -1 }; };
	double operator ^ (const NODE &rhs) const { return x * rhs.y - y * rhs.x; };
} nd;
inline bool onleft (NODE &x, NODE y, NODE z) {
	if (((y - x) ^ (z - x)) > EPS) return 1;
	return 0;
}
inline double dis2 (NODE x, NODE y) {
	NODE u = x - y; 
	return u.x * u.x + u.y * u.y;
}

inline std:: vector < NODE > gettb (std:: vector < NODE > &a) {
	for (auto &i: a) if (i.x == a[0].x && i.y < a[0].y || i.x < a[0].x) std:: swap(a[0], i);
	std:: sort(a.begin() + 1, a.end(), [&](NODE x, NODE y)  {
		return ((x - a[0]) ^ (y - a[0])) == 0.0 ? (x.x == y.x ? x.y < y.y : x.x < y.x) : onleft(a[0], x, y);
	});
	std:: stack < int > s;
	s.push(0), s.push(1);
	for (int i = 2; i < a.size(); ++i) {
		while (s.size() >= 2) {
			int p = s.top(); s.pop();
			int q = s.top();
			if (onleft(a[q], a[p], a[i])) {
				s.push(p);
				break;
			}
		}
		s.push(i);
	}
	std:: vector < NODE > tb;
	while (s.size()) tb.push_back(a[s.top()]), s.pop();
	std:: reverse(tb.begin(), tb.end());
	return tb;
}

const double CA[31] = {
	0, 1.43291123998231, 1.50334167997969, 1.52600074984198, 1.53724487977365, 
	1.54397185973276, 1.54845013970555, 1.55164633968612, 1.55404229967156, 
	1.55590519966024, 1.55739517965118, 1.55861404964377, 1.55962963963760, 
	1.56048890963238, 1.56122536962790, 1.56186359962403, 1.56242200962063, 
	1.56291471961764, 1.56335265961498, 1.56374449961259, 1.56409713961045, 
	1.56441618960851, 1.56470622960675, 1.56497103960514, 1.56521378960367, 
	1.56543710960231, 1.56564324960106, 1.56583411959990, 1.56601134959882, 
	1.56617635959782, 1.56633036959688
};

inline double getd (NODE u, NODE v) {
	if (u.k > 0 && v.k > 0) {
		if (u.y == v.y) return fabs(u.x - v.x);
		return PI / 4.0;
	}
	if (u.k < 0 && v.k > 0) std:: swap(u, v);
	if (u.k > 0 && v.k < 0) {
		int k = u.k + v.k;
		if (k < 0) k = -k;
		double a = CA[k];
		NODE t, o;
		o.x = .5 - (double)k, o.y = sqrt3h; 
		t.x = .5 - cos(a) * .5, t.y = .5 + sin(a) * .5;
		return (PI * .5 - a) * .5 + sqrt(dis2(t, o));
	}
	return sqrt(dis2(u, v));
}

inline void kagari () {
	int n; std:: string str; std:: cin >> n >> str;
	std:: vector < NODE > a;
	for (int i = 0; i < n; ++i) {
		if (str[i] == 'S')
			a.push_back({ (double)i, 0.0, 0 }),
			a.push_back({ (double)i, 1.0, 0 }),
			a.push_back({ (double)i + 1, 0.0, 0 }),
			a.push_back({ (double)i + 1, 1.0, 0 });
		else if (str[i] == 'T')
			a.push_back({ (double)i, 0.0, 0 }),
			a.push_back({ (double)i + 1, 0.0, 0 }),
			a.push_back({ (double)i + 0.5, sqrt3h, -i - 1 });
		else
			a.push_back({ (double)i + 0.5, 0.0, i + 1 }),
			a.push_back({ (double)i + 0.5, 1.0, i + 1 }),
			a.push_back({ (double)i, 0.5, i + 1 }),
			a.push_back({ (double)i + 1, 0.5, i + 1 });
	}
	
	auto tb = gettb(a);
	double ans = 0;
	for (int i = 0; i < tb.size(); ++i) ans += getd(tb[i], tb[(i + 1) % tb.size()]); 
	printf("%.10f\n", ans);
	return;
}
int main () {
	kagari();
	return 0;
}
```

事实上打表部分的代码跑的也很快……不打表也可以直接过题，然而我一开始的思路就是打表于是就这样写了。
``` cpp
std:: vector < double > j;
for (int w = 1; w <= 30; ++w) {
	double a = 1.43;
	double res, R;
	NODE o, u, U; 
	o.x = .5 - (double)w, o.y = sqrt3h; 
	U.x = U.y = .5;
	double q = dis2(o, U) - .25; res = q;
	if (w > 1) a = 1.50; 
	while (a < 1.566331) {
		u.x = .5 - cos(a) * .5, u.y = .5 + sin(a) * .5;
		double r = fabs(dis2(u, o) - q);
		if (r < res) res = r, R = a, U = u;
		a += 1e-8;
	}
	// printf("%.14f %.14f    %.14f %.14f %.14f , %f\n", res, q, R, U.x, U.y, dis2(o, U));
	j.push_back(R);
}
for (auto &i: j) printf("%.14f, ", i);
```
