首先一个区间合法则其子区间也合法，那么我们对于左端点 $i$ 得到最大的合法右端点 $R[i]$，显然 $R[i]$ 单调不降，得到 $R$ 后的询问的答案是容易 $\mathcal{O}(\log n)$ 计算的。

对于普通的双指针，我们要删除最早加入的边，但是我们的可撤销并查集只能删除最后一次加入的边，这题因为两边信息不好合并，不能用 baka's trick，那么还有一种双栈模拟队列的方式是分治，而这题的 $R$ 恰好单调，求解出 $R[mid]$ 后就可以确定左右要加哪些边。
考虑 `solve(l, r, tl, tr)` 表示求解 $i \in [l, r]$ 的 $R[i]$，其中所有 $R[i] \in [tl, tr]$。那么分治时我们需要时刻保证 $[r + 1, tl - 1]$ 中的边已经连上了。
首先先加入 $[mid, \min(r, tl - 1)]$ 中的边，然后从 $\max(mid, tl)$ 开始加边，求出 $R[mid]$，然后撤销掉 $[\max(mid, tl), R[mid]]$ 的边，递归求解 $(l, mid - 1, tl, R[mid])$，再撤销 $[mid, \min(r, tl - 1)]$ 的边，加入 $[\max(r + 1, tl), R[mid] - 1]$ 的边，再递归求解 $(mid + 1, r, R[mid], tr)$。
时间复杂度 $\mathcal{O}(n\log n\log m) \sim \mathcal{O}(\log n)$。
```cpp
namespace Loop1st {
#define fi first
#define se second
int n, m, Q, fa[N], sz[N], top, R[N];
ll s[N];
pii e[N];
array<int, 3> stk[N];
int find(int u) { return u == fa[u] ? u : find(fa[u]); }
bool merge(int x, int y) {
    int fx = find(x), fy = find(y);
    if (fx == fy) return 0;
    if (sz[fx] < sz[fy]) swap(fx, fy);
    fa[fy] = fx;
    sz[fx] += sz[fy];
    stk[++top] = {fx, fy, sz[fy]};
    return 1;
}
void rollback(int k) {
    assert(k <= top);
    while (top > k) {
        auto [u, v, ad] = stk[top--];
        fa[v] = v;
        sz[u] -= ad; 
    }
}
void solve(int l, int r, int tl, int tr) {
    if (l > r) return ;
    int mid = (l + r) >> 1;
    int t1 = top;
    for (int i = mid; i <= min(r, tl - 1); i++) merge(e[i].fi, e[i].se);
    int t2 = top;
    R[mid] = tr;
    for (int i = max(mid, tl); i <= tr; i++) {
        if (!merge(e[i].fi, e[i].se)) { R[mid] = i - 1; break; }
    }
    rollback(t2);
    solve(l, mid - 1, tl, R[mid]);
    rollback(t1);
    int t3 = top;
    for (int i = max(r + 1, tl); i < R[mid]; i++) merge(e[i].fi, e[i].se);
    solve(mid + 1, r, R[mid], tr);
    rollback(t3);
}
void Main(int tc) {
    cin >> n >> m;
    for (int i = 1; i <= m; i++) {
        auto &[u, v] = e[i];
        cin >> u >> v;
    }
    for (int i = 1; i <= n; i++) fa[i] = i, sz[i] = 1;
    solve(1, m, 1, m);
    for (int i = 1; i <= m; i++) s[i] = s[i - 1] + R[i];
    cin >> Q;
    while (Q--) {
        int l, r; cin >> l >> r;
        int p = upper_bound(R + l, R + r + 1, r) - R - 1;
        cout << s[p] - s[l - 1] + (ll)r * (r - p) - (ll)(l + r) * (r - l + 1) / 2 + r - l + 1 << '\n'; 
    }
}

}
```
