善良的模拟赛搬题人把数据范围开到了 $10^6$ 卡掉了一众线段树。

其实这题蓝差不多了。

为方便处理，先将所有区间的右端点 $-1$。把所有区间按照右端点为第一关键字、左端点为第二关键字排序，将其端点坐标离散化下来，数轴会被分成一段一段的，设 $f_i$ 为考虑到从左往右第 $i$ 小段，且第 $i$ 段里放一个点的最小点数，$g_i$ 为对应的方案数。

考虑 $i$ 能从什么样的 $j$ 转移过来：若有区间被夹在 $j$ 和 $i$ 之间，那么它一定不合法，因此 $j$ 必须不小于**右端点 $\bm{<i}$ 的区间的最大左端点**，而转移的形式为最小值对应的方案数之和，可以直接用维护后缀和的树状数组做到 $\mathcal O(n\log n)$。

```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
constexpr int N = 5e5 + 5, M = 1.5e6 + 5, mod = 1e9 + 7, IO = 1 << 20; char buf[IO], *p1 = buf, *p2 = buf;
#define gc (p1 == p2 && (p2 = (p1 = buf) + fread(buf, 1, IO, stdin)), p1 == p2 ? EOF : *p1++)
int rd() { int x = 0; char c = 0; while (c < '0' || c > '9') c = gc; while (c >= '0' && c <= '9') x = x * 10 - '0' + c, c = gc; return x; }
int m, n, t, lim, b[M], mxl[N];
struct range { int l, r; } a[N];
inline bool cmp(range a, range b) { return a.r == b.r ? a.l < b.l : a.r < b.r; }
struct node { int mn, sum; } f[M], T[M];
inline node operator+(node a, node b) { int mn = min(a.mn, b.mn), sum = (mn == a.mn ? a.sum : 0) + (mn == b.mn ? b.sum : 0); return {mn, sum - (-(sum >= mod) & mod)}; }
void upd(int x, node v) { x++; while (x) T[x] = T[x] + v, x -= x & -x; }
node qry(int x) { x++; node v = {0x3f3f3f3f, 0}; while (x <= lim) v = v + T[x], x += x & -x; return v; }
void solve() {
	m = rd(), n = rd(), t = 0;
	for (int i = 1; i <= n; i++) a[i].l = rd(), a[i].r = rd() - 1, b[++t] = a[i].l, b[++t] = a[i].l - 1, b[++t] = a[i].r;
	sort(a + 1, a + 1 + n, cmp), sort(b + 1, b + 1 + t), t = unique(b + 1, b + 1 + t) - b - 1;
	lim = t + 1; for (int i = 1; i <= lim; i++) T[i] = {0x3f3f3f3f, 0}; upd(0, f[0] = {0, 1});
	for (int i = 1; i <= n; i++) mxl[i] = max(mxl[i - 1], a[i].l);
	for (int i = 1, j = 1; i <= t; i++) {
		while (j <= n && a[j].r < b[i]) j++;
		node p = qry(lower_bound(b, b + 1 + t, mxl[j - 1]) - b);
		f[i] = {p.mn + 1, int((ll)p.sum * (b[i] - b[i - 1]) % mod)}, upd(i, f[i]);
	}
	node p = qry(lower_bound(b, b + 1 + t, mxl[n]) - b);
	cout << p.mn << ' ' << p.sum << '\n';
}
int main() { int T = rd(); while (T--) solve(); }
```

笑点解析：这个树状数组完全是多余的，因为 $j$ 也是单调的，可以直接用单调队列做到 $\mathcal O(n)$，绷不住了。
