将所有线段按照左端点升序排序，左端点相同则右端点升序排序，这样可以方便处理包含等关系。

记 dp 的状态 $f_i$ 表示必选第 $i$ 条线段且**所选线段的右端点均** $\le r_i$ 的最大权值和，则朴素的转移如下：

+ 若 $i,j$ 颜色不同，则必须相离，$f_i = \max_{r_j < l_i}\{f_j\} + w_i$。
+ 若颜色相同，则可以相交或是相离（不包括包含），$f_i = \max_{r_j \le r_i} \{f_j\} + w_i$。
+ 若颜色相同，且是包含关系，由于之前的排序方式，必然是 $j$ 包含 $i$，则 $j$ 可以再直接选择 $i$，即 $f_j$ 加上 $w_i$，而 $i$ 不能从 $j$ 转移而来（因为之前的状态定义）。

很明显可以考虑线段树优化，把 $f_i$ 挂在 $r_i$ 上，由于颜色过多，但是总的是很少的，因此可以考虑动态开点。剩下具体的可以看代码。

::::success[代码]{open}
```cpp
#include <bits/stdc++.h>

using namespace std;

const int N = 1e5 + 10;
int n, a[N], b[N], lh[N * 2], l[N], r[N], c[N], w[N], f[N], ans;
vector<int> v[N * 2];
#define mid (l + r >> 1)
int rt0[N], tot;
struct node {
	int mx, tag, lc, rc;
} d[N * 40];
void push_down(int rt) {
	if (!d[rt].tag) return ;
	if (!d[rt].lc) d[rt].lc = ++tot;
	if (!d[rt].rc) d[rt].rc = ++tot;
	d[d[rt].lc].mx += d[rt].tag, d[d[rt].lc].tag += d[rt].tag;
	d[d[rt].rc].mx += d[rt].tag, d[d[rt].rc].tag += d[rt].tag;
	d[rt].tag = 0;
}
void update(int &rt, int l, int r, int x, int y, int z) {
	if (y < l || x > r) return ;
	if (!rt) rt = ++tot;
	if (x <= l && r <= y) {
		d[rt].mx += z, d[rt].tag += z;
		return ;
	}
	push_down(rt);
	update(d[rt].lc, l, mid, x, y, z), update(d[rt].rc, mid + 1, r, x, y, z);
	d[rt].mx = max(d[d[rt].lc].mx, d[d[rt].rc].mx);
}
void update(int &rt, int l, int r, int x, int y) {
	if (!rt) rt = ++tot;
	if (l == r) {
		d[rt].mx = max(d[rt].mx, y);
		return ;
	}
	push_down(rt);
	if (x <= mid) update(d[rt].lc, l, mid, x, y);
	else update(d[rt].rc, mid + 1, r, x, y);
	d[rt].mx = max(d[d[rt].lc].mx, d[d[rt].rc].mx);
}
int query(int &rt, int l, int r, int x, int y) {
	if (y < l || x > r || !rt) return 0;
	if (x <= l && r <= y) return d[rt].mx;
	push_down(rt);
	return max(query(d[rt].lc, l, mid, x, y), query(d[rt].rc, mid + 1, r, x, y));
}
#undef mid
int main() {
	freopen("segment.in", "r", stdin);
	freopen("segment.out", "w", stdout);
	ios::sync_with_stdio(false);
	cin.tie(nullptr); cout.tie(nullptr);

	cin >> n;
	for (int i = 1;i <= n;i++) cin >> l[i] >> r[i] >> c[i] >> w[i], a[i] = i, b[i] = c[i], lh[i] = l[i], lh[i + n] = r[i];
	sort(a + 1, a + 1 + n, [](const int &x, const int &y) { return l[x] == l[y] ? r[x] < r[y] : l[x] < l[y]; });
	sort(b + 1, b + 1 + n), sort(lh + 1, lh + 1 + 2 * n);
	int p1 = unique(b + 1, b + 1 + n) - b - 1, p2 = unique(lh + 1, lh + 1 + 2 * n) - lh - 1;
	for (int i = 1;i <= p1;i++) rt0[i] = i;
	tot = p1;
	for (int i = 1;i <= n;i++)
		c[i] = lower_bound(b + 1, b + 1 + p1, c[i]) - b, 
		l[i] = lower_bound(lh + 1, lh + 1 + p2, l[i]) - lh, r[i] = lower_bound(lh + 1, lh + 1 + p2, r[i]) - lh, 
		v[r[i]].emplace_back(c[i]);
	for (int i = 1, j = 1, mx = 0;i <= n;i++) {
		int x = a[i];
		while (j < l[x]) { // 把所有的相离的线段都放进来（颜色相同也没有关系）
			for (auto k : v[j]) mx = max(mx, query(rt0[k], 0, p2, 0, l[x] - 1));
			j++;
		}
		f[x] = max(mx, query(rt0[c[x]], 0, p2, 0, r[x])) + w[x];
		update(rt0[c[x]], 0, p2, r[x] + 1, p2, w[x]);
		update(rt0[c[x]], 0, p2, r[x], f[x]);
		ans = max(ans, d[rt0[c[x]]].mx);
	}
	cout << ans << "\n";
	return 0;
}
```
::::
