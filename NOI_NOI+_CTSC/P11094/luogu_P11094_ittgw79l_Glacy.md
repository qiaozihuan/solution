注意到对于每个树 $i$ 存在数 $L_i,R_i$ 满足树 $i$ 可以砍掉当且仅当询问的区间 $[l,r]$ 满足 $[L_i,i]\subseteq[l,r]\vee[i,R_i]\subseteq[l,r]$，$[L_i,i]$ 和 $[i,R_i]$ 的实际意义是最小的区间满足树 $i$ 可以向左/右倒。

考虑对每个树 $i$ 计算 $ll_i=\min\set{j | x_j \ge x_i - h_i}$ 和 $rr_i=\max\set{j | x_j \le x_i + h_i}$，显然有 $L_i \le ll_i$ 且 $rr_i \le R_i$（要求这些树都可以砍）。

注意到树 $i$ 可以向左砍倒要求 $[ll_i,i-1]$ 中 $h$ 最大的树 $j$ 可以向左砍倒或可以向右砍倒且这不影响到树 $i$，即 $R_j<i \vee L_i \le L_j$，向右类似，这些区间之间有包含关系，所以可以按长度不减的顺序计算所有 $[L_i,i]$ 和 $[i,R_i]$。

计算出这些区间后，容易用二维数点统计答案。

```cpp
#include <bits/stdc++.h>
using namespace std;

int n, q, l, r, x[500471], h[500471], ans[500471], L[500471], R[500471], ll[500471], rr[500471], pos[500471][2];
vector<pair<int, int>> V[500471], Q[500471], V0[500471];
vector<int> V2[500471][2], V3[500471][2];

namespace seg {
int argmax(int x, int y) {
	return h[x] > h[y] ? x : y;
}

int sum(int x, int y) {
	return x + y;
}

struct {
	int val[2000471];
	void build(int l, int r, int o, function<int(int, int)> f, int x) {
		if (l == r) {
			val[o] = x;
			return;
		}
		int mid = (l + r) / 2;
		build(l, mid, o << 1, f, x);
		build(mid + 1, r, o << 1 | 1, f, x);
		val[o] = f(val[o << 1], val[o << 1 | 1]);
	}

	int query(int ll, int rr, int l, int r, int o, function<int(int, int)> f, int x) {
		if (ll <= l && r <= rr) {
			return val[o];
		} else if (ll <= r && l <= rr) {
			int mid = (l + r) / 2;
			return f(query(ll, rr, l, mid, o << 1, f, x), query(ll, rr, mid + 1, r, o << 1 | 1, f, x));
		} else {
			return x;
		}
	}

	void update(int p, int v, int l, int r, int o, function<int(int, int)> f) {
		if (l == r) {
			val[o] = f(val[o], v);
			return;
		}
		int mid = (l + r) / 2;
		if (p <= mid) {
			update(p, v, l, mid, o << 1, f);
		} else {
			update(p, v, mid + 1, r, o << 1 | 1, f);
		}
		val[o] = f(val[o << 1], val[o << 1 | 1]);
	}
} T1, T2;
}

signed main() {
	cin.tie(nullptr) -> sync_with_stdio(false);
	cin >> n >> q;
	for (int i = 1; i <= n; i++) {
		cin >> x[i] >> h[i];
	}
	x[0] = x[1];
	x[n + 1] = x[n];
	for (int i = 1; i <= n; i++) {
		int l = 0, r = i;
		while (l < r) {
			int mid = (l + r) / 2;
			if (x[mid] <= x[i] - h[i]) {
				l = mid + 1;
			} else {
				r = mid;
			}
		}
		ll[i] = l;
	}
	for (int i = n; i >= 1; i--) {
		int l = i, r = n + 1;
		while (l < r) {
			int mid = (l + r + 1) / 2;
			if (x[mid] >= x[i] + h[i]) {
				r = mid - 1;
			} else {
				l = mid;
			}
		}
		rr[i] = l;
	}
	seg::T1.build(0, n + 1, 1, seg::argmax, 0);
	for (int i = 1; i <= n; i++) {
		seg::T1.update(i, i, 0, n + 1, 1, seg::argmax);
	}
	for (int i = 1; i <= n; i++) {
		if (ll[i] == i) {
			V[1].emplace_back(i, 0);
		} else {
			int L = seg::T1.query(ll[i], i - 1, 0, n + 1, 1, seg::argmax, 0);
			V2[L][0].push_back(i);
			V3[L][1].push_back(i);
		}
		if (rr[i] == i) {
			V[1].emplace_back(i, 1);
		} else {
			int R = seg::T1.query(i + 1, rr[i], 0, n + 1, 1, seg::argmax, 0);
			V2[R][1].push_back(i);
			V3[R][0].push_back(i);
		}
	}
	for (int i = 1; i <= n; i++) {
		for (auto [j, k] : V[i]) {
			if (pos[j][k]) {
				continue;
			}
			pos[j][k] = i;
			if (k == 0) {
				for (auto l : V2[j][k]) {
					V[l - min(ll[l], j - i + 1) + 1].emplace_back(l, 0);
				}
				for (auto l : V3[j][k]) {
					if (l < j - i + 1) {
						V[rr[l] - l + 1].emplace_back(l, 1);
					}
				}
			} else {
				for (auto l : V2[j][k]) {
					V[max(rr[l], j + i - 1) - l + 1].emplace_back(l, 1);
				}
				for (auto l : V3[j][k]) {
					if (l > j + i - 1) {
						V[l - ll[l] + 1].emplace_back(l, 0);
					}
				}
			}
		}
	}
	for (int i = 1; i <= n; i++) {
		if (pos[i][0]) {
			L[i] = i - pos[i][0] + 1;
		} else {
			L[i] = 0;
		}
		if (pos[i][1]) {
			R[i] = i + pos[i][1] - 1;
		} else {
			R[i] = n + 1;
		}
	}
	for (int i = 1; i <= n; i++) {
		V0[i].emplace_back(L[i], 1);
		V0[R[i]].emplace_back(i, 1);
		V0[R[i]].emplace_back(L[i], -1);
	}
	for (int i = 0; i < q; i++) {
		cin >> l >> r;
		Q[r].emplace_back(l, i);
	}
	seg::T2.build(0, n + 1, 1, seg::sum, 0);
	for (int i = 1; i <= n; i++) {
		for (auto [l, x] : V0[i]) {
			seg::T2.update(l, x, 0, n + 1, 1, seg::sum);
		}
		for (auto [l, o] : Q[i]) {
			ans[o] = seg::T2.query(l, i, 0, n + 1, 1, seg::sum, 0);
		}
	}
	for (int i = 0; i < q; i++) {
		cout << ans[i] << "\n";
	}
}
```
