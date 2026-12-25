放一个计算几何让你知道你打的是 CPC（

先不管这个点不相同的条件，直接大力设 $dp_{i,j,k}$ 表示从 $i$ 出发，下一个点到 $j$，总共走了 $k$ 条边的方案数。先枚举 $j$，进行极角排序后枚举 $i$，那么能转移到的点是一段区间，可以简单做到 $\mathcal{O}(n^2\log n)$。

不难发现，即使不管点不相同的条件，也只会多算一种情况，即有恰好三个点是钝角的凸四边形。此时我们可以枚举 $A,C$，那么 $B,D$ 要满足的条件可以分为两类：

- $\angle ABC,\angle ADC>\frac{\pi}2$。
- $\angle BCD>\frac{\pi}2$。

可以直接处理出所有满足第一类条件的点，第二类条件枚举 $B$ 做双指针即可。总时间复杂度 $\mathcal{O}(kn^2\log n+n^3)$，其中 $k=3$，可以通过。

$n$ 开大的目的是防止 $\mathcal{O}(n^4/w)$ 的做法通过。如果有正解被卡常的选手在这里谢罪了。

:::info[std]
```cpp
#include <bits/stdc++.h>

using namespace std;

typedef long long ll;

const int MAXN = 8e2 + 10;

struct Point {
	ll x, y;
	Point(ll x = 0, ll y = 0) : x(x), y(y) {}
	Point operator + (const Point &rhs) const { return Point(x + rhs.x, y + rhs.y); }
	Point operator - (const Point &rhs) const { return Point(x - rhs.x, y - rhs.y); }
	ll operator * (const Point &rhs) const { return x * rhs.x + y * rhs.y; }
	ll operator ^ (const Point &rhs) const { return x * rhs.y - y * rhs.x; }
	double arg() { return atan2(y, x); }
	bool operator < (const Point &rhs) const {
		int su = y > 0 || (y == 0 && x >= 0);
		int sv = rhs.y > 0 || (rhs.y == 0 && rhs.x >= 0);
		if (su != sv) return su > sv; ll w = *this ^ rhs;
		if (w) return w > 0; return (*this * *this) < (rhs * rhs);
	}
};

int n; Point a[MAXN];

ll f[MAXN][MAXN], g[MAXN][MAXN], ans[MAXN], sum[MAXN << 1];

int w[MAXN << 1], sw[MAXN << 1], L[MAXN], R[MAXN];

int main() {
	scanf("%d", &n);
	for (int i = 1; i <= n; i++) scanf("%lld%lld", &a[i].x, &a[i].y);
	for (int i = 1; i <= n; i++) {
		for (int j = 1; j <= n; j++) if (i != j) f[i][j] = 1;
	}
	for (int _ = 0; _ < 3; _++) {
		for (int i = 1; i <= n; i++) {
			vector<int> tmp;
			for (int j = 1; j <= n; j++) if (j != i) tmp.emplace_back(j);
			sort(tmp.begin(), tmp.end(), [&](int p, int q) { return a[p] - a[i] < a[q] - a[i]; });
			for (int j = 0; j < n - 1; j++) tmp.emplace_back(tmp[j]);
			ll sum = 0;
			for (int j = 0, k = 0, l = 0; j < n - 1; j++) {
				for (; k < j; sum -= f[i][tmp[k]], k++);
				for (; k < j + n - 1; ) {
					if ((a[tmp[k]] - a[i]) * (a[tmp[j]] - a[i]) < 0) break;
					if ((a[tmp[k]] - a[i] ^ a[tmp[j]] - a[i]) > 0) break;
					sum -= f[i][tmp[k]], k++;
				}
				for (; l < k; sum += f[i][tmp[l]], l++);
				for (; l < j + n - 1; ) {
					if ((a[tmp[l]] - a[i]) * (a[tmp[j]] - a[i]) >= 0) break;
					sum += f[i][tmp[l]], l++;
				}
				g[tmp[j]][i] = sum;
			}
		}
		memcpy(f, g, sizeof g), memset(g, 0, sizeof g);
	}
	for (int i = 1; i <= n; i++) {
		for (int j = 1; j <= n; j++) ans[i] += f[i][j];
	}
	for (int i = 1; i <= n; i++) {
		vector<int> tmp;
		for (int j = 1; j <= n; j++) if (j != i) tmp.emplace_back(j);
		sort(tmp.begin(), tmp.end(), [&](int p, int q) { return a[p] - a[i] < a[q] - a[i]; });
		for (int j = 0; j < n - 1; j++) tmp.emplace_back(tmp[j]);
		for (int j = 0, l = 0, r = 0; j < n - 1; j++) {
			Point u = a[tmp[j]] - a[i];
			for (l = max(l, j + 1); l < j + n - 1; l++) {
				if (u * (a[tmp[l]] - a[i]) < 0 || (u ^ a[tmp[l]] - a[i]) < 0) break;
			}
			for (r = max(r, l); r < j + n - 1 && u * (a[tmp[r]] - a[i]) < 0; r++);
			L[j] = l, R[j] = r;
		}
		for (int j = 1; j <= n; j++) {
			if (i == j) continue;
			for (int k = 0; k < n - 1; k++) w[k] = ((a[i] - a[tmp[k]]) * (a[j] - a[tmp[k]]) < 0);
			for (int k = 0; k < n - 1; k++) w[k + n - 1] = w[k];
			for (int k = 0; k < (n << 1) - 2; k++) sw[k + 1] = sw[k] + w[k];
			for (int k = 0; k < n - 1; k++) if (w[k]) ans[j] -= sw[R[k]] - sw[L[k]];
		}
	}
	for (int i = 1; i <= n; i++) printf("%lld\n", ans[i]);
}
```
:::
