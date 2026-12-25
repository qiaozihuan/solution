#### [P6157 有趣的游戏](https://www.luogu.com.cn/problem/P6157)

### 题意转化：

有修改，有查询，有树，有链，显然用线段树+树链剖分。

查询操作第一问需要一条链上取不同的两个点权 $w_x,w_y$，最大化 $w_x \bmod w_y$.

不妨设 $w_x > w_y$，则 $w_x \bmod w_y < w_y < w_x$，若 $w_x < w_y$，$w_x \bmod w_y = w_x$，显然 $w_x < w_y$ 更优。令结果最大，令 $w_x$ 为链上严格次大值，$w_y$ 为链上最大值即可。

第二问需要所有点权中除去第一问选择的两个点权之外的最大值，同理，除去第一问被选中的，只需要剩下所有的最大值与严格次大值即可。

### 实现：

对于第一问，线段树需要维护区间最大值与严格次大值。第二问需要维护全局最大值与次大值，同时支持插入删除，考虑 multiset。

线段树合并子树信息时可以使用 set 插入左右子树的最大与次大值，方便去重。

时间复杂度 $\mathcal{O}(n \log^2 n)$。

注意在修改过程中也需要修改 multiset，并且在查询的第二问时，multiset 是可以重复的，最大值的后面也有可能还是最大值，需要用 lower_bound 查询第一个不小于最大值（即等于最大值）的位置，然后查询到的前一个位置就是严格次大值。

::::success[Code]
```cpp line-numbers
#include <bits/stdc++.h>
using namespace std;
using ll = long long;
#ifdef OFFLINE_RUN
struct Timer { 
    chrono::high_resolution_clock::time_point start; 
    Timer() { start = chrono::high_resolution_clock::now(); } 
    ~Timer() { 
        auto end = chrono::high_resolution_clock::now(); 
        auto duration = chrono::duration_cast<chrono::milliseconds>(end - start); 
        fprintf(stderr, "\033[32m%lldms\033[0m\n", 1ll * duration.count()); 
    } 
} timer;
#endif
#define ls (u << 1)
#define rs (u << 1 | 1)
#define mid ((l + r) >> 1)

const int N = 1e5 + 10;
int n, q, a[N];
vector<int> g[N];
multiset<int> w;
int idx;
int sz[N], top[N], son[N], fa[N], dfn[N], dep[N], rnk[N];
int mx[N << 2], sx[N << 2]; // maximum, second maximum

void dfs1(int u, int pa) {
    dep[u] = dep[pa] + 1;
    fa[u] = pa;
    sz[u] = 1;
    for (int v : g[u]) {
        if (v == pa) {
            continue;
        }
        dfs1(v, u);
        if (sz[v] > sz[son[u]]) {
            son[u] = v;
        }
        sz[u] += sz[v];
    }
}

void dfs2(int u, int ftop) {
    top[u] = ftop;
    dfn[u] = ++idx;
    rnk[idx] = u;
    if (son[u]) {
        dfs2(son[u], ftop);
    }
    for (int v : g[u]) {
        if (v == fa[u] || v == son[u]) {
            continue;
        }
        dfs2(v, v);
    }
}

void pushup(int u) {
    set<int, greater<int>> t;
    t.insert(0);
    t.insert(mx[ls]);
    if (sx[ls]) {
        t.insert(sx[ls]);
    }
    t.insert(mx[rs]);
    if (sx[rs]) {
        t.insert(sx[rs]);
    }
    mx[u] = *t.begin();
    t.erase(t.begin());
    sx[u] = *t.begin();
}

void build(int u, int l, int r) {
    if (l == r) {
        mx[u] = a[rnk[l]];
        return;
    }
    build(ls, l, mid);
    build(rs, mid + 1, r);
    pushup(u);
}

void update(int u, int l, int r, int x, int d) {
    if (l == r) {
        mx[u] += d;
        return;
    }
    if (x <= mid) {
        update(ls, l, mid, x, d);
    } else {
        update(rs, mid + 1, r, x, d);
    }
    pushup(u);
}

pair<int, int> query(int u, int l, int r, int L, int R) {
    if (L <= l && r <= R) {
        return make_pair(mx[u], sx[u]);
    }
    set<int, greater<int>> t;
    t.insert(0);
    if (L <= mid) {
        auto [x, y] = query(ls, l, mid, L, R);
        t.insert(x);
        if (y) {
            t.insert(y);
        }
    } 
    if (R > mid) {
        auto [x, y] = query(rs, mid + 1, r, L, R);
        t.insert(x);
        if (y) {
            t.insert(y);
        }
    } 
    int mx = *t.begin();
    t.erase(t.begin());
    return make_pair(mx, *t.begin());
}

pair<int, int> query(int u, int v) {
    set<int, greater<int>> t;
    t.insert(0);
    while (top[u] != top[v]) {
        if (dep[top[u]] < dep[top[v]]) {
            swap(u, v);
        }
        auto [x, y] = query(1, 1, n, dfn[top[u]], dfn[u]);
        t.insert(x);
        if (y) {
            t.insert(y);
        }
        u = fa[top[u]];
    }
    if (dep[u] > dep[v]) {
        swap(u, v);
    }
    auto [x, y] = query(1, 1, n, dfn[u], dfn[v]);
    t.insert(x);
    if (y) {
        t.insert(y);
    } 
    int mx = *t.begin();
    t.erase(t.begin());
    return make_pair(mx, *t.begin());
}

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    cin >> n;
    for (int i = 1, u, v; i < n; i++) {
        cin >> u >> v;
        g[u].push_back(v);
        g[v].push_back(u);
    }
    for (int i = 1; i <= n; i++) {
        cin >> a[i];
        w.insert(a[i]);
    }
    dfs1(1, 0);
    dfs2(1, 1);
    build(1, 1, n);
    cin >> q;
    while (q--) {
        int op, x, y;
        cin >> op >> x >> y;
        if (!op) {
            auto it = w.find(a[x]);
            w.erase(it);
            a[x] += y;
            w.insert(a[x]);
            update(1, 1, n, dfn[x], y);
        } else {
            auto [amx, asx] = query(x, y);
            cout << (asx ? asx : -1) << " ";    
            if (!asx) {
                cout << endl;
                continue;
            }
            auto it = w.find(amx);
            w.erase(it);
            it = w.find(asx);
            w.erase(it);
            int tmx = *prev(w.end());
            cout << *prev(w.lower_bound(tmx)) << endl;
            w.insert(amx), w.insert(asx);
        }
    }
    return 0;
}
```

[AC Record](https://www.luogu.com.cn/record/263931603)
::::
