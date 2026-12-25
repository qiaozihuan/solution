提供一个复杂度较劣但是好想好写的做法。

考虑如何快速回答单次询问。Bessie 确定了她答对的题目后，Elsie 的最优策略是把 Bessie 答对的题目中 $a_i + b_i$ 前 $k$ 大的题目 ban 掉。所以问题变成选一个集合 $S$，使得 $\sum\limits_{i \in S} a_i$ 减去 $S$ 中 $a_i + b_i$ 前 $k$ 大的和最大。

把全部题目按照 $a_i + b_i$ 排序，枚举一个 $i \ge k$，表示在 $[1, i]$ 中恰好选了 $k$ 个，那么 $[i + 1, n]$ 中的可以全选。设 $s_i = \sum\limits_{j = i}^n a_j$，此时答案为 $s_{i + 1} - f(k, i)$，$f(k, i)$ 为 $[1, i]$ 中 $b_j$ 前 $k$ 小的和，可以在枚举 $i$ 时树状数组维护，也可以主席树上二分。所以单组询问能在 $O(n \log n)$ 时间内解决。

这时候你猜一手决策单调性，写一发发现过了。证明也很简单，设 $g(k, i) = s_{i + 1} - f(k, i)$，需要证：
$$
g(k, i) + g(k + 1, i + 1) \ge g(k, i + 1) + g(k + 1, i)
$$
即证：
$$
f(k, i) + f(k + 1, i + 1) \le f(k, i + 1) + f(k + 1, i)
$$
这个东西也就是 $f(k, i) - f(k, i + 1) \le f(k + 1, i) - f(k + 1, i + 1)$。考虑 $b_{i + 1}$：

- 如果 $b_{i + 1}$ 在 $[1, i + 1]$ 中排名 $\le k$，那么左式等于 $[1, i]$ 中第 $k$ 小减去 $b_{i + 1}$，右式等于 $[1, i]$ 中第 $k + 1$ 小减去 $b_{i + 1}$；
- 如果 $b_{i + 1}$ 在 $[1, i + 1]$ 中排名 $= k + 1$，那么左式等于 $0$，右式等于 $[1, i]$ 中第 $k + 1$ 小减去 $b_{i + 1}$；
- 如果 $b_{i + 1}$ 在 $[1, i + 1]$ 中排名 $> k + 1$，那么左式和右式都等于 $0$。

时间复杂度 $O(n \log^2 n)$。

```cpp
#include <bits/stdc++.h>
#define pb emplace_back
#define fst first
#define scd second
#define mkp make_pair
#define uint unsigned
#define mems(a, x) memset((a), (x), sizeof(a))

using namespace std;
typedef long long ll;
typedef double db;
typedef unsigned long long ull;
typedef long double ldb;
typedef pair<ll, ll> pii;

const int maxn = 200100;

ll n, m, f[maxn], p[maxn], ans[maxn];
pii lsh[maxn];

struct node {
	ll a, b;
} a[maxn];

struct BIT {
	ll c[maxn];
	
	inline void update(ll x, ll d) {
		for (int i = x; i <= n; i += (i & (-i))) {
			c[i] += d;
		}
	}
	
	inline ll query(ll x) {
		ll res = 0;
		for (int i = x; i; i -= (i & (-i))) {
			res += c[i];
		}
		return res;
	}
	
	inline ll kth(ll k) {
		ll s = 0, p = 0;
		for (int i = 19; ~i; --i) {
			if (p + (1 << i) <= n && s + c[p + (1 << i)] < k) {
				s += c[p += (1 << i)];
			}
		}
		return p + 1;
	}
} T1, T2;

void dfs(int l, int r, int pl, int pr) {
	if (l > r || pl > pr) {
		return;
	}
	int mid = (l + r) >> 1, x = -1;
	for (int i = pl; i <= pr; ++i) {
		if (i) {
			T1.update(p[i], 1);
			T2.update(p[i], lsh[p[i]].fst);
		}
		if (i >= mid) {
			int t = T1.kth(mid);
			ll v = f[i + 1] - T2.query(t);
			if (v > ans[mid]) {
				ans[mid] = v;
				x = i;
			}
		}
	}
	for (int i = pl; i <= pr; ++i) {
		if (i) {
			T1.update(p[i], -1);
			T2.update(p[i], -lsh[p[i]].fst);
		}
	}
	dfs(l, mid - 1, pl, x);
	for (int i = pl; i < x; ++i) {
		if (i) {
			T1.update(p[i], 1);
			T2.update(p[i], lsh[p[i]].fst);
		}
	}
	dfs(mid + 1, r, x, pr);
	for (int i = pl; i < x; ++i) {
		if (i) {
			T1.update(p[i], -1);
			T2.update(p[i], -lsh[p[i]].fst);
		}
	}
}

void solve() {
	scanf("%lld%lld", &n, &m);
	for (int i = 1; i <= n; ++i) {
		scanf("%lld%lld", &a[i].a, &a[i].b);
	}
	sort(a + 1, a + n + 1, [&](const node &a, const node &b) {
		return a.a + a.b > b.a + b.b;
	});
	for (int i = 1; i <= n; ++i) {
		lsh[i] = pii(a[i].b, i);
	}
	sort(lsh + 1, lsh + n + 1);
	for (int i = n; i; --i) {
		f[i] = f[i + 1] + a[i].a;
	}
	for (int i = 1; i <= n; ++i) {
		p[i] = lower_bound(lsh + 1, lsh + n + 1, pii(a[i].b, i)) - lsh;
	}
	mems(ans, -0x3f);
	dfs(0, n, 0, n);
	while (m--) {
		int x;
		scanf("%d", &x);
		printf("%lld\n", ans[x]);
	}
}

int main() {
	int T = 1;
	// scanf("%d", &T);
	while (T--) {
		solve();
	}
	return 0;
}

```
