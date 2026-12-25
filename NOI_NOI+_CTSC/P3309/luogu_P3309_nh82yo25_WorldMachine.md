手玩一下样例，发现答案好像一定在凸包上。实际上有：
$$
\max\{xx_0+yy_0\}=\left\{
\begin{aligned}
&y_0\cdot\max\left\{\dfrac{x_0}{y_0}\cdot x+y\right\}&y_0>0\\
&y_0\cdot\min\left\{\dfrac{x_0}{y_0}\cdot x+y\right\}&y_0<0
\end{aligned}
\right.
$$
这就是斜率优化的形式，所以我们要维护的就是区间上/下凸壳。

如果允许离线的话，可以直接上线段树，对于每个点维护其管辖区间的凸包，询问时拆成 $\mathcal O(\log n)$ 个区间，每个区间三分即可。

现在强制在线，有种叫平衡树维护凸包的东西，套到线段树里好像就行了，但是我不会，所以想了另外一种做法：类似于二进制分组，对于线段树的一个节点 $[l,r]$，当 $r$ 被加入时才建出整个区间的凸包（反正 $r$ 加入前也查不到我这来），这样复杂度就是对的了，为 $\mathcal O(n\log^2 n)$。

不卡常。

```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N = 400005, eps = 3;
int n, len;
char qwq;
ll ans;
struct point { int x, y; } pt[N], t[N];
bool operator<(point a, point b) { return a.x == b.x ? a.y < b.y : a.x < b.x; }
ll operator*(point a, point b) { return (ll)a.x * b.y - (ll)a.y * b.x; }
point operator-(point a, point b) { return {a.x - b.x, a.y - b.y}; }
ll mul(point a, point b) { return (ll)a.x * b.x + (ll)a.y * b.y; }
ll solve(const basic_string<point> &v, point x) {
	int l = 0, r = v.size() - 1, tmp, mid1, mid2;
	while (r - l >= eps) {
		tmp = (r - l) / 3, mid1 = l + tmp, mid2 = r - tmp;
		if (mul(v[mid1], x) > mul(v[mid2], x)) r = mid2;
		else l = mid1;
	}
	ll ans = LLONG_MIN;
	for (int i = l; i <= r; i++) ans = max(ans, mul(v[i], x));
	return ans;
}
basic_string<point> u[N << 2], d[N << 2];
#define lc (p << 1)
#define rc (lc | 1)
void build(int p, int l, int r) {
	int tot = 0;
	for (int i = l; i <= r; i++) t[++tot] = pt[i];
	sort(t + 1, t + 1 + tot);
	auto &U = u[p], &D = d[p];
	for (int i = 1; i <= tot; i++) {
		while (U.size() >= 2 && (t[i] - U[U.size() - 2]) * (U[U.size() - 1] - U[U.size() - 2]) <= 0) U.pop_back();
		U.push_back(t[i]);
	}
	for (int i = 1; i <= tot; i++) {
		while (D.size() >= 2 && (t[i] - D[D.size() - 2]) * (D[D.size() - 1] - D[D.size() - 2]) >= 0) D.pop_back();
		D.push_back(t[i]);
	}
}
void upd(int p, int l, int r, int x) {
	if (x == r) build(p, l, r);
	if (l == r) return;
	int mid = (l + r) >> 1;
	x <= mid ? upd(lc, l, mid, x) : upd(rc, mid + 1, r, x);
}
ll qry(int p, int l, int r, int s, int e, point x) {
	if (s <= l && r <= e) return x.y > 0 ? solve(u[p], x) : solve(d[p], x);
	int mid = (l + r) >> 1;
	ll ans = LLONG_MIN;
	if (s <= mid) ans = max(ans, qry(lc, l, mid, s, e, x));
	if (e > mid) ans = max(ans, qry(rc, mid + 1, r, s, e, x));
	return ans;
}
void decode(int &x) { x ^= (ans & 0x7fffffff); }
int main() {
	ios::sync_with_stdio(0);
	cin.tie(0), cout.tie(0);
	cin >> n >> qwq;
	char op; int l, r; point x;
	for (int i = 1; i <= n; i++) {
		cin >> op >> x.x >> x.y;
		if (qwq != 'E') decode(x.x), decode(x.y);
		if (op == 'A') pt[++len] = x, upd(1, 1, n, len);
		else {
			cin >> l >> r;
			if (qwq != 'E') decode(l), decode(r);
			cout << (ans = qry(1, 1, n, l, r, x)) << '\n';
		}
	}
}
```
