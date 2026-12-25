# sol

不难发现，这是一个矩形求交问题。

我们可以对矩形求交问题进行一个简单的转换 —— 假设有矩形 $A$ 和 $B$，将它们横向或纵向压扁，如果横纵压扁后得到的区间都分别有交集，那么这个两个矩形就是有交的。如果你不是很理解，那么请看下图：

![](https://cdn.luogu.com.cn/upload/image_hosting/049p08tn.png)

我们将它们横或纵压扁：

![](https://cdn.luogu.com.cn/upload/image_hosting/n7xp1hz9.png)

![](https://cdn.luogu.com.cn/upload/image_hosting/5cn3nnu2.png)

~~图有点丑，请见谅。~~

可以发现，如果这两个矩形有交集，那么它们压扁厚度区间也一定是有交集的。

那么，记每个矩形的左下、右上节点为 $(xl_i,yl_i)$ 和 $(xr_i, yr_i)$，那么，对于每一个矩形 $j$，如果它会被 $i$ 覆盖，那么需要满足：

1. $j < i$。
2. $xl_j \le xr_i, xr_j \ge xl_i$。
3. $yl_j \le yr_i, yr_j \ge yl_i$。

为了快速处理出答案，我们准备采用 CDQ 分治来解决这个问题。首先，按矩形出现的时间从大到小排序，然后，对于左半边，按 $xl$ 排序，对于右边，则按 $xr$ 排序。那么就可以先处理掉 $xr_j \ge xl_i$ 这个条件。对于整个条件 $3$ 呢？我们想到，可以将坐标离散后利用线段树，区间修改，区间查询完成（对区间加 $1$ 代表这个区间被算上，如果该区间和不为 $0$，则被覆盖）。可是，$xl_j \le xr_i$ 怎么办？貌似，我们的线段树可以在多存一些东西，只存 $1$ 太亏啦！我们发现，因为要满足 $xl_j \le xr_i$，那么 $xr_i$ 自然是越大越好，所以我们的线段树可以存最大值！那么最后只需要判断 $[yl_j,yr_j]$ 这一段是否有大于 $xl_j$ 的值即可，用 $ans$ 数组存下来，最后输出即可。

对于每次清空，可以写一个清空懒标记 $cl$，不断下传并清空即可。

:::success[Code]
```
#include <bits/stdc++.h>
using namespace std;
#define int long long
#define rep(i, s, t) for (int i = s; i <= t; i++)
#define pre(i, s, t) for (int i = s; i >= t; i--)
#define all(x) begin(x), end(x)
#define pb push_back
#define mid (((l) + (r)) >> 1)
#define gid(x, y) (lower_bound(all(x), y) - begin(x) + 1)
#define ls u << 1
#define rs u << 1 | 1
const int N = 2e5 + 2;
int n, ans[N], len;
vector<int> vx, vy;
struct seg { int v, mx, cl; } t[N << 3];
struct node { int p, xl, xr, yl, yr; } q[N];
bool cmp(node &x, node &y) { return x.p > y.p; }
bool cmp1(node &x, node &y) { return x.xl < y.xl; }
bool cmp2(node &x, node &y) { return x.xr < y.xr; }
void pushup(int u) { t[u].v = max(t[ls].v, t[rs].v); }
void addtag(int u, int v) { t[u].mx = max(t[u].mx, v), t[u].v = max(t[u].v, v); }
void pushdown(int u) {
	if (t[u].cl) t[ls] = t[rs] = {0, 0, 1}, t[u].cl = 0;
	addtag(ls, t[u].mx), addtag(rs, t[u].mx), t[u].mx = 0;
}
void modify(int u, int l, int r, int ql, int qr, int v) {
	if (l > qr || r < ql) return;
	if (ql <= l && r <= qr) return addtag(u, v);
	pushdown(u);
	modify(ls, l, mid, ql, qr, v), modify(rs, mid + 1, r, ql, qr, v);
	pushup(u);
}
int query(int u, int l, int r, int ql, int qr) {
	if (l > qr || r < ql) return 0;
	if (ql <= l && r <= qr) return t[u].v;
	pushdown(u);
	return max(query(ls, l, mid, ql, qr), query(rs, mid + 1, r, ql, qr));
}
void CDQ(int l, int r) {
	if (l >= r) return;
	CDQ(l, mid), CDQ(mid + 1, r);
	sort(q + l, q + mid + 1, cmp1);
	sort(q + mid + 1, q + r + 1, cmp2);
	int i = l, j = mid + 1;
	while (j <= r) {
		while (i <= mid && q[i].xl <= q[j].xr)
			modify(1, 1, len, q[i].yl, q[i].yr, q[i].xr), i++;
		ans[q[j].p] |= (query(1, 1, len, q[j].yl, q[j].yr) >= q[j].xl), j++;
	}
	t[1] = {0, 0, 1}, pushdown(1);
}
signed main() {
	ios::sync_with_stdio(0);
	cin.tie(0), cout.tie(0);
	cin >> n;
	rep(i, 1, n) {
		int x, y, a, b; cin >> x >> y >> a >> b;
		q[i] = {i, x, x + a - 1, y, y + b - 1};
		vx.pb(x), vx.pb(x + a - 1), vy.pb(y), vy.pb(y + b - 1);
	}
	sort(all(vx)), vx.erase(unique(all(vx)), end(vx));
	sort(all(vy)), vy.erase(unique(all(vy)), end(vy));
	rep(i, 1, n) 
		q[i].xl = gid(vx, q[i].xl), q[i].xr = gid(vx, q[i].xr),
		q[i].yl = gid(vy, q[i].yl), q[i].yr = gid(vy, q[i].yr);
	sort(q + 1, q + n + 1, cmp), len = vy.size(), CDQ(1, n);
	rep(i, 1, n) cout << (ans[i] ? "NE" : "DA") << '\n';
	return 0;
}
```
:::
