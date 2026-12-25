@[Diaоsi](luogu://user/137242) 大佬用的原函数使用轮换对称式，非常精妙，我来提供一种不精妙的做法。

## 前置知识

- $n$ 倍角公式。
- 格林公式。
- 基本不定积分公式。
- 牛顿 - 莱布尼兹公式。

## 思路

应用格林公式

$$
\iint_D (x^2+y^2)dxdy = \oint_C \left( -\frac{y^3}{3}dx + \frac{x^3}{3}dy \right)
$$

使用极坐标变换。

圆上点：$x = x_0 + r\cos\theta$，$y = y_0 + r\sin\theta$。

得 $dx = -r\sin\theta d\theta$，$dy = r\cos\theta d\theta$。

---

$$\begin{equation}
\begin{split}
-\frac{y^3}{3}dx + \frac{x^3}{3}dy &= -\frac{(y_0+r\sin\theta)^3}{3}(-r\sin\theta) + \frac{(x_0+r\cos\theta)^3}{3}(r\cos\theta) \\
&= \frac{r}{3}\left[\sin\theta(y_0+r\sin\theta)^3 + \cos\theta(x_0+r\cos\theta)^3\right]d\theta \nonumber
\end{split}
\end{equation}$$

展开。

$$\begin{equation}
\begin{split}
\sin\theta(y_0+r\sin\theta)^3 &= \sin\theta(y_0^3 + 3y_0^2r\sin\theta + 3y_0r^2\sin^2\theta + r^3\sin^3\theta) \\
&= y_0^3\sin\theta + 3y_0^2r\sin^2\theta + 3y_0r^2\sin^3\theta + r^3\sin^4\theta \nonumber
\end{split}
\end{equation}$$

$$\begin{equation}
\begin{split}
\cos\theta(x_0+r\cos\theta)^3 &= \cos\theta(x_0^3 + 3x_0^2r\cos\theta + 3x_0r^2\cos^2\theta + r^3\cos^3\theta) \\
&= x_0^3\cos\theta + 3x_0^2r\cos^2\theta + 3x_0r^2\cos^3\theta + r^3\cos^4\theta \nonumber
\end{split}
\end{equation}$$

---

$$
\int y_0^3\sin\theta d\theta = -y_0^3\cos\theta
$$

$$
\int 3y_0^2r\sin^2\theta d\theta = 3y_0^2r\left(\frac{\theta}{2} - \frac{\sin 2\theta}{4}\right) = \frac{3y_0^2r}{2}\theta - \frac{3y_0^2r}{4}\sin 2\theta
$$

使用 $\sin^3\theta = \dfrac{3\sin\theta - \sin 3\theta}{4}$：

$$\begin{equation}
\begin{split}
\int 3y_0r^2\sin^3\theta d\theta &= 3y_0r^2\int\frac{3\sin\theta - \sin 3\theta}{4}d\theta \\
&= \frac{9y_0r^2}{4}(-\cos\theta) - \frac{3y_0r^2}{4}\cdot\frac{-\cos 3\theta}{3} \\
&= -\frac{9y_0r^2}{4}\cos\theta + \frac{y_0r^2}{4}\cos 3\theta \nonumber
\end{split}
\end{equation}$$

使用 $\sin^4\theta = \dfrac{3-4\cos 2\theta+\cos 4\theta}{8}$：

$$\begin{equation}
\begin{split}
\int r^3\sin^4\theta d\theta &= r^3\int\frac{3-4\cos 2\theta+\cos 4\theta}{8}d\theta \\
&= \frac{3r^3}{8}\theta - \frac{4r^3}{8}\cdot\frac{\sin 2\theta}{2} + \frac{r^3}{8}\cdot\frac{\sin 4\theta}{4} \\
&= \frac{3r^3}{8}\theta - \frac{r^3}{4}\sin 2\theta + \frac{r^3}{32}\sin 4\theta \nonumber
\end{split}
\end{equation}$$

---

$$
\int x_0^3\cos\theta d\theta = x_0^3\sin\theta
$$

$$
\int 3x_0^2r\cos^2\theta d\theta = 3x_0^2r\left(\frac{\theta}{2} + \frac{\sin 2\theta}{4}\right) = \frac{3x_0^2r}{2}\theta + \frac{3x_0^2r}{4}\sin 2\theta
$$

使用 $\cos^3\theta = \dfrac{3\cos\theta + \cos 3\theta}{4}$：

$$\begin{equation}
\begin{split}
\int 3x_0r^2\cos^3\theta d\theta &= 3x_0r^2\int\frac{3\cos\theta + \cos 3\theta}{4}d\theta \\
&= \frac{9x_0r^2}{4}\sin\theta + \frac{3x_0r^2}{4}\cdot\frac{\sin 3\theta}{3} \\
&= \frac{9x_0r^2}{4}\sin\theta + \frac{x_0r^2}{4}\sin 3\theta \nonumber
\end{split}
\end{equation}$$

使用 $\cos^4\theta = \dfrac{3+4\cos 2\theta+\cos 4\theta}{8}$：

$$\begin{equation}
\begin{split}
\int r^3\cos^4\theta d\theta &= r^3\int\frac{3+4\cos 2\theta+\cos 4\theta}{8}d\theta \\
&= \frac{3r^3}{8}\theta + \frac{4r^3}{8}\cdot\frac{\sin 2\theta}{2} + \frac{r^3}{8}\cdot\frac{\sin 4\theta}{4} \\
&= \frac{3r^3}{8}\theta + \frac{r^3}{4}\sin 2\theta + \frac{r^3}{32}\sin 4\theta \nonumber
\end{split}
\end{equation}$$

---

综上，得

$$
F(\theta) = \frac{r}{3}\Bigg[
-y_0^3\cos\theta + \frac{3y_0^2r}{2}\theta - \frac{3y_0^2r}{4}\sin 2\theta - \frac{9y_0r^2}{4}\cos\theta + \frac{y_0r^2}{4}\cos 3\theta
$$
$$
+ \frac{3r^3}{8}\theta - \frac{r^3}{4}\sin 2\theta + \frac{r^3}{32}\sin 4\theta
$$
$$
+ x_0^3\sin\theta + \frac{3x_0^2r}{2}\theta + \frac{3x_0^2r}{4}\sin 2\theta + \frac{9x_0r^2}{4}\sin\theta + \frac{x_0r^2}{4}\sin 3\theta
$$
$$
+ \frac{3r^3}{8}\theta + \frac{r^3}{4}\sin 2\theta + \frac{r^3}{32}\sin 4\theta
\Bigg]
$$

---

合并同类项。

$\cos \theta$ 项：

$$
-y_0^3\cos\theta - \frac{9y_0r^2}{4}\cos\theta = -y_0\left(y_0^2 + \frac{9r^2}{4}\right)\cos\theta
$$

$\sin \theta$ 项：

$$
x_0^3\sin\theta + \frac{9x_0r^2}{4}\sin\theta = x_0\left(x_0^2 + \frac{9r^2}{4}\right)\sin\theta
$$

$\cos 3\theta$ 项：

$$
\frac{y_0r^2}{4}\cos 3\theta
$$

$\sin 3\theta$ 项：

$$
\frac{x_0r^2}{4}\sin 3\theta
$$

$\sin 2\theta$ 项：

$$
-\frac{3y_0^2r}{4}\sin 2\theta + \frac{3x_0^2r}{4}\sin 2\theta - \frac{r^3}{4}\sin 2\theta + \frac{r^3}{4}\sin 2\theta = \frac{3r}{4}(x_0^2 - y_0^2)\sin 2\theta
$$

$\sin 4\theta$ 项：

$$
\frac{r^3}{32}\sin 4\theta + \frac{r^3}{32}\sin 4\theta = \frac{r^3}{16}\sin 4\theta
$$

$\theta$ 项：

$$\begin{equation}
\begin{split}
\frac{3y_0^2r}{2}\theta + \frac{3x_0^2r}{2}\theta + \frac{3r^3}{8}\theta + \frac{3r^3}{8}\theta &= \frac{3r}{2}(x_0^2 + y_0^2)\theta + \frac{3r^3}{4}\theta \\
&= \frac{3r}{4}(2x_0^2 + 2y_0^2 + r^2)\theta \nonumber
\end{split}
\end{equation}$$

---

综上，得

$$
F(\theta) = \frac{r}{3}\Bigg[
-y_0\left(y_0^2 + \frac{9r^2}{4}\right)\cos\theta + x_0\left(x_0^2 + \frac{9r^2}{4}\right)\sin\theta + \frac{r^2}{4}(y_0\cos 3\theta + x_0\sin 3\theta) + \frac{3r}{4}(x_0^2 - y_0^2)\sin 2\theta + \frac{r^3}{16}\sin 4\theta + \frac{3r}{4}(2x_0^2 + 2y_0^2 + r^2)\theta
\Bigg] + C
$$

对于每段圆弧，应用牛顿 - 莱布尼兹公式，使用切割法求解即可。时间复杂度 $O(T n^2 \log n)$。

使用三维凸包的 Chan's Algorithm 可以优化到 $O(Tn \log n)$，但实现很复杂，留给读者当作作业。

::::success[AC code]{close}
```cpp
#include <bits/stdc++.h>
using namespace std;
constexpr int N = 1e3 + 5;
constexpr long double eps = 1e-12;
constexpr long double PI = 3.14159265358979323846L;
mt19937_64 rnd(chrono::steady_clock::now().time_since_epoch().count());
class Point {
public:
	long double x, y;
	Point(long double xx = 0, long double yy = 0) { x = xx, y = yy; }
	inline bool operator < (const Point &a) const { return fabsl(x - a.x) > eps ? x < a.x : y < a.y; }
	inline bool operator == (const Point &a) const { return fabsl(x - a.x) < eps && fabsl(y - a.y) < eps; }
	inline friend istream &operator >>(istream &is, Point &a) { return is >> a.x >> a.y; }
};
inline Point operator + (const Point &a, const Point &b) { return Point(a.x + b.x, a.y + b.y); }
inline Point operator - (const Point &a, const Point &b) { return Point(a.x - b.x, a.y - b.y); }
inline long double len(Point a) { return sqrtl(a.x * a.x + a.y * a.y); }
class Circle {
public:
	Point o;
	long double r;
	Circle(Point oo = { 0, 0 }, long double rr = 0) { o = oo, r = rr; }
	inline bool operator < (const Circle &a) const { return o == a.o ? r < a.r : o < a.o; }
	inline bool operator == (const Circle &a) const { return o == a.o && r - a.r == 0; }
	inline friend istream &operator >>(istream &is, Circle &a) { return is >> a.o >> a.r; }
} c[N];
inline int judge(Circle c1, Circle c2) {
	Point o = c2.o - c1.o;
	if ((c1.r + c2.r) * (c1.r + c2.r) - len(o) * len(o) <= 0) return 0;
	if ((c1.r - c2.r) * (c1.r - c2.r) - len(o) * len(o) >= 0) return (c1.r - c2.r) <= 0 ? 1 : 2;
	return 3;
}
inline pair<long double, long double> solve(Circle c1, Circle c2) {
	Point o = c2.o - c1.o;
	long double half = acosl(((c1.r + c2.r) * (c1.r - c2.r) + len(o) * len(o)) / (2.0 * len(o) * c1.r)), t = atan2l(o.y, o.x);
	(t < 0) ? t += 2 * PI : 0;
	long double begin = t - half, end = t + half;
	(begin < 0) ? begin += 2 * PI : 0;
	(end > 2 * PI) ? end -= 2 * PI : 0;
	return { begin, end };
}
inline long double F(Circle c, long double t) {
	long double r = c.r, x = c.o.x, y = c.o.y, r2 = r * r, r3 = r2 * r;
	return r / 3 * (-y * (y * y + 9 * r2 / 4) * cosl(t) + x * (x * x + 9 * r2 / 4) * sinl(t) + r2 / 4 * (y * cosl(3 * t) + x * sinl(3 * t)) + 3 * r / 4 * (x * x - y * y) * sinl(2 * t) + r3 / 16 * sinl(4 * t) + 3 * r / 4 * (2 * x * x + 2 * y * y + r2) * t);
}
int T, n;
Point e[N];
int main() {
	ios::sync_with_stdio(false);
	cin.tie(nullptr);
	cout.tie(nullptr);
	cin >> T;
	while (T--) {
		cin >> n;
		long double ans = 0;
		for (int i = 1; i <= n; ++i) {
			cin >> c[i];
			if (c[i].r == 0) --i, --n;
		}
		sort(c + 1, c + n + 1);
		n = unique(c + 1, c + n + 1) - c - 1;
		for (int i = 1; i <= n; ++i) {
			int flag = 0, m = 0;
			for (int j = 1; j <= n; j++) flag |= (i != j && judge(c[i], c[j]) == 1);
			if (flag) continue;
			for (int j = 1; j <= n; ++j) {
				if (i == j || judge(c[i], c[j]) != 3) continue;
				pair<long double, long double> ang = solve(c[i], c[j]);
				if (ang.first <= ang.second) e[++m] = { ang.first, ang.second };
				else e[++m] = { ang.first, 2 * PI }, e[++m] = { 0, ang.second };
			}
			e[++m] = { 2 * PI, 2 * PI };
			sort(e + 1, e + m + 1);
			long double lst = 0;
			for (int j = 1; j <= m; ++j) {
				if (lst < e[j].x) ans += F(c[i], e[j].x) - F(c[i], lst), lst = e[j].y;
				else if (lst < e[j].y) lst = e[j].y;
			}
		}
		cout << fixed << setprecision(3) << ans << '\n';
	}
	return 0;
}
```
::::
