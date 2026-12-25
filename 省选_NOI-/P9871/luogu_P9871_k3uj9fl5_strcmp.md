来自同机房场切 T4 的 dalao 的做法Orz。

不妨考虑一个 1d/1d dp。

设 $f_i$ 为考虑前 $i$ 个位置的最高能量值。

考虑枚举上一次中止跑步的断点 $j$，则 $f_i \leftarrow \max\limits_{j = i - k + 1}^{i}\{f_{j - 1} + c(j + 1,\,i)\}$。

其中 $c(l,\,r)$ 代表在 $[l,\,r]$ 这个区间一直跑步能获得的能量值。

$c$ 的快速计算是容易的，可以考虑在每个 $x_i - y_i + 1$ 的位置标记一个 $v$ 的贡献，表示在这之前一直跑步到 $x_i$ 位置就能获得 $v$ 的能量值。那么对它做一个前缀和 $s_i$ 就容易 $\Theta(1)$ 算了。$c(l,\,r) = (l - 1) \times d - r \times d + s_r - s_{l - 1}$。

这种对一个区间内的 dp，不妨考虑线段树优化。

线段树下标 $j$ 维护 $f_{j - 1} + c(j + 1,\,i)$。

那么考虑之前的 $f$ 已经固定了，改变的是 $c$ 这一部分。

然后我们发现取值不同的 $c$ 只有 $\Theta(m)$ 个，而每次扩展类似于对 $f_{j - 1} + c(j + 1,\,i)$ 做一个区间加。

线段树直接做即可，时间复杂度 $\Theta(Tm \log m)$。

说句闲话，这题是真的卡常，线段树换成 zkw 树才在各大 OJ 上过掉民间数据。（最大点 1.3s，对于 zkw 树真的很卡）

```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long int ll;
const int maxn = 3e5 + 10;
ll d[maxn << 2], f[maxn], sum[maxn];
int c, t, n, m, k, M = 1; ll D;
inline void upd(int x) {
    ll tmp = max(d[x << 1], d[x << 1 | 1]);
    d[x << 1] -= tmp; d[x << 1 | 1] -= tmp;
    d[x] += tmp;
}
inline void mdf(int l, int r, ll k) {
    for (l = l + M - 1, r = r + M + 1; l ^ r ^ 1; l >>= 1, r >>= 1) {
        if (~l & 1) d[l ^ 1] += k;
        if (r & 1) d[r ^ 1] += k;
        upd(l >> 1), upd(r >> 1);
    }
    for (; l != 1; l >>= 1) upd(l >> 1);
}
inline ll qry(int l, int r) {
    ll la = 0, ra = 0; l += M, r += M;
    for (; (l ^ r) > 1; l >>= 1, r >>= 1) {
		la += d[l], ra += d[r];
		if (~l & 1) la = max(la, d[l ^ 1]);
		if (r & 1) ra = max(ra, d[r ^ 1]);
	}
	ll ans = max(la + d[l], ra + d[r]);
	while (l > 1) ans += d[l >>= 1];
    return ans;
}
struct Node { int x, y; ll v; }a[maxn];
int p = 0; int b[maxn];
inline int rvs(int x) { return lower_bound(b + 1, b + p + 1, x) - b; }
int main() {
    scanf("%d%d", &c, &t);
    while (t--) {
        memset(d, 0, sizeof(d));
        scanf("%d%d%d%lld", &n, &m, &k, &D); p = 0;
        for (int i = 1; i <= m; i++) {
            scanf("%d%d%lld", &a[i].x, &a[i].y, &a[i].v);
            b[++p] = a[i].x, b[++p] = a[i].x - a[i].y + 1, b[++p] = a[i].x - a[i].y;
        }
        b[++p] = 0; M = 1;
        while (M <= p + 1) M <<= 1;
        sort(b + 1, b + p + 1);
        p = unique(b + 1, b + p + 1) - b - 1;
        sort(a + 1, a + m + 1, [=](Node p1, Node p2){ return p1.x < p2.x; });
        for (int i = 1; i <= p + 1; i++) mdf(i, i, 1LL * b[i] * D), sum[i] = f[i] = 0;
        for (int i = 1, l = 1, r = 1; i <= p; i++) {
            f[i] = f[i - 1], sum[i] = sum[i - 1];
            if (l <= m && rvs(a[l].x) == i) {
                r = l;
                while (r < m && a[l].x == a[r + 1].x) ++r;
                for (int j = l; j <= r; j++) {
                    Node c = a[j]; int now = c.x - c.y + 1;
                    if (now < 1) continue;
                    mdf(rvs(now), p, -c.v);
                    sum[i] += c.v;
                }
                l = r + 1;
            }
            int now = rvs(b[i] - k); ll c = 1LL * b[i] * D;
            f[i] = max(f[i], -c + sum[i] + qry(now, i));
            mdf(i, i, f[i - 1]);
        }
        printf("%lld\n", f[p]);
    }
    return 0;
}
```
