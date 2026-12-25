## 题意

[link](https://www.luogu.com.cn/problem/P4056)

## 题解

设 $f_i$ 表示考虑前 $i$ 个岛的最大收益。不难推出转移方程 $f_i = \max\limits_{j=0}^{i-1}f_j + val_i - (x_i-x_j)^2 - (y_i-y_j)^2$，且保证 $x_i > x_j$, $y_i > y_j$。

原方程不太好直接斜率优化，因为出现两个同时含 $i$ 和 $j$ 的项，考虑固定列，对每个列开一个单调队列，对每列的转移分别进行斜率优化，这样 $y_i-y_j$ 变为定值。

$$
f_i = f_j + val_i - x_i^2 - x_j^2 + 2x_ix_j - (y_i-y_j)^2
$$

$$
f_j - x_j^2 = f_i - val_i + x_i^2 + (y_i-y_j)^2 - 2x_ix_j
$$

令 $Y_j = f_j - x_j^2$, $X_j = x_j$, $K = -2x_i$，维护上凸壳斜率优化即可。

## Code

```cpp
#include <bits/stdc++.h>
#define int long long
#define ll long long
#define F(i, a, b) for (int i = (a); i <= (b); ++i)
#define D(i, a, b) for (int i = (a); i >= (b); --i)
using namespace std;
inline ll rd() {
	ll x = 0; bool f = 1; char ch = getchar();
	while (ch < '0' || ch > '9') { if (ch == '-') f = 0; ch = getchar(); }
	while (ch >= '0' && ch <= '9') x = (x << 1) + (x << 3) + (ch ^ 48), ch = getchar();
	return (f ? x : (-x));
}
const int N = 2e5 + 5, M = 1005;
int n, m, q[M][M], ff[M], ee[M];
struct V { int x, y, val, id; } a[N];
bool cmp(V u, V v) { return u.id < v.id; }
ll f[N];
ll dy(int i, int j) { return (f[j] - 1ll*a[j].x*a[j].x) - (f[i] - 1ll*a[i].x*a[i].x); }
ll dx(int i, int j) { return a[j].x - a[i].x; }
signed main() {
	n = rd(), m = rd();
	F(i, 1, n) a[i].x = rd(), a[i].y = rd(), a[i].val = rd(), a[i].id = (a[i].x - 1) * m + a[i].y;
	sort(a + 1, a + 1 + n, cmp);
//	F(i, 1, m) ff[i] = 1, ee[i] = 0, q[i][++ee[i]] = 0;
	memset(f, -0x3f, sizeof f);
	f[1] = a[1].val, q[1][++ee[1]] = 1;
	F(i, 2, n) {
		int c = a[i].y;
		F(j, 1, c) {
			while (ff[j] < ee[j] && dy(q[j][ff[j]], q[j][ff[j]+1]) > dx(q[j][ff[j]], q[j][ff[j]+1]) * (-2ll*a[i].x)) ++ff[j];
			int k = q[j][ff[j]];
			f[i] = max(f[i], f[k] + a[i].val - 1ll * (a[i].x - a[k].x) * (a[i].x - a[k].x) - 1ll * (c - j) * (c - j)); // 不要忘记取 max，因为枚举了列
		}
		while (ff[c] < ee[c] && dy(q[c][ee[c]], i) * dx(q[c][ee[c]-1], q[c][ee[c]]) >= dy(q[c][ee[c]-1], q[c][ee[c]]) * dx(q[c][ee[c]], i)) --ee[c];
		q[c][++ee[c]] = i;
	}
	cout << f[n] << '\n';
	return 0;
}
```
