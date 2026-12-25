感觉是简单的线段树题，为啥之前没有线段树题解？

还有为啥我 $\mathcal{O}(n\log n)$ 空间过不了，要写线性空间……

# Solution

求出每个磁铁的 $d_i$，我们记录当前的磁铁，每次将一个磁铁可以吸引到的之前没有加过的磁铁加进来即可（话说这个算 BFS 吗，没有 breadth-frist 诶）。

问题就变成每次找出所有之前没有找出过的 $d_i\le r,m_i\le p$ 的点。以 $d_i$ 为下标建线段树，在叶子处用 `vector` 维护 $d_i$ 为该位置且当前没有取出过的点，每个节点维护 $mn_i$ 表示子树内 $m_i$ 的最小值。

每次找点时，在线段树上递归，若 $mn_i>p$ 则返回。一个点被删除时需要经过 $\mathcal{O}(\log n)$ 个点，总复杂度为 $\mathcal{O}(n\log n)$。

# Code

```cpp
#include <bits/stdc++.h>
#define REP(i, l, r) for (int i = (l); i <= (r); ++ i)
#define DEP(i, r, l) for (int i = (r); i >= (l); -- i)
#define fi first
#define se second
#define pb emplace_back
#define mems(x, v) memset((x), (v), sizeof(x))
using namespace std;
namespace Milkcat {
	typedef long long LL;
	typedef pair<LL, LL> pii;
	const int N = 1e6 + 5;
	struct mag {
		int m, r, p; LL d;
		bool operator < (const mag& x) { return m < x.m; }
	} a[N];
	int n, x0, y0, x, y, rs, tot, t[N], po[N << 2], mn[N << 2];
	vector<int> q, s[N << 2];
	void build(int p, int l, int r) {
		if (l == r) { mn[p] = 1e9; return; }
		int mid = (l + r) >> 1;
		build(p << 1, l, mid), build(p << 1 | 1, mid + 1, r);
		mn[p] = min(mn[p << 1], mn[p << 1 | 1]);
	}
	void ins(int p, int l, int r, int t, int x) {
		int mid = (l + r) >> 1;
		if (l == r) { s[p].pb(x), mn[p] = a[x].m; return; }
		if (t <= mid) ins(p << 1, l, mid, t, x);
		if (t > mid) ins(p << 1 | 1, mid + 1, r, t, x);
		mn[p] = min(mn[p << 1], mn[p << 1 | 1]);
	}
	void clt(int p, int l, int r, int nl, int nr, int x) {
		if (mn[p] > x) return;
		if (l == r) {
			while (s[p].size() && a[s[p].back()].m <= x)
				q.pb(s[p].back()), s[p].pop_back();
			mn[p] = (s[p].size() ? a[s[p].back()].m : 1e9);
			return;
		}
		int mid = (l + r) >> 1;
		if (nl <= mid) clt(p << 1, l, mid, nl, nr, x);
		if (nr > mid) clt(p << 1 | 1, mid + 1, r, nl, nr, x);
		mn[p] = min(mn[p << 1], mn[p << 1 | 1]);
	}
	LL sqr(int x) { return 1LL * x * x; }
	int main() {
		cin >> x0 >> y0 >> a[0].p >> a[0].r >> n;
		REP(i, 1, n) {
			cin >> x >> y >> a[i].m >> a[i].p >> a[i].r;
			a[i].d = ceil(sqrt(sqr(x - x0) + sqr(y - y0)));
			t[++ tot] = a[i].d, t[++ tot] = a[i].m;
		}
		sort(t + 1, t + 1 + tot), tot = unique(t + 1, t + 1 + tot) - t - 1;
		REP(i, 0, n) {
			a[i].d = lower_bound(t + 1, t + 1 + tot, a[i].d) - t;
			a[i].m = lower_bound(t + 1, t + 1 + tot, a[i].m) - t;
			a[i].r = upper_bound(t + 1, t + 1 + tot, a[i].r) - t - 1;
			a[i].p = upper_bound(t + 1, t + 1 + tot, a[i].p) - t - 1;
		}
		sort(a + 1, a + 1 + n);
		DEP(i, n, 1) ins(1, 1, tot, a[i].d, i);
		q.pb(0);
		while (q.size()) {
			int x = q.back(); q.pop_back();
			rs ++, clt(1, 1, tot, 1, a[x].r, a[x].p);
		}
		cout << rs - 1 << '\n';
		return 0;
	}
}
int main() {
	ios::sync_with_stdio(0);
	cin.tie(0), cout.tie(0);
	int T = 1;
	while (T --) Milkcat::main();
	return 0;
}
```
