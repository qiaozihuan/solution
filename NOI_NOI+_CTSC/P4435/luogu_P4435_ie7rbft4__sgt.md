考虑线段树，每个节点维护 $\gcd > 1$ 的区间数量 $cnt$。对于区间 $[l,r]$，其 $cnt$ 等于左区间与右区间的 $cnt$ 之和，加上跨过中点 $mid$ 的方案数。于是维护每个节点的前缀 gcd 和后缀 gcd，跨过中点的方案数就是 $\sum_{i=l}^{mid}\sum_{j=mid+1}^{r} [\gcd(\gcd(a_{i\dots mid}),\gcd(a_{mid+1\dots j}))>1]$。

考虑如何合并左右区间。合并前缀/后缀 gcd 是容易的，这里不多赘述。下面提供一种快速计算跨过中点的方案数的方法。我们发现，固定右端点 $r$，对于左端点 $l_1<l_2$，总是有 $\gcd(a_{l_2\dots r}) = k\gcd(a_{l_1\dots r})$，其中 $k$ 是正整数。又因为 $\gcd(a,b)>1 \Rightarrow \gcd(ka,b)>1$，所以对于 $i_1<i_2$，只要 $\gcd(a_{i_1\dots mid})$ 不和 $\gcd(a_{mid+1\dots j})$ 互质，$\gcd(a_{i_2\dots mid})$，也就是 $k\gcd(a_{i_1\dots mid})$，同样不和 $\gcd(a_{mid+1\dots j})$ 互质。利用这个性质，我们分别在左区间和右区间维护两个指针 $i,j$，$i$ 从左往右遍历左区间，$j$ 指向最后一个满足 $\gcd(\gcd(a_{i\dots mid}),\gcd(a_{mid+1\dots j}))>1$ 的位置。由性质可知，当 $i$ 向右移动时，原来的 $j$ 依旧满足 $\gcd(\gcd(a_{i\dots mid}),\gcd(a_{mid+1\dots j}))>1$，所以 $j$ 是只增不减的。因此，指针总共移动 $O(n)$ 次，相应地需要求 $O(n)$ 次 gcd，故合并的时间复杂度为 $O(n\log C)$。

考虑进一步优化。注意到在扩展前缀/后缀时，gcd 要么不变，要么至少减半。因此前缀/后缀 gcd 是单调不增的，而且只有至多 $\log C$ 个取值。我们把 gcd 相同的位置合并，得到 $O(\log C)$ 个段，线段树上的每个节点只需要维护这些段，就可以表示前缀 gcd 和后缀 gcd。

沿用原来的方法来合并左右区间，不过考虑段而不是点。由 gcd 每次减半的性质可知，合并需要至多 $\log C+\log C-1+\log C-2+\dots+1=O(\log^2 C)$ 次操作。故合并的时间复杂度为 $O(\log^2 C)$。

总时间复杂度 $O(q\log n\log^2 C)$。

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;
#define int ll
#define rep(i, a, b) for (int i = (int)(a); i <= (int)(b); ++i)
#define per(i, a, b) for (int i = (int)(a); i >= (int)(b); --i)
template<typename T> inline void chkmin(T& x, const T& y) { if (y < x) x = y; }
template<typename T> inline void chkmax(T& x, const T& y) { if (x < y) x = y; }

constexpr int N = 1e5 + 5;

int n, q, a[N];
struct S { int val, len; };
struct Node {
    vector<S> pre, suf;
    int cnt;
} t[N << 2];

inline Node getnode(int x) {
    return {
        {{x, 1}},
        {{x, 1}},
        x != 1
    };
}

inline vector<S> operator+(vector<S> a, const vector<S>& b) {
    for (const auto& [val, len] : b) {
        int x = gcd(a.back().val, val);
        if (x == a.back().val)
            a.back().len += len;
        else
            a.emplace_back(x, len);
    }
    return a;
}

inline int calc(const vector<S>& a, const vector<S>& b) {
    auto j = b.begin();
    int k = 0, res = 0;
    for (auto i = a.rbegin(); i != a.rend(); ++i) {
        for (; j != b.end() && gcd(i->val, j->val) > 1; ++j) k += j->len;
        res += i->len * k;
    }
    return res;
}

inline Node operator+(const Node& a, const Node& b) {
    return {
        a.pre + b.pre,
        b.suf + a.suf,
        a.cnt + b.cnt + calc(a.suf, b.pre)
    };
};

inline void pushup(int u) {
    t[u] = t[u << 1] + t[u << 1 | 1];
}

void build(int u, int l, int r) {
    if (l == r) {
        t[u] = getnode(a[l]);
        return;
    }
    int mid = (l + r) >> 1;
    build(u << 1, l, mid);
    build(u << 1 | 1, mid + 1, r);
    pushup(u);
}

void update(int u, int l, int r, int pos, int val) {
    if (l == r) {
        t[u] = getnode(val);
        return;
    }
    int mid = (l + r) >> 1;
    if (pos <= mid)
        update(u << 1, l, mid, pos, val);
    else
        update(u << 1 | 1, mid + 1, r, pos, val);
    pushup(u);
}

Node query(int u, int l, int r, int ql, int qr) {
    if (ql <= l && r <= qr) return t[u];
    int mid = (l + r) >> 1;
    if (qr <= mid) return query(u << 1, l, mid, ql, qr);
    if (ql > mid) return query(u << 1 | 1, mid + 1, r, ql, qr);
    return query(u << 1, l, mid, ql, qr) + query(u << 1 | 1, mid + 1, r, ql, qr);
}

signed main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    cin >> n >> q;
    rep(i, 1, n) cin >> a[i];
    build(1, 1, n);
    rep(i, 1, q) {
        int op, x, y;
        cin >> op >> x >> y;
        if (op == 1)
            update(1, 1, n, x, y);
        else
            cout << query(1, 1, n, x, y).cnt << '\n';
    }
    return 0;
}
```
