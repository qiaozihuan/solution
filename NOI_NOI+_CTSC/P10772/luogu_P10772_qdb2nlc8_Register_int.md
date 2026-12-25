简单题，但是没有大样例调牛魔。

首先正负分开，只考虑一直往正方向走的情况。可以观察出：必然存在一种最优方案，每天只坐一辆车。

为什么呢？不妨设坐了两辆及以上，进行讨论：

1. 起始点两辆车都有经过。那我还不如直接在原地等更优的一辆。
2. 起始点只有一辆车经过。如果你坐的车能追上后面那辆，那后面那辆一定比你现在这辆菜，换乘不优。

因此每个人的策略如下：

- 先贪心，尽可能远地坐 $x$ 天。之后挑一辆最优的车一步回家。

只考虑最后一天所乘坐的车。那么对于车 $[l_i,r_i]$，他在当天的 $t$ 时刻能到达的位置为 $(r_i-l_i)t+l_i$，画出来是一次函数的形式。只保留凸包即可。

分析复杂度：每辆车只可能在一天内成为最优选项，只会被计算一次。总时间复杂度 $\mathcal{O}(n\log n)$，瓶颈在于排序。

```cpp
#include <bits/stdc++.h>

using namespace std;

typedef long long ll;

const int MAXN = 1e6 + 10;

struct frac {
	ll x, y;
	frac(ll x = 0, ll y = 1) : x(x), y(y) {}
	inline frac simp() {
		ll d = abs(__gcd(x, y)); x /= d, y /= d;
		return *this;
	}
	frac operator + (const frac &rhs) const {
		return frac(x * rhs.y + rhs.x * y, y * rhs.y).simp();
	}
	frac operator * (const frac &rhs) const {
		return frac(x * rhs.x, y * rhs.y).simp();
	}
	bool operator < (const frac &rhs) const { return x * rhs.y < rhs.x * y; }
};

struct func {
	ll k, b; frac l;
	func(ll k = 0, ll b = 0, frac l = frac()) : k(k), b(b), l(l) {}
	bool operator < (const func &rhs) const { return k == rhs.k ? b < rhs.b : k < rhs.k; }
	frac operator () (frac x) { return x * k + b; }
};

inline 
frac calc(func x, func y) {
	if (x.k == y.k) return 0;
	if (x.k < y.k) swap(x, y);
	return frac(y.b - x.b, x.k - y.k).simp();
}

frac ans[MAXN];

struct Solver {
	
	int n, m; pair<int, int> a[MAXN], q[MAXN];
	
	func s[MAXN]; int tp;
	
	inline 
	void solve() {
		sort(a + 1, a + n + 1), sort(q + 1, q + m + 1);
		int pos = 0, i = 0, j = 1, k = 1;
		for (; ; ) {
			int nxt = pos; vector<func> tmp;
			for (; j <= n && a[j].first <= pos; j++) {
				if (a[j].second <= pos) continue;
				nxt = max(nxt, a[j].second);
				tmp.emplace_back(a[j].second - a[j].first, a[j].first); 
			}
			sort(tmp.begin(), tmp.end()), tp = 0;
			for (func x : tmp) {
				for (; tp && calc(s[tp], x) < s[tp].l; tp--);
				if (tp) x.l = calc(s[tp], x);
				if (x.l < 1) s[++tp] = x;
			}
			s[tp + 1].l = 1;
			for (int t = 1; k <= m; k++) {
				for (; t <= tp && s[t](s[t + 1].l) < q[k].first; t++);
				if (t > tp) break;
				ans[q[k].second] = calc(s[t], func(0, q[k].first)) + i;
			}
			if (k > m) break;
			pos = nxt, i++;
		}
	}
	
} pos, neg;

int n, m;

int main() {
	scanf("%d%d", &n, &m);
	for (int i = 1, l, r; i <= n; i++) {
		scanf("%d%d", &l, &r);
		if (l < r) pos.a[++pos.n] = make_pair(l, r);
		else neg.a[++neg.n] = make_pair(-l, -r);
	}
	for (int i = 1, x; i <= m; i++) {
		scanf("%d", &x);
		if (x > 0) pos.q[++pos.m] = make_pair(x, i);
		else neg.q[++neg.m] = make_pair(-x, i);
	}
	pos.solve(), neg.solve();
	for (int i = 1; i <= m; i++) printf("%lld %lld\n", ans[i].x, ans[i].y);
}
```
