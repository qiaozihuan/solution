不难想到确定直线斜率之后可以把节点投射到坐标轴上，原问题转化为序列上的最大子段和。

考虑不存在两直线平行的性质。我们将任意两点连线的斜率丢进来排序，从斜率为极大值开始（此时投影顺序等价于 $x$ 坐标顺序，$x$ 坐标相同按 $y$ 排序），维护所有点在 $y$ 轴上的投射序列，然后不断减小斜率。

每次越过一个值，相当于互换两个相邻点，这样的操作会有 $O(n^2)$ 次，数据结构维护子段和即可。

然后存在 三点共线/多直线斜率相等 也是一样的，要把斜率相等的直线一起算，然后就没了。

为了方便，不难发现我们实际上可以令直线 **不** 同时经过任意两个节点，所以就不需要考虑直线上恰好多个点的情况，因为我们总是能让斜率 $\pm\epsilon$ 使选择到的点集不变，并且这样可供选择还更多，肯定是更优的。

我写的线段树维护子段和，复杂度做到了 $O(n^2\lg n)$。注意斜率相同的交换操作要按一定顺序处理，不然交换完之后顺序可能会乱掉。

```c++
#include <iostream>
#include <algorithm>
#include <vector>
using namespace std;

const int MAXN = 2005;
#define int long long

struct frac { int x, y; };
bool operator < (frac a, frac b) { return a.x * b.y < a.y * b.x; }
bool operator == (frac a, frac b) { return a.x * b.y == a.y * b.x; }

struct dot { int x, y, w; } a[MAXN];
frac slp(int u, int v) { return {a[u].y - a[v].y, a[u].x - a[v].x}; }
frac slp(pair<int, int> pii) { return slp(pii.first, pii.second); }
int n, ans, idx[MAXN]; vector<pair<int, int> > swp;

struct nd { int lc, rc, mc, sm; } sgt[MAXN << 2];
#define ls(x) ((x) << 1)
#define rs(x) (ls(x) | 1)
#define ave(l, r) (((l) + (r)) >> 1)
nd merge(nd x, nd y) { return {
	max(x.lc, x.sm + y.lc),
	max(x.rc + y.sm, y.rc),
	max(max(x.mc, y.mc), x.rc + y.lc),
	x.sm + y.sm
}; }
void wleaf(int v, int x) {
	sgt[x] = {max(v, 0ll), max(v, 0ll), max(v, 0ll), v};
} void pushup(int x) {
	sgt[x] = merge(sgt[ls(x)], sgt[rs(x)]);
} void build(int nl = 1, int nr = n, int x = 1) {
	if (nl == nr) return wleaf(a[nl].w, x);
	int mid = ave(nl, nr);
	build(nl, mid, ls(x));
	build(mid + 1, nr, rs(x));
	pushup(x);
} int qry() { return sgt[1].mc; }
void mdf(int p, int v, int nl = 1, int nr = n, int x = 1) {
	if (nr < p || p < nl) return;
	if (nl == nr) return wleaf(v, x);
	int mid = ave(nl, nr);
	mdf(p, v, nl, mid, ls(x));
	mdf(p, v, mid + 1, nr, rs(x));
	pushup(x);
}

void swape(int x, int y) {
	swap(idx[x], idx[y]);
	mdf(idx[x], a[x].w);
	mdf(idx[y], a[y].w);
}

signed main() {
	ios :: sync_with_stdio(0);
	cin.tie(0); cout.tie(0);
	cin >> n;
	for (int i = 1; i <= n; i ++)
		cin >> a[i].x >> a[i].y >> a[i].w;
	sort(a + 1, a + 1 + n, [] (dot x, dot y) {
		return x.x == y.x ? x.y > y.y : x.x < y.x;
	}); for (int i = 1; i <= n; i ++)
		for (int j = i + 1; j <= n; j ++)
			swp.push_back({i, j});
	for (int i = 1; i <= n; i ++) idx[i] = i;
	build(); ans = qry();
	sort(swp.begin(), swp.end(), [] (auto l1, auto l2) {
		return slp(l1) < slp(l2);
	}); for (size_t l = 0, r = 0; l < swp.size(); ) {
		while (r < swp.size() && slp(swp[l]) == slp(swp[r])) r ++;
		sort(swp.begin() + l, swp.begin() + r, [] (auto l1, auto l2) {
			int p1n = idx[l1.first], p1x = idx[l1.second];
			int p2n = idx[l2.first], p2x = idx[l2.second];
			if (p1n > p1x) swap(p1n, p1x);
			if (p2n > p1x) swap(p2n, p2x);
			return p1n == p2n ? p1x < p2x : p1n < p2n;
		}); while (l < r) swape(swp[l].first, swp[l].second), l ++;
		ans = max(ans, qry());
	} cout << ans; return 0;
}
```
