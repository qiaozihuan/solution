相邻房屋间的距离，比房屋坐标本身更适合判断对称。令 $a_i=X_{i+1}-X_i$，则房屋区间 $[L,R]$ 对称，当且仅当 $a_L,\ldots,a_{R-1}$ 是回文。对差分数组运行奇数、偶数 Manacher，便得到每个中心能向两侧扩展的最大房屋区间。每个区间记录 $L,R$、宽度 $W=X_R-X_L$，以及两倍几何中心 $C=X_L+X_R$。注意这里的中心是实际坐标的中点，处理查询时不能只比较下标中点。

固定一个查询 $[l,r]$ 和一个中心，能选的最长区间只有两种情况：完整最大区间放得下，或者扩展时先碰到查询的一侧边界。完整区间要求 $L\ge l,R\le r$，只需在这些区间中取最大宽度。将查询和最大区间按右端点升序排列，当处理右端点 $r$ 时，加入所有 $R\le r$ 的区间，再查询左端点至少为 $l$ 的最大 $W$。代码用反向下标 $N-L$ 把后缀最大值变成树状数组的前缀最大值。

再处理碰到左边界的情况。如果最大区间的 $L\le l$，且中心位于查询几何中点的左侧，即 $C\le X_l+X_r$，从房屋 $l$ 向右对称扩展就不会超过 $r$，得到宽度 $C-2X_l$。所以只需在满足条件的中心中找到最大的 $C$。这些中心按原来的位置严格递增，可以先二分出中心的前缀范围，再在线段树上找其中最靠右且 $L\le l$ 的一个。线段树维护区间内最小的 $L$，若最小值也大于 $l$ 就跳过该节点，否则优先搜右儿子。找出一个可行位置后立即停止，整个搜索只需 $O(\log N)$。

右边界对应地要求 $R\ge r$、$C\ge X_l+X_r$，得到宽度 $2X_r-C$；在线段树中维护最大 $R$，在中心后缀中优先搜左儿子即可。这些截断不会产生不存在的端点：房屋 $l$ 或 $r$ 在原最大对称区间内时，它关于该中心的镜像也是一个房屋。如果搜出的中心在整个查询之外，公式只会给出非正宽度，与零取最大后不会影响答案。将完整区间、左截断和右截断三类结果合并，就考虑到了所有可能的最长对称区间。长度为零的差分回文按单个房屋处理，宽度为零；查询至少包含两个房屋，总能由一个差分元素给出正宽度。

### 复杂度分析

Manacher 预处理为 $O(N)$，排序和离线树状数组为 $O((N+Q)\log(N+Q))$，每次中心二分和线段树搜索为 $O(\log N)$。总时间复杂度为 $O((N+Q)\log(N+Q))$，空间复杂度为 $O(N+Q)$。坐标和及宽度运算使用 `long long`。

### 参考代码

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;
struct Pal { int l, r; ll c, w; };
struct Seg {
    int n;
    vector<int> mn, mx;
    Seg(const vector<Pal> &p) : n(p.size()), mn(4 * n), mx(4 * n) { build(1, 0, n - 1, p); }
    void build(int u, int l, int r, const vector<Pal> &p) {
        if (l == r) { mn[u] = p[l].l; mx[u] = p[l].r; return; }
        int mid = (l + r) / 2;
        build(u * 2, l, mid, p);
        build(u * 2 + 1, mid + 1, r, p);
        mn[u] = min(mn[u * 2], mn[u * 2 + 1]);
        mx[u] = max(mx[u * 2], mx[u * 2 + 1]);
    }
    // 在中心不超过 pos 且左端点不超过 bound 的回文中找最右中心。
    int last(int u, int l, int r, int pos, int bound) {
        if (l > pos || mn[u] > bound) return -1;
        if (l == r) return l;
        int mid = (l + r) / 2;
        int t = last(u * 2 + 1, mid + 1, r, pos, bound);
        return t != -1 ? t : last(u * 2, l, mid, pos, bound);
    }
    int first(int u, int l, int r, int pos, int bound) {
        if (r < pos || mx[u] < bound) return -1;
        if (l == r) return l;
        int mid = (l + r) / 2;
        int t = first(u * 2, l, mid, pos, bound);
        return t != -1 ? t : first(u * 2 + 1, mid + 1, r, pos, bound);
    }
};
int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    int n;
    cin >> n;
    vector<ll> x(n), a(n - 1);
    for (ll &v : x) cin >> v;
    for (int i = 0; i < n - 1; ++i) a[i] = x[i + 1] - x[i];
    int m = n - 1;
    vector<int> odd(m), even(m);
    for (int i = 0, l = 0, r = -1; i < m; ++i) {
        int k = i > r ? 1 : min(odd[l + r - i], r - i + 1);
        while (i - k >= 0 && i + k < m && a[i - k] == a[i + k]) ++k;
        odd[i] = k;
        if (i + k - 1 > r) { l = i - k + 1; r = i + k - 1; }
    }
    for (int i = 0, l = 0, r = -1; i < m; ++i) {
        int k = i > r ? 0 : min(even[l + r - i + 1], r - i + 1);
        while (i - k - 1 >= 0 && i + k < m && a[i - k - 1] == a[i + k]) ++k;
        even[i] = k;
        if (i + k - 1 > r) { l = i - k; r = i + k - 1; }
    }
    vector<Pal> p;
    auto add = [&](int l, int r) { p.push_back({l, r, x[l] + x[r], x[r] - x[l]}); };
    for (int i = 0; i < m; ++i) {
        add(i - even[i], i + even[i]);
        add(i - odd[i] + 1, i + odd[i]);
    }
    add(n - 1, n - 1);
    Seg seg(p);
    int q;
    cin >> q;
    struct Query { int l, r, id; };
    vector<Query> queries(q);
    vector<ll> ans(q), centers;
    for (auto v : p) centers.push_back(v.c);
    for (int i = 0; i < q; ++i) {
        int l, r;
        cin >> l >> r;
        --l; --r;
        queries[i] = {l, r, i};
        ll mid = x[l] + x[r];
        int hi = upper_bound(centers.begin(), centers.end(), mid) - centers.begin() - 1;
        int lo = lower_bound(centers.begin(), centers.end(), mid) - centers.begin();
        int t = seg.last(1, 0, p.size() - 1, hi, l);
        if (t != -1) ans[i] = max(ans[i], p[t].c - 2 * x[l]);
        t = seg.first(1, 0, p.size() - 1, lo, r);
        if (t != -1) ans[i] = max(ans[i], 2 * x[r] - p[t].c);
    }
    sort(p.begin(), p.end(), [](Pal a, Pal b) { return a.r < b.r; });
    sort(queries.begin(), queries.end(), [](Query a, Query b) { return a.r < b.r; });
    vector<ll> bit(n + 1);
    int j = 0;
    for (auto [l, r, id] : queries) {
        while (j < (int)p.size() && p[j].r <= r) {
            for (int k = n - p[j].l; k <= n; k += k & -k) bit[k] = max(bit[k], p[j].w);
            ++j;
        }
        for (int k = n - l; k; k -= k & -k) ans[id] = max(ans[id], bit[k]);
    }
    for (ll v : ans) cout << v << '\n';
}
```
