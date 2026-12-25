若根固定，这是经典贪心问题，答案是长链剖分后前 $k$ 大的叶子对应链值之和。

现在加入了换根操作，假设当前根是 $u$，要把根变成 $v$，设 $(u, v)$ 边权为 $w$，实际上只有两条长链会发生变化：
- $v$ 子树内的最长链减去 $w$；
- $v$ 子树外的最长链加上 $w$。

子树内外的最长链可以用朴素的换根 dp 求出。

现在我们只需要一个数据结构，能够
- 支持插入删除；
- 快速查询前 $k$ 大和。

太多了太多了，你可以用权值线段树，也可以用平衡树，也可以像我一样用两个 `multiset` 维护，具体地，一个 `multiset` 维护前 $k$ 大，另一个存剩下的。

$\Theta(n\log n)$。

:::success[实现]
```cpp line-numbers
#include <bits/stdc++.h>

using namespace std;

using ll = long long;
using pii = pair<int, int>;

#ifdef ONLINE_JUDGE
#define debug(...) 0
#else
#define debug(...) fprintf(stderr, __VA_ARGS__), fflush(stderr)
#endif

const int N = 1e5 + 5;

int n, k;

vector<pii> g[N];

int son[N], fa[N], top[N];
ll down[N][2], up[N];

ll pre[N];

vector<int> leaf;

multiset<ll> a, b;

ll sum;

ll ans[N];

void getpre(int u, int f) {
    int child = 0;
    for (auto [v, w]: g[u]) {
        if (v == f) continue;
        child++;
        pre[v] = pre[u] + w;
        getpre(v, u);
    }
    if (!child) leaf.emplace_back(u);
}

void dfs1(int u, int f) {
    fa[u] = f;
    for (auto [v, w]: g[u]) {
        if (v == f) continue;
        dfs1(v, u);
        if (down[v][0] + w >= down[u][0]) {
            son[u] = v;
            down[u][1] = down[u][0];
            down[u][0] = down[v][0] + w;
        } else if (down[v][0] + w > down[u][1])
            down[u][1] = down[v][0] + w;
    }
}

void dfs2(int u, int tp) {
    top[u] = tp;
    if (son[u]) dfs2(son[u], tp);
    for (auto [v, w]: g[u])
        if (!top[v])
            dfs2(v, v);
}

void getup(int u, int f) {
    for (auto [v, w]: g[u]) {
        if (v == f) continue;
        up[v] = max(up[u] + w, down[v][0] + w != down[u][0] ? down[u][0] + w : down[u][1] + w);
        getup(v, u);
    }
}

void add(ll v) {
    if (a.size() < k) {a.insert(v); sum += v; return;}
    ll u = *a.begin();
    if (v > u) {
        a.erase(a.begin());
        sum -= u;
        a.insert(v);
        sum += v;
        b.insert(u);
    } else {
        b.insert(v);
    }
}

void del(ll v) {
    if (b.count(v)) {b.erase(b.find(v)); return;}
    if (!a.count(v)) return;
    a.erase(a.find(v));
    sum -= v;
    if (b.size()) {
        ll u = *--b.end();
        b.erase(--b.end());
        a.insert(u);
        sum += u;
    }
}

void dfs(int u, int f) {
    ans[u] = sum;
    for (auto [v, w]: g[u]) {
        if (v == f) continue;
        del(up[v] - w), add(up[v]);
        del(down[v][0] + w), add(down[v][0]);
        dfs(v, u);
        del(up[v]), add(up[v] - w);
        del(down[v][0]), add(down[v][0] + w);
    }
}

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    cin >> n >> k;

    for (int i = 1, u, v, w; i < n; i++) {
        cin >> u >> v >> w;
        g[u].emplace_back(v, w);
        g[v].emplace_back(u, w);
    }

    dfs1(1, 0);
    dfs2(1, 1);
    getpre(1, 0);
    getup(1, 0);

    for (auto i: leaf) add(pre[i] - pre[fa[top[i]]]);

    dfs(1, 0);

    for (int i = 1; i <= n; i++) cout << ans[i] << "\n";

    return 0;
}
```
:::
