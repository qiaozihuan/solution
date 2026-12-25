## 题目简述

给定一棵树，一些链，求问它们两两是否是包含关系。

## 题目解法

考虑数据结构（树剖与线段树）做法。

这里给了一些提示，可以循序渐进，想知道提示的答案可以打开小箭头。

:::info[涂色处理]
我们将添加路径的过程认为是涂颜色。并且在后面的描述中都用“涂色”这个字眼。
:::

:::info[判断包含还是被包含？]
显然，判断被包含是比判断包含容易的。
:::info[为什么判断被包含？]
如果链 $A$ 包含链 $B$，$|A|\ge |B|$，在树上的表现就是它们公共的部分是有两种颜色。

那么在判断被包含时，就是拿链 $B$ 和原有部分作比较，显然，链 $B$ 在执行涂色前，其上为链 $A$ 的颜色。

反之，对于链 $A$ 来说，其在执行涂色前，其上有多种颜色（认为未被涂色也是一种颜色），判断较为困难。
:::

:::info[转化为数据结构问题，如何实现？]
据上，我们只要在涂色的时候，判断被包含的链，是否只有一种颜色即可。

那么就很好实现了，我们将链的编号作为颜色，涂色前查询被包含的链上的最大值是否等于最小值，如果是表示满足题目要求，否则直接跳出输出 No。
:::

:::info[怎样的处理顺序？]
因为 $A$ 包含 $B$ 的必要条件是 $|A|\ge|B|$，而当 $|A|=|B|$ 的时候，$A$ 包含 $B$ 等价于 $A=B$。

所以，依照链的长度降序排序后进行处理。因为可以保证，在链长不等时，后面的链不会包含前面的链。
:::

:::success[恭喜你想出来了！代码如下。]
```cpp

#include <bits/stdc++.h>
using namespace std;

int n, f;
const int N = 1E5 + 5;
vector<int> E[N];
int siz[N], top[N], fa[N][32], dep[N], trmin[N * 4], trmax[N * 4], dfn[N], wson[N], cnt, belonged[N], lazy[N * 4];

void dfs(int u, int fat) {
    dep[u] = dep[fat] + 1;
    fa[u][0] = fat;
    siz[u] = 1;
    for (int i = 1; i < 31; i++) fa[u][i] = fa[fa[u][i - 1]][i - 1];
    for (int v : E[u]) {
        if (v == fat) continue;
        dfs(v, u);
        siz[u] += siz[v];
        if (siz[v] > siz[wson[u]]) 
            wson[u] = v;
    }
}

void dfs2(int u, int fatop) {
    dfn[u] = ++cnt, top[u] = fatop, belonged[cnt] = u;
    if (wson[u]) dfs2(wson[u], fatop);
    for (int v : E[u]) {
        if (v == wson[u]) continue;
        if (v == fa[u][0]) continue;
        dfs2(v, v);
    }
}

#define lc (2*p)
#define rc (2*p+1)
void pushUp(int p) {
    trmin[p] = min(trmin[lc], trmin[rc]);
    trmax[p] = max(trmax[lc], trmax[rc]);
}

void pushDown(int p) {
    if (lazy[p]) {
        lazy[lc] = lazy[rc] = trmax[lc] = trmin[lc] = trmax[rc] = trmin[rc] = lazy[p];
        lazy[p] = 0;
    }
}

void update(int p, int pl, int pr, int l, int r, int x) {
    if (l <= pl && pr <= r) {
        trmin[p] = trmax[p] = x;
        lazy[p] = x;
        return;
    }
    pushDown(p);
    int mid = (pl + pr) / 2;
    if (l <= mid) update(lc, pl, mid, l, r, x);
    if (r > mid) update(rc, mid + 1, pr, l, r, x);
    pushUp(p);
}

void updLine(int x, int y, int k) {
    while (top[x] != top[y]) {
        if (dep[top[x]] < dep[top[y]]) {
            swap(x, y);
        }
        update(1, 1, n, dfn[top[x]], dfn[x], k);
        x = fa[top[x]][0];
    }
    if (dep[x] > dep[y]) {
        swap(x, y);
    }
    update(1, 1, n, dfn[x], dfn[y], k);
}

int lca(int u, int v) {
    while (top[u] != top[v]) {
        if (dep[top[u]] > dep[top[v]]) {
            u = fa[top[u]][0];
        } else {
            v = fa[top[v]][0];
        }
    }
    return dep[u] > dep[v] ? v : u;
}

pair<int, int> query(int p, int pl, int pr, int l, int r) {
    if (l <= pl && pr <= r) {
        return {trmax[p], trmin[p]};
    }
    int mid = (pl + pr) / 2;
    pushDown(p);
    pair<int, int > res = {0, N};
    if (l <= mid) {
        pair<int ,int> tmp = query(lc, pl, mid, l, r);
        res.first = max(res.first, tmp.first);
        res.second = min(res.second, tmp.second);
    } if (r > mid) {
        pair<int, int> tmp = query(rc, mid + 1, pr, l, r);
        res.first = max(res.first, tmp.first);
        res.second = min(res.second, tmp.second);
    }
    pushUp(p);
    return res;
}

pair<int, int> queryLine(int x, int y) {
    int mx = 0, mn = N;
    while (top[x] != top[y]) {
        if (dep[top[x]] < dep[top[y]]) swap(x, y);
        pair<int, int> tmp = query(1, 1, n, dfn[top[x]], dfn[x]);
        mx = max(mx, tmp.first);
        mn = min(mn, tmp.second);
        x = fa[top[x]][0];
    }
    if (dep[x] > dep[y]) swap(x, y);
    pair<int, int> tmp = query(1, 1, n, dfn[x], dfn[y]);
    mx = max(mx, tmp.first);
    mn = min(mn, tmp.second);
    return {mx, mn};
}

pair<int, int> paths[N];

bool cmp(pair<int, int> a, pair<int, int> b) {
    int lena = dep[a.first] + dep[a.second] - 2 * dep[lca(a.first, a.second)];
    int lenb = dep[b.first] + dep[b.second] - 2 * dep[lca(b.first, b.second)];
    return lena > lenb;
}

signed main() {
    cin >> n >> f;
    for (int i = 1; i < n; i++) {
        int u, v;
        cin >> u >> v;
        E[u].push_back(v);
        E[v].push_back(u);
    }
    for (int i = 1; i <= f; i++) {
        cin >> paths[i].first >> paths[i].second;
    }
    dfs(1, 0);
    dfs2(1, 1);
    sort(paths + 1, paths + f + 1, cmp);
    for (int i = 1; i <= f; i++) {
        pair<int, int> tmp = queryLine(paths[i].first, paths[i].second);
        if (tmp.first != tmp.second) {
            cout << "No\n";
            return 0;
        }
        updLine(paths[i].first, paths[i].second, i);
    }
    cout << "Yes\n";
}
```
:::
