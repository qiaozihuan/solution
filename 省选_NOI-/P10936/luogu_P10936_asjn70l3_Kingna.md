## [P10936](https://www.luogu.com.cn/problem/P10936)

一个入侵者 $a$ 被第 $b$ 号塔的第 $c$ 次导弹袭击中，可以连边 $a\to (b,c)$。

因为有时间的限制，显然不能连接 $a\to (b,+∞)$。因为时间具有单调性，时间越多，入侵者就越能被消灭。则二分时间 $mid$，若第 $b$ 号塔的第 $c$ 次导弹的发射时间小于等于 $mid$，则连边。


最后看每一个入侵者是否被一个点对 $(b,c)$ 所连接，即可以采用二分图匹配。

```cpp
#include <bits/stdc++.h>
using namespace std;

#define PII pair<int, int>
#define _for(i, a, b) for (int i = (a); i <= (b); i++)
#define _pfor(i, a, b) for (int i = (a); i >= (b); i--)
#define int long long

const int N = 3e5 + 5, mod = 998244353;

int n, m, match[N], vis[N];
double T1, T2, V;
struct edge {
	double x, y;
}a[N], b[N];
vector<int> G[N];

int solve(int x, int tag) {
	if (vis[x] == tag) return 0;
	vis[x] = tag;
	for (auto y : G[x]) {
		if (!match[y] || solve(match[y], tag)) {
			match[y] = x;
			return 1;
		}
	}
	return 0;
}

int check(double mid) {
	memset(match, 0, sizeof match);
	memset(vis, 0, sizeof vis);
	_for(i, 1, m) G[i].clear();
	int num = min(m, (int)floor((mid + T2) / (T1 + T2)));
	_for(i, 1, m) {
		_for(j, 1, n) {
			_for(k, 1, num) {
				double tmp = sqrt((b[i].x - a[j].x) * (b[i].x - a[j].x) + (b[i].y - a[j].y) * (b[i].y - a[j].y)) / V + (k - 1) * (T1 + T2) + T1;
				if (tmp > mid) continue;
				G[i].push_back((j - 1) * num + k + m);
			} 
		}
	}
	_for(i, 1, m) {
		if (!solve(i, i)) return 0;
	}
	return 1;
}

signed main() {
	cin >> n >> m >> T1 >> T2 >> V;
	T1 /= 60.0;
	_for(i, 1, m) cin >> b[i].x >> b[i].y;
	_for(i, 1, n) cin >> a[i].x >> a[i].y;
	double l = 1, r = 1e6;
	int cnt = 100;
	while (cnt--) {
		double mid = (l + r) / 2;
		if (check(mid)) r = mid;
		else l = mid;
	}
	printf("%.10lf", l);
}
```
