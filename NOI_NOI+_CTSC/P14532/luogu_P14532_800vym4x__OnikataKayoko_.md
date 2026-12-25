考虑想要让 $a_i$ 变为 $b_i$，必然 $\exists a_j=b_i$。

如果想要把 $a_j$ 传给 $a_i$，那么对于沿途的 $k$ 点都有 $a_k\ge a_j\ge b_k$。必要性显然，充分性考虑一个值从大到小传递的过程，大的值传递不会影响小的值传递，所以满足条件时一定能够完成传递。

于是可以将问题转化为对于每条边 $u\leftrightarrow v$，存在时间为 $[\max(b_u,b_v),\min(a_u,a_v)]$，对于每个点 $p$ 在时间点 $b_p$ 时，能否找到能够到达的点 $q$ 使得 $a_q=b_p$。好像是线段树分治板子题。可以判一下 $a_u\ge b_u$。

::::info[How 线段树分治？]
由于作者本人也不会线段树分治求连通性，所以在这里讲解一下。对于时间维度建立一棵线段树，在线段树上的结点维护整个时间段都会出现的边。求解时遍历线段树，用可撤销并查集维护到线段树根的链上的所有存储的边，遍历到叶子时用可撤销并查集查询即可。
:::warning[注意数组大小]
爱写链表的小朋友注意了，这里会插入整整 $O(m\log n)$ 条边，不要把数组开小了，我为此调了一个上午。/ll
:::
::::

```cpp
#include <algorithm>
#include <iostream>
using namespace std;
const int N = 150000 + 5, M = 200000 + 5;
int n, m, a[N], b[N];
int ia[N], ib[N];

namespace DSU {
int fa[N], siz[N];
int stk[2][M], tp = 0;
bool mrk[N];
void init() {
    tp = 0;
    for (int i = 1; i <= n; ++i)
        fa[i] = i, siz[i] = 1, mrk[i] = false;
}
int find(int x) { return x == fa[x] ? x : find(fa[x]); }
bool &mark(int x) { return mrk[find(x)]; }
void merge(int u, int v) {
    int fu = find(u), fv = find(v);
    if (fu == fv)
        return;
    if (siz[fv] > siz[fu])
        swap(fu, fv);
    fa[fv] = fu;
    siz[fu] += siz[fv];
    stk[0][++tp] = fu, stk[1][tp] = fv;
}
void undo(int to) {
    while (tp > to) {
        int fu = stk[0][tp], fv = stk[1][tp];
        siz[fu] -= siz[fv];
        fa[fv] = fv;
        --tp;
    }
}
}; // namespace DSU

namespace Seg {
int head[N << 2], edge[3][M * 20], idx = 0;
void build(int p, int l, int r) {
    head[p] = 0;
    if (l == r)
        return;
    int mid = (l + r) >> 1;
    build(p << 1, l, mid);
    build(p << 1 | 1, mid + 1, r);
}
void init() {
    idx = 0;
    build(1, 1, n);
}
void addedge(int p, int u, int v) {
    edge[0][++idx] = u;
    edge[1][idx] = v;
    edge[2][idx] = head[p];
    head[p] = idx;
}
void insert(int p, int l, int r, int x, int y, int u, int v) {
    if (x <= l && r <= y) {
        addedge(p, u, v);
        return;
    }
    int mid = (l + r) >> 1;
    if (x <= mid)
        insert(p << 1, l, mid, x, y, u, v);
    if (mid < y)
        insert(p << 1 | 1, mid + 1, r, x, y, u, v);
}
int pa = 1, pb = 1;
bool solve(int p, int l, int r) {
    int tp = DSU::tp;
    for (int i = head[p]; i; i = edge[2][i]) {
        int u = edge[0][i], v = edge[1][i];
        DSU::merge(u, v);
    }
    if (l == r) {
        while (pa <= n && a[ia[pa]] < l)
            ++pa;
        while (pb <= n && b[ib[pb]] < l)
            ++pb;
        int par = pa;
        while (par <= n && a[ia[par]] == l)
            ++par;
        for (int i = pa; i < par; ++i)
            DSU::mark(ia[i]) = true;
        while (pb <= n && b[ib[pb]] == l) {
            if (!DSU::mark(ib[pb]))
                return false;
            ++pb;
        }
        for (int i = pa; i < par; ++i)
            DSU::mark(ia[i]) = false;
        pa = par;
        DSU::undo(tp);
        return true;
    }
    int mid = (l + r) >> 1;
    if (!solve(p << 1, l, mid))
        return false;
    if (!solve(p << 1 | 1, mid + 1, r))
        return false;
    DSU::undo(tp);
    return true;
}
}; // namespace Seg

void solve() {
    cin >> n >> m;
    for (int i = 1; i <= n; ++i) {
        cin >> a[i];
        ia[i] = i;
    }
    for (int i = 1; i <= n; ++i) {
        cin >> b[i];
        ib[i] = i;
    }
    for (int i = 1; i <= n; ++i)
        if (a[i] < b[i]) {
            int u, v;
            for (int i = 1; i <= m; ++i)
                cin >> u >> v;
            cout << "0\n";
            return;
        }
    Seg::init();
    for (int i = 1; i <= m; ++i) {
        int u, v;
        cin >> u >> v;
        Seg::insert(1, 1, n, max(b[u], b[v]), min(a[u], a[v]), u, v);
    }
    sort(ia + 1, ia + n + 1, [](int x, int y) { return a[x] < a[y]; });
    sort(ib + 1, ib + n + 1, [](int x, int y) { return b[x] < b[y]; });
    DSU::init();
    Seg::pa = Seg::pb = 1;
    cout << (Seg::solve(1, 1, n) ? '1' : '0') << '\n';
}
int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    int T;
    cin >> T;
    while (T--)
        solve();
    return 0;
}
```
