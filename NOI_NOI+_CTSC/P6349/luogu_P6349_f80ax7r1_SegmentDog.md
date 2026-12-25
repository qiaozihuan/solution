如果定义 $01$ 序列 $b$ 中 $b_i=[[l_i,r_i]\cap[A,B]\not=\varnothing]$，则所求即为全局最长 $1$ 连续段长度。

如果只考虑有一个端点在 $[A,B]$ 之间的区间，需要维护把一位变为 $1$ 时，可以对每个 $1$ 连续段的左右端点维护另一个端点的位置，这样这个操作显然就可以 $\mathcal O(1)$ 完成。

于是可以想到对 $[A,B]$ 使用回滚莫队。但是下面还有两个问题。

第一个问题是从 $[A,B]$ 扩展到 $[A-1,B]$ 或 $[A,B+1]$ 时，左右端点在 $A-1$ 或 $B+1$ 的不只有一个点，如果使用均摊莫队在这道题又显得很复杂。这个问题可以通过合理的离散化来解决：我们把 $l,r,A,B$ 放在一起离散化，把相同的值映射到不同的值。为了维持区间的相较性，需要让相等的 $l,r,A,B$ 中 $A$ 映射到最左边，$B$ 映射到最右边，$l,r$ 任意映射到中间。因为只会涉及到 $[A,B]$ 和 $[l,r]$ 之间的相交性，所以这种离散化是合法的。

第二个问题是讨论不到没有端点在 $[A,B]$ 之间，但是包含 $[A,B]$ 的区间 $[l,r]$。下称之为 $[l,r]$ 完全包含 $[A,B]$。设询问 $[l,r]$ 的左端点 $l$ 在块 $B=[B_l,B_r]$ 内，分两种情况讨论
- 第一种情况是 $r\ge B_r$ 的询问，这部分区间必定包含 $B_r$，而完全包含 $[A,B]$ 的区间 $[l,r]$ 必然包含 $B_r$。也就是说，讨论不到的区间包含于 包含 $B_r$ 的区间，而 包含 $B_r$ 的区间 又必然与这部分区间有交。于是提前把所有包含 $B_r$ 这个位置的区间都置为 $1$，这样就可以提前覆盖所有讨论不到的区间，并且不会计算到不合法的。
- 第二种情况是 $r<B_r$ 的询问。那么先把 $l\le B_l,r\ge B_r$ 的区间都置为 $1$，这些区间肯定完全包含哪些询问。然后对于每个询问，直接暴力枚举左右端点都在这个块内的区间，判断合不合法。因为我们已经保证区间左右端点互不相同，所有每个块至多有块长个这样的区间，暴力枚举复杂度是正确的。

综上，可以在 $\mathcal O(n\sqrt m)$ 的复杂度内解决问题。

:::success[代码]
```cpp
#include <algorithm>
#include <cmath>
#include <fstream>
#include <iostream>
#include <stack>
#include <vector>

using namespace std;

constexpr int N = 5e4, M = 2e5, K = N * 2 + M * 2;
constexpr int XN = N + 10, XM = M + 10, XK = K + 10;
int n, m, xl, ans[XM];
struct Val { int l, r; } a[XN];
struct Query { int l, r, id; } q[XM];

struct {
    int b[XK], len, cnt[XK], cl[XK];

    void work() {
        for (int i = 1; i <= n; i++)
            b[++len] = a[i].l, b[++len] = a[i].r;
        for (int i = 1; i <= m; i++)
            b[++len] = q[i].l, b[++len] = q[i].r;
        sort(b + 1, b + len + 1), len = unique(b + 1, b + len + 1) - b - 1;
        for (int i = 1; i <= n; i++)
            cnt[a[i].l = lower_bound(b + 1, b + len + 1, a[i].l) - b]++,
            cnt[a[i].r = lower_bound(b + 1, b + len + 1, a[i].r) - b]++;
        for (int i = 1; i <= m; i++)
            cnt[q[i].l = lower_bound(b + 1, b + len + 1, q[i].l) - b]++,
            cnt[q[i].r = lower_bound(b + 1, b + len + 1, q[i].r) - b]++;
        for (int i = 1; i <= len; i++)
            cl[i] = cl[i - 1] + cnt[i - 1];
        for (int i = 1; i <= m; i++)
            q[i].l = ++cl[q[i].l];
        for (int i = 1; i <= n; i++)
            a[i].l = ++cl[a[i].l], a[i].r = ++cl[a[i].r];
        for (int i = 1; i <= m; i++)
            q[i].r = ++cl[q[i].r];
    }
} uni;

struct {
    struct Op { int p, c; };
    int e[XN], el[XN], er[XN], cur;
    stack<Op> s[2];

    void move(int p, int id) {
        if (!p || e[p]) return;
        s[id].push(Op{p, cur});
        el[p] = e[p - 1] ? el[p - 1] : p;
        er[p] = e[p + 1] ? er[p + 1] : p;
        e[p] = 1, er[el[p]] = er[p], el[er[p]] = el[p];
        cur = max(cur, er[p] - el[p] + 1);
    }

    void draw(int id) {
        while (!s[id].empty()) {
            auto [p, c] = s[id].top(); s[id].pop();
            e[p] = 0, cur = c;
            int tl = el[p], tr = er[p];
            er[tl] = p - 1, el[tr] = p + 1;
        }
    }
} ds;

struct {
    #define BEL(__X__) (((__X__) - 1) / len + 1)
    #define BKL(__X__) (((__X__) - 1) * len + 1)
    #define BKR(__X__) (min((__X__) * len, xl))

    int len, f[XK];
    vector<int> v[XK];

    void work() {
        len = max(int(xl / sqrt(m)), 1);
        for (int i = 1; i <= n; i++)
            v[BEL(a[i].l)].push_back(i), v[BEL(a[i].r)].push_back(i);
        for (int i = 1; i <= n; i++)
            f[a[i].l] = f[a[i].r] = i;
        sort(q + 1, q + m + 1, [&](const Query& i, const Query& j) {
            return BEL(i.l) == BEL(j.l) ? i.r < j.r : i.l < j.l;
        });
        for (int l = 1, r; l <= m; l = r + 1) {
            int bel = BEL(q[l].l), bkl = BKL(bel), bkr = BKR(bel);
            for (r = l; r < m && q[r + 1].l <= bkr; r++);
            int i = l;
            for (int j = 1; j <= n; j++)
                if (a[j].l < bkl && a[j].r > bkr)
                    ds.move(j, 0);
            for (; i <= r && q[i].r < bkr; i++) {
                for (int j : v[bel])
                    if (max(q[i].l, a[j].l) <= min(q[i].r, a[j].r))
                        ds.move(j, 1);
                ans[q[i].id] = ds.cur, ds.draw(1);
            }
            ds.draw(0);
            for (int j = 1; j <= n; j++)
                if (a[j].l <= bkr && bkr <= a[j].r)
                    ds.move(j, 0);
            for (int j = bkr - 1; i <= r; i++) {
                while (j < q[i].r) ++j, ds.move(f[j], 0);
                for (int k = bkr - 1; k >= q[i].l; k--)
                    ds.move(f[k], 1);
                ans[q[i].id] = ds.cur, ds.draw(1);
            }
            ds.draw(0);
        }
    }
} md;

int main() {
    ios::sync_with_stdio(false);
    cin >> n >> m, xl = (n + m) * 2;
    for (int i = 1; i <= n; i++) cin >> a[i].l >> a[i].r;
    for (int i = 1; i <= m; i++) cin >> q[i].l >> q[i].r, q[i].id = i;
    uni.work(), md.work();
    for (int i = 1; i <= m; i++)
        cout << ans[i] << endl;
    return 0;
}
```
:::
