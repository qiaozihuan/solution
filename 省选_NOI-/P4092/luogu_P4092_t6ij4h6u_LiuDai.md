此处给出一种 CDQ 做法，常数巨大无比~~连暴力都跑不过~~，仅供参考。

## 思路

发现这个询问是可拆分贡献的，也不强制在线，故考虑 CDQ，将询问离线后做。

考虑如何把左半边的修改贡献给右半边的查询，一个朴素的想法是两两枚举，这样每次复杂度是 $ \mathcal{O}(k^2) $ 的（其中 $ k $ 是当前关键点数量），显然无法接受。

考虑将其扔到原树上，维护当前点到根的最优点，这样只需要在 dfs 时记录一下即可，复杂度是 $ \mathcal{O}(n) $，仍无法通过。

发现其瓶颈为每次 CDQ 的遍历，每次 $ \mathcal{O}(n) $ 的遍历使得总复杂度来到了 $ \mathcal{O}(nq) $，发现递归树越深关键点越少，从这一点入手，通过缩减每次遍历的规模就可以做到线性对数。

具体地，CDQ 时构建虚树，只建立关键点及它们的 LCA 的树，每次复杂度是 $ \mathcal{O}(k) $ 的，可以通过。

实现上，可能带 $ 1 \sim 3 $ 只 log，通过使用归并排序和线性 LCA，可以做到 $ \mathcal{O}(n \log n + q \log q) $ 总时间复杂度，$ n, q $ 同阶时是 $ \mathcal{O}(n \log n) $。

空间复杂度 $ \mathcal{O}(n \log n) $。

## 代码

:::success[代码]
```cpp
#include <bits/stdc++.h>
using namespace std;

using ll = long long;
constexpr ll N = 1e5 + 5, LN = 20 + 5;

char getch() { char ch; do ch = getchar(); while (ch != 'Q' && ch != 'C'); return ch; }

struct graph {
    struct edge { int v, nxt; } g[N << 1];
    int head[N], gcnt;
    void clear() { head[1] = 0, gcnt = 0; }
    void _add(const int u, const int v) { g[++gcnt] = {v, head[u]}, head[u] = gcnt; }
    void add(const int u, const int v) { _add(u, v), _add(v, u); }
} g, vg;

int dfn[N], dep[N], dfncnt, st[LN][N];
int max_dep(const int u, const int v) { return dep[u] > dep[v] ? u : v; }
int min_dfn(const int u, const int v) { return dfn[u] < dfn[v] ? u : v; }
void dfs(const int u, const int fa) {
    st[0][dfn[u] = ++dfncnt] = fa, dep[u] = dep[fa] + 1;
    for (int q = g.head[u]; q; q = g.g[q].nxt) {
        const int v = g.g[q].v;
        if (v == fa) continue;
        dfs(v, u);
    }
}
int lca(int u, int v) {
    if (u == v) return u;
    if ((u = dfn[u]) > (v = dfn[v])) swap(u, v);
    const int k = __lg(v - u++);
    return min_dfn(st[k][u], st[k][v - (1 << k) + 1]);
}

int op[N], key[N], tmp[N], lans[N], ans[N];
bitset<N> mt, qt;
void build_virtual(const int *h, const int n) {
    static int stk[N], top;
    vg.clear(), stk[top = 1] = 1;
    for (int i = 1, l; i <= n; ++i) {
        if (h[i] != 1 && h[i] != h[i - 1]) {
            l = lca(stk[top], h[i]);
            if (l != stk[top]) {
                while (dfn[l] < dfn[stk[top - 1]]) vg.add(stk[top], stk[top - 1]), --top;
                if (dfn[l] > dfn[stk[top - 1]]) vg.head[l] = 0, vg.add(l, stk[top]), stk[top] = l;
                else vg.add(l, stk[top--]);
            }
            vg.head[h[i]] = 0, stk[++top] = h[i];
        }
    }
    for (int i = 1; i < top; ++i) vg.add(stk[i], stk[i + 1]);
}
void apply(const int u, const int fa, int best) {
    if (mt[u]) best = u;
    if (qt[u]) lans[u] = max_dep(lans[u], best);
    for (int q = vg.head[u]; q; q = vg.g[q].nxt) {
        const int v = vg.g[q].v;
        if (v == fa) continue;
        apply(v, u, best);
    }
}
void cdq(const int l, const int r) {
    if (l == r) return;
    const int mid = (l + r) >> 1;
    cdq(l, mid), cdq(mid + 1, r);
    int n1 = l - 1, ll = l, rr = mid + 1;
    while (ll <= mid && rr <= r) key[++n1] = dfn[tmp[ll]] < dfn[tmp[rr]] ? tmp[ll++] : tmp[rr++];
    while (ll <= mid) key[++n1] = tmp[ll++];
    while (rr <= r) key[++n1] = tmp[rr++];
    for (int i = l; i <= r; ++i) tmp[i] = key[i];
    build_virtual(key + l - 1, r - l + 1);
    for (int i = l; i <= mid; ++i) if (op[i] < 0) mt[-op[i]] = true;
    for (int i = mid + 1; i <= r; ++i) if (op[i] > 0) qt[op[i]] = true;
    apply(1, 0, 1);
    for (int i = l; i <= mid; ++i) if (op[i] < 0) mt[-op[i]] = false;
    for (int i = mid + 1; i <= r; ++i) if (op[i] > 0) qt[op[i]] = false, ans[i] = max_dep(ans[i], lans[op[i]]);
    for (int i = mid + 1; i <= r; ++i) if (op[i] > 0) lans[op[i]] = 1;
}

signed main() {
    int n, q;
    cin >> n >> q;
    for (int i = 1, u, v; i < n; ++i) cin >> u >> v, g.add(u, v);
    dfs(1, 0);
    for (int i = 1; i <= __lg(n); ++i) for (int j = 1; j + (1 << i) - 1 <= n; ++j)
        st[i][j] = min_dfn(st[i - 1][j], st[i - 1][j + (1 << i >> 1)]);
    for (int i = 1; i <= q; ++i) {
        if (getch() == 'Q') cin >> op[i];
        else cin >> op[i], op[i] *= -1;
        tmp[i] = abs(op[i]), ans[i] = lans[i] = 1;
    }
    cdq(1, q);
    for (int i = 1; i <= q; ++i) if (op[i] > 0) cout << ans[i] << '\n';
    return 0;
}
```
:::
