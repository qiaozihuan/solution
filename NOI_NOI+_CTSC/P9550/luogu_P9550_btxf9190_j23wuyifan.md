注意到 $l1_i \le r1_i < i, l2_i \le r1_i < i$，直接 DP 暴力转移。时间复杂度 $O(n^4)$，可以获得 45 分。

看一下转移的式子：$dp[x][y] = \min(dp[p][q]+w[p]+w[x]+w[y]-p-q-x-y)$。把和 $x,y$ 有关的提出来，$dp[x][y] = \min(dp[p][q]+w[p]-p-q)+w[x]+w[y]-x-y$。$n \le 1000$，直接上二维线段树优化 DP 即可，时间复杂度 $O(n^2\log^2n)$，可以通过。二维线段树就是把两个维度分别拆到线段树上。

```cpp
#include<bits/stdc++.h>
#define lc id << 1
#define rc id << 1 | 1
using namespace std;
const int N = 1e3 + 10;
const int inf = 2e9;
int n, a[N], l1[N], l2[N], r1[N], r2[N];
struct node {
	int mn[N << 2];
	inline void pushup(int id) {
		mn[id] = min(mn[lc], mn[rc]);
	}
	inline void upd(int id, int p, int v, int l, int r) {
		if (l == r) {
			mn[id] = min(mn[id], v);
			return;
		}
		int mid = l + r >> 1;
		if (p <= mid) upd(lc, p, v, l, mid);
		else upd(rc, p, v, mid + 1, r);
		pushup(id);
	}
	inline void upd(int p, int v) {
		upd(1, p, v, 0, n);
	}
	inline int qry(int id, int l, int r, int L, int R) {
		if (L >= l && R <= r) return mn[id];
		int mid = L + R >> 1, ans = inf;
		if (l <= mid) ans = min(ans, qry(lc, l, r, L, mid));
		if (r > mid) ans = min(ans, qry(rc, l, r, mid + 1, R));
		return ans;
	}
	inline int qry(int l, int r) {
		return qry(1, l, r, 0, n);
	}
} tr[N << 2];
inline void upd(int id, int p, int p2, int v, int l, int r) {
	tr[id].upd(p2, v);
	if (l == r) return;
	int mid = l + r >> 1;
	if (p <= mid) upd(lc, p, p2, v, l, mid);
	else upd(rc, p, p2, v, mid + 1, r);
}
inline void upd(int p, int p2, int v) {
	upd(1, p, p2, v, 0, n);
}
inline int qry(int id, int l, int r, int l2, int r2, int L, int R) {
	if (L >= l && R <= r) return tr[id].qry(l2, r2);
	int mid = L + R >> 1, ans = inf;
	if (l <= mid) ans = min(ans, qry(lc, l, r, l2, r2, L, mid));
	if (r > mid) ans = min(ans, qry(rc, l, r, l2, r2, mid + 1, R));
	return ans;
}
inline int qry(int l, int r, int l2, int r2) {
	return qry(1, l, r, l2, r2, 0, n);
}
inline int w(int x, int y) {
	return a[x] + a[y] - x - y;
}
signed main() {
	cin >> n;
	for (int i = 1; i <= n; i ++) cin >> l1[i];
	for (int i = 1; i <= n; i ++) cin >> r1[i];
	for (int i = 1; i <= n; i ++) cin >> l2[i];
	for (int i = 1; i <= n; i ++) cin >> r2[i];
	for (int i = 1; i <= n; i ++) cin >> a[i];
	for (int i = 1; i <= (n + 1) * 4; i ++) memset(tr[i].mn, 0x3f, sizeof(tr[i].mn));
	for (int i = 1; i <= n; i ++) {
		for (int j = 1; j <= n; j ++) {
			if (i == 1 && j == 1) {
				cout << 0 << ' ';
				upd(1, 1, 0 + w(1, 1));
				continue;
			}
			int x = qry(l1[i], r1[i], l2[j], r2[j]) + w(i, j);
			if (x > 1000000000) cout << "inf ";
			else cout << x << ' ', upd(i, j, x + w(i, j));
		}
		cout << '\n';
	}
	return 0;
}
```
