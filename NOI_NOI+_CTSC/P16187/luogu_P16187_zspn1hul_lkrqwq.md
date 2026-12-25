一个很丑陋的做法。

先来推一下条件，$\text{ans}(i, j) \oplus (2^W - 1) \le 2^{d + 1} - 1$ 等价于 $(2^W - 1) - \text{ans}(i, j) \le 2^{d + 1} - 1$，即 $\text{ans}(i, j) \ge (2^W - 1) - (2^{d + 1} - 1)$，这意味着 $\text{ans}(i, j)$ 的前 $W - d - 1$ 个高位一定要是 $1$。

将询问按照 $b = W - d - 1$ 分组，然后令 $c_i = \lfloor \frac{a_i}{2^{d + 1}} \rfloor$，那 $c_i \oplus (2^b - 1)$ 可以和 $c_i$ 构成  $2^b - 1$，从而满足题目的要求。固定右端点做扫描线，我们维护若干二元组 $(x, y)$ 表示 $(c_i, c_i \oplus 2^b)$ 这对数最后一次分别出现的位置。先钦定 $x < y$，那么我们能选择的区间有两种情况：要么包含这对数，要么就不包含，所以当你选了 $[x + 1, y]$ 之间的 $l$，Alice  就可以把那个不成对的数选走，导致 $ans(l, r)$ 不满足条件。这启发我们用线段树维护每个 $L$ 被多少个这样的区间所覆盖，记作 $v$，同时再维护每个 $l$ 有多少个满足条件的 $r$ 可以选，记作 $w$。做扫描线的时候，我们先把 $r - 1$ 前的区间删掉，更新位置并加入 $r$ 的区间。但是问题来了，我们如何所有满足 $v_l = 0$ 的 $w_l$ 加上 $1$？很简单，我们维护最小值标记和最小值的出现次数，只有当根的最小值为 $0$ 且任意节点的儿子的最小值等于父亲最小值时，再下放标记就行了。

总时间复杂度 $O(W(n + q)\log n)$。

```cpp
/*
 * author: LostKeyToReach
 * created time: 2026-04-05 15:53:07
 */
#include <bits/stdc++.h>
#define int long long
#define id(l, r) ((l + r) | ((l) != (r)))
#define ls id(l, mid)
#define rs id(mid + 1, r)
#define vi std::vector<int>
#define eb emplace_back
using ll = long long;
using pii = std::pair<int, int>;
#define all(x) (x).begin(),(x).end()
#define sz(x) ((int)(x).size())
#define chkmax(x, y) x = std::max(x, y)
#define chkmin(x, y) x = std::min(x, y)
int fio = (std::cin.tie(0)->sync_with_stdio(0), 0);
constexpr int N = 1e5 + 5;
int n, q, w, a[N], ans[N], id[N], tot, par[N];
pii lst[N];
std::vector<int> g[N];
struct Node {
    int l, r, d, id;
} qry[N];
struct Info {
    int mn, cnt, add, mm, sum;
}; 
struct Segtree {
    int n;
    std::vector<Info> c; 
    Segtree(int n = 1) : n(n), c(n * 2 + 2) {}
    void build(int x, int l, int r) {
        c[x].cnt = r - l + 1;
        c[x].mn = 1, c[x].sum = c[x].add = c[x].mm = 0;
        if (l == r) return ;
        int mid = (l + r) >> 1;
        build(ls, l, mid), build(rs, mid + 1, r);
    }
    void applyadd(int x, int v) {
        c[x].mn += v, c[x].add += v;
    }
    void applymin(int x, int v) {
        c[x].sum += v * c[x].cnt;
        c[x].mm += v;
    }
    void pushdown(int x, int l, int r) {
        int mid = (l + r) >> 1;
        applyadd(ls, c[x].add), applyadd(rs, c[x].add);
        c[x].add = 0;
        if (c[ls].mn == c[x].mn) applymin(ls, c[x].mm);
        if (c[rs].mn == c[x].mn) applymin(rs, c[x].mm);
        c[x].mm = 0;
    }
    void pushup(int x, int l, int r) {
        int mid = (l + r) >> 1;
        c[x].mn = std::min(c[ls].mn, c[rs].mn);
        c[x].sum = c[ls].sum + c[rs].sum;
        c[x].cnt = 0;
        if (c[x].mn == c[ls].mn) c[x].cnt += c[ls].cnt;
        if (c[x].mn == c[rs].mn) c[x].cnt += c[rs].cnt;
    }
    void modify(int x, int l, int r, int ql, int qr, int v) {
        if (ql > r || qr < l) return ;
        if (ql <= l && r <= qr) return applyadd(x, v);
        int mid = (l + r) >> 1;
        pushdown(x, l, r);
        modify(ls, l, mid, ql, qr, v);
        modify(rs, mid + 1, r, ql, qr, v);
        pushup(x, l, r);
    }
    int query(int x, int l, int r, int ql, int qr) {
        if (ql > r || qr < l) return 0;
        if (ql <= l && r <= qr) return c[x].sum;
        pushdown(x, l, r);
        int mid = (l + r) >> 1;
        return query(ls, l, mid, ql, qr) + query(rs, mid + 1, r, ql, qr);
    }
} sgt;
int32_t main() {
    std::cin >> n >> q >> w;
    for (int i = 1; i <= n; ++i)
        std::cin >> a[i];
    for (int i = 1; i <= q; ++i) {
        std::cin >> qry[i].l >> qry[i].r >> qry[i].d;
        qry[i].id = i;
        if (qry[i].d + 1 == w) {
            ans[i] = (qry[i].r - qry[i].l + 1) * (qry[i].r - qry[i].l + 2) / 2;
        } else {
            g[w - qry[i].d - 1].eb(i);
        }
    }
    for (int i = 1; i <= w; ++i) {
        std::sort(all(g[i]), [&](auto&x, auto&y) {
            return qry[x].r < qry[y].r;
        });
        // (x, x ^ (2^b - 1))
        tot = 0;
        std::map<int, int> mp;
        for (int j = 1; j <= n; ++j)
            id[j] = 0;
        for (int j = 1; j <= n; ++j) {
            int x = a[j] >> (w - i), y = x ^ ((1ll << i) - 1);
            int z = std::min(x, y);
            if (!mp[z]) mp[z] = ++tot;
            id[j] = mp[z], par[j] = x != z; 
        }
        for (int j = 1; j <= tot; ++j)
            lst[j] = {0, 0};
        Segtree sgt(n); sgt.build(1, 1, n);
        for (int r = 1, j = 0; r <= n; ++r) {
            auto [x, y] = lst[id[r]];
            if (x > y) std::swap(x, y);
            sgt.modify(1, 1, n, x + 1, y, -1);
            if (par[r] == 0) lst[id[r]].first = r;
            else lst[id[r]].second = r;
            auto [x1, y1] = lst[id[r]];
            if (x1 > y1) std::swap(x1, y1);
            sgt.modify(1, 1, n, x1 + 1, y1, 1);
            sgt.modify(1, 1, n, r, r, -1);
            if (!sgt.c[1].mn) sgt.applymin(1, 1);
            while (j < sz(g[i]) && qry[g[i][j]].r == r) {
                ans[qry[g[i][j]].id] = sgt.query(1, 1, n, qry[g[i][j]].l, qry[g[i][j]].r);
                ++j;            }
        }
    }
    for (int i = 1; i <= q; ++i)
        std::cout << ans[i] << "\n";
}
```
