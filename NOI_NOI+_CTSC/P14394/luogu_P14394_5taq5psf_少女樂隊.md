煎蛋题。

考虑将每个套娃转化为平面上的点 $(R_i,H_i)$，能偏序意味着能套住。

每次询问相当于，画出一个矩形区域，求该区域中最少需要多少个上升的偏序链才能覆盖所有的点。

根据 Dilworth 定理，最小覆盖链数量等于最大反链长度，维护最长不升子序列即可。

具体的，把询问和点一起按照 R 降序离线（这样就从 LDS 变成了我们熟悉的 LIS），并令点优先。对于 R 相同的点，按照 H 升序排列，因为 H 小的点可能会对 H 大的点造成贡献。

每次对于一次加点或者询问，直接在树状数组上做前缀最大值即可。

复杂度 $O((N+Q)\log(N+Q))$。

::::success[参考代码]
```cpp
const int N = 4e5 + 10;
int n, m, q;
int ans[N];
int lsh[N], k = 0;
struct node {
    int a, b, op, id;
    bool operator < (const node &n1) const {
        if (a != n1.a) return a > n1.a;
        if (op != n1.op) return op < n1.op;
        return b < n1.b;
    }
} a[N];
struct fenwick {
    int tr[N];
    void ins(int p, int v) {
        for (; p <= m; p += lb(p)) tr[p] = max(tr[p], v);
    }
    int qry(int p) {
        int ret = 0;
        for (; p; p -= lb(p)) ret = max(ret, tr[p]);
        return ret;
    }
} ft;
int main() {
    ios::sync_with_stdio(0);
    cin.tie(0), cout.tie(0);
    cin >> n >> q;
    For (i, 1, n) {
        cin >> a[i].a >> a[i].b;
        lsh[ ++ k] = a[i].b;
        a[i].op = 1;
    }
    For (i, n + 1, n + q) {
        cin >> a[i].a >> a[i].b;
        lsh[ ++ k] = a[i].b;
        a[i].op = 2, a[i].id = i - n;
    }
    m = n + q;
    sort(lsh + 1, lsh + 1 + k);
    For (i, 1, m) a[i].b = lower_bound(lsh + 1, lsh + 1 + k, a[i].b) - lsh;
    sort(a + 1, a + 1 + m);
    For (i, 1, m) {
        if (a[i].op == 1) {
            int mx = ft.qry(a[i].b);
            ft.ins(a[i].b, mx + 1);
        }
        else { ans[a[i].id] = ft.qry(a[i].b); }
    }
    For (i, 1, q) cout << ans[i] << '\n';
    return 0;
}
```
::::
