维护区间最大值（答案）、区间取最大 / 最小值标记、区间加标记。

答案的合并、答案与标记的合并都是平凡的，不赘述。

考虑标记与标记合并，类似乘加线段树，钦定取最值标记优先级更高。

对于取最大值操作，将取最大 / 最小值标记分别 chkmax。加标记优先级低所以不用考虑。取最小值操作同理。

对于加操作，将标记和值分别加即可，也是平凡的。

时间复杂度 $O(q \log n)$。

```cpp
#include <iostream>

using namespace std;

typedef long long i64;

const i64 inf = 1e18;

int n, q;
int a[500005];

struct node {
    i64 val, add, mx, mn;
} d[2000005];
static inline void pushup(int p) { d[p].val = max(d[p << 1].val, d[p << 1 | 1].val); }
static inline void pushdown(int p);
static inline void pushmax(int p, i64 c) {
    d[p].val = max(d[p].val, c);
    d[p].mx = max(d[p].mx, c);
    d[p].mn = max(d[p].mn, c);
}
static inline void pushmin(int p, i64 c) {
    d[p].val = min(d[p].val, c);
    d[p].mx = min(d[p].mx, c);
    d[p].mn = min(d[p].mn, c);
}
static inline void pushadd(int p, i64 c) {
    d[p].val += c;
    d[p].add += c;
    if (d[p].mx != -inf)
        d[p].mx += c;
    if (d[p].mn != inf)
        d[p].mn += c;
}
static inline void pushdown(int p) {
    if (d[p].add) {
        pushadd(p << 1, d[p].add);
        pushadd(p << 1 | 1, d[p].add);
    }
    if (d[p].mx != -inf) {
        pushmax(p << 1, d[p].mx);
        pushmax(p << 1 | 1, d[p].mx);
    }
    if (d[p].mn != inf) {
        pushmin(p << 1, d[p].mn);
        pushmin(p << 1 | 1, d[p].mn);
    }
    d[p].add = 0;
    d[p].mx = -inf;
    d[p].mn = inf;
}
static inline void build(int s, int t, int p) {
    d[p].mx = -inf;
    d[p].mn = inf;
    if (s == t) {
        d[p].val = a[s];
        return;
    }
    int mid = (s + t) >> 1;
    build(s, mid, p << 1);
    build(mid + 1, t, p << 1 | 1);
    pushup(p);
}
static inline void add(int l, int r, int s, int t, int c, int p) {
    if (l <= s && r >= t) {
        pushadd(p, c);
        return;
    }
    int mid = (s + t) >> 1;
    pushdown(p);
    if (l <= mid)
        add(l, r, s, mid, c, p << 1);
    if (r > mid)
        add(l, r, mid + 1, t, c, p << 1 | 1);
    pushup(p);
}
static inline void max(int l, int r, int s, int t, int c, int p) {
    if (l <= s && r >= t) {
        pushmax(p, c);
        return;
    }
    int mid = (s + t) >> 1;
    pushdown(p);
    if (l <= mid)
        max(l, r, s, mid, c, p << 1);
    if (r > mid)
        max(l, r, mid + 1, t, c, p << 1 | 1);
    pushup(p);
}
static inline void min(int l, int r, int s, int t, int c, int p) {
    if (l <= s && r >= t) {
        pushmin(p, c);
        return;
    }
    int mid = (s + t) >> 1;
    pushdown(p);
    if (l <= mid)
        min(l, r, s, mid, c, p << 1);
    if (r > mid)
        min(l, r, mid + 1, t, c, p << 1 | 1);
    pushup(p);
}
static inline i64 query(int l, int r, int s, int t, int p) {
    if (l <= s && r >= t)
        return d[p].val;
    int mid = (s + t) >> 1;
    pushdown(p);
    if (l <= mid && r > mid)
        return max(query(l, r, s, mid, p << 1), query(l, r, mid + 1, t, p << 1 | 1));
    else if (l <= mid)
        return query(l, r, s, mid, p << 1);
    else if (r > mid)
        return query(l, r, mid + 1, t, p << 1 | 1);
    return -inf;
}

static inline void solve() {
    cin >> n >> q;
    for (int i = 1; i <= n; ++i)
        cin >> a[i];
    build(1, n, 1);
    while (q--) {
        int op, l, r;
        cin >> op >> l >> r;
        if (op == 1) {
            int x;
            cin >> x;
            add(l, r, 1, n, x, 1);
        } else if (op == 2) {
            int x;
            cin >> x;
            min(l, r, 1, n, x, 1);
        } else if (op == 3) {
            int x;
            cin >> x;
            max(l, r, 1, n, x, 1);
        } else
            cout << query(l, r, 1, n, 1) << '\n';
    }
}

signed main() {
    ios::sync_with_stdio(false);
    cin.tie(0);
    cout.tie(0);
    solve();
    cout.flush();
    return 0;
}
```
