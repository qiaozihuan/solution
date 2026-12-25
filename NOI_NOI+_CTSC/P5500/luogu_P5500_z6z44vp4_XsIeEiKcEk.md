结论题。

注意到若 $p \in [l, r]$，反转 $[l, p]$ 和 $(p, r]$ 后，会由 $\{a_l, a_{l + 1}, \dots, a_p, \dots, a_r\} \to \{a_p, a_{p - 1}, \dots a_l, a_r, a_{r - 1}, \dots, a_{p + 1}\}$。\
由于只求 $[l, r]$ 的答案，考虑作对答案没有影响的反转 $[l, r]$ 操作，此时变成了 $\{a_{p + 1}, a_{p + 2}, \dots, a_r, a_l, a_{l + 1}, \dots, a_p\}$。\
可以发现，做一次 $p$ 的操作，相当于把 $[l, p]$ 移到了 $(p, r]$ 的后面，再求答案。\
我们又可以发现，一次操作相当于把 $[l, r]$ 看作一个环，并将它旋转一个角度，所以做一次操作和做 $114514$ 次操作是没有区别的，于是我们可以只看 $k = 0$ 还是 $k = 1$。

那么我们该如何求出答案呢？考虑使用线段树维护一个区间的最大答案、包含左端点的最大答案、包含右端点的最大答案、左端点的值、右端点的值、长度和懒标记。\
首先有答案为这个区间的最大答案，但是如果可以翻转，就有机会增加答案，切需要满足左端点和右端点的颜色一样，并且包含左端点的答案不是整个区间，然后取 $\max$ 就行了。

:::success[Code]{open}
```cpp
#include <iostream>
using namespace std;

constexpr int MAXN = 2e5 + 10;

struct SegmentTree {
    int sum, lsum, rsum, tag, len, lc, rc;
} tree[MAXN << 2];

int n, m, a[MAXN];

inline void add(SegmentTree &u, SegmentTree a, SegmentTree b) {
    u.sum = max(a.sum, b.sum);
    if (a.rc == b.lc) u.sum = max(u.sum, a.rsum + b.lsum);
    u.lsum = a.lsum;
    if (a.rc == b.lc && a.lsum == a.len) u.lsum += b.lsum;
    u.rsum = b.rsum;
    if (a.rc == b.lc && b.rsum == b.len) u.rsum += a.rsum;
    u.len = a.len + b.len, u.lc = a.lc, u.rc = b.rc;
}

#define ls u << 1
#define rs u << 1 | 1
#define mid (l + r >> 1)

inline void build(int u, int l, int r) {
    if (l == r) return tree[u].sum = tree[u].lsum = tree[u].rsum = tree[u].len = 1, tree[u].lc = tree[u].rc = a[l], void();
    build(ls, l, mid), build(rs, mid + 1, r), add(tree[u], tree[ls], tree[rs]);
}

inline void push_down(int u) {
    if (!tree[u].tag) return ;
    tree[ls].lc = tree[ls].rc = tree[rs].lc = tree[rs].rc = tree[ls].tag = tree[rs].tag = tree[u].tag, tree[ls].sum = tree[ls].lsum = tree[ls].rsum = tree[ls].len, tree[rs].sum = tree[rs].lsum = tree[rs].rsum = tree[rs].len, tree[u].tag = 0;
}

inline void modify(int u, int l, int r, int L, int R, int col) {
    if (L <= l && r <= R) return tree[u].lc = tree[u].rc = tree[u].tag = col, tree[u].lsum = tree[u].rsum = tree[u].sum = tree[u].len, void();
    push_down(u);
    if (L <= mid) modify(ls, l, mid, L, R, col);
    if (R > mid) modify(rs, mid + 1, r, L, R, col);
    add(tree[u], tree[ls], tree[rs]);
}

inline SegmentTree query(int u, int l, int r, int L, int R) {
    if (L <= l && r <= R) return tree[u];
    push_down(u);
    SegmentTree res;
    if (L <= mid && R > mid) return add(res, query(ls, l, mid, L, R), query(rs, mid + 1, r, L, R)), res;
    if (L <= mid) return query(ls, l, mid, L, R); return query(rs, mid + 1, r, L, R);
}

int main() {
    ios :: sync_with_stdio(0);
    cin.tie(0), cout.tie(0);
    cin >> n >> m;
    for (register int i = 1; i <= n; ++i) cin >> a[i];
    build(1, 1, n);

    while (m--) {
        char op;
        int l, r, k;
        cin >> op >> l >> r >> k;

        if (op == 'R') modify(1, 1, n, l, r, k);
        else {
            SegmentTree T = query(1, 1, n, l, r);
            int res = T.sum;
            if (k && T.lc == T.rc && T.lsum != T.len) res = max(res, T.lsum + T.rsum);
            cout << res << '\n';
        }
    }

    return 0;
}
```
:::
