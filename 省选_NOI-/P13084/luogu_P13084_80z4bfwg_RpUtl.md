用 $n=rc$ 指代地图大小。

闹麻了闹麻了，什么 $O(n^{\frac{5}{3}})$ 和 $O(n\log^2 n)$ 的做法都来了，上午模拟赛整了一个时间 $O(n\log n)$ 的在线做法，其实也不难。

首先一个地方到另外一个地方一定是沿着路径最大值最小的那个路径去的，显然是最小生成树，边权设置为两个端点的权值较大值。

考虑 kruskal 重构树，这样从 $x$ 出发不经过路径权值超过 $v$ 能得到的原图的点一定是一个子树的叶子节点。

现在问题就是单点改颜色和子树数颜色，其实有一个非常经典的 trick 叫树链求并。

具体的，当所有叶子颜色都不相同时，让每个叶子 $x$ 都对 $root\to x$ 的路径上权值加 $1$，一个点子树内的颜色数就是这个权值。

注意到，当两个叶子颜色相同时，有一部分点会算重两次，所以需要减去。

推广到一般形式，把颜色相同的所有叶子按照 dfs 序排序，对任意相邻两个节点的 LCA $x$ 执行 $root\to x$ 的路径减 $1$，即可完成去重。

只需要 $O(n)$ 次树状数组修改，复杂度为 $O(n\log n)$。

```cpp
#include <bits/stdc++.h>
using namespace std;
const int N = 5e5 + 10;
int r, c, q, f[N], id, rt, n, st[N][21], cnt, tot;
int rk[N], dfn[N], de[N], sz[N], col[N], val[N];
int fx[] = {1, 0}, fy[] = {0, 1};
struct edge { int u, v, w; } e[N]; 
set<int> stc[N];
vector<int> G[N];
int ID(int x, int y) {
    return (x - 1) * c + y;
} 
struct BIT {
    int c[N];
    void add(int x, int y) {
        for (; x <= id; x += (x & -x)) c[x] += y;
        return;
    }
    int ask(int x, int y = 0) {
        for (; x > 0; x -= (x & -x)) y += c[x];
        return y;
    }
    int qry(int l, int r) {
        return ask(r) - ask(l - 1);
    }
} T;
void add(int x, int y) {
    G[x].push_back(y); 
}
bool cmp(edge a, edge b) {
    return a.w < b.w; 
}
void dfs(int x, int fa) {
    st[x][0] = fa, rk[dfn[x] = ++cnt] = x, sz[x] = 1, de[x] = de[fa] + 1;
    for (int i = 1; i <= 20; i++) st[x][i] = st[st[x][i - 1]][i - 1];
    for (auto y : G[x]) dfs(y, x), sz[x] += sz[y];
}
int LCA(int a, int b) {
    if (de[a] < de[b]) swap(a, b);
    for (int i = 20; i >= 0; i--) if (de[st[a][i]] >= de[b]) a = st[a][i];
    if (a == b) return a;
    for (int i = 20; i >= 0; i--) if (st[a][i] != st[b][i]) a = st[a][i], b = st[b][i];
    return st[a][0];
}
void ins(int x) {
    T.add(dfn[x], 1); int pre = 0, nxt = 0, z;
    auto it = stc[col[x]].upper_bound(dfn[x]);
    if (it != stc[col[x]].end()) {
        nxt = rk[*it], z = LCA(x, nxt);
        T.add(dfn[z], -1);
    } 
    if (it != stc[col[x]].begin()) {
        --it; pre = rk[*it], z = LCA(x, pre);
        T.add(dfn[z], -1);
    }
    if (nxt && pre) {
        z = LCA(nxt, pre);
        T.add(dfn[z], 1);
    }
    stc[col[x]].insert(dfn[x]);
    return;
}
void del(int x) {
    T.add(dfn[x], -1); int nxt = 0, pre = 0, z;
    stc[col[x]].erase(dfn[x]);
    auto it = stc[col[x]].upper_bound(dfn[x]);
    if (it != stc[col[x]].end()) {
        nxt = rk[*it], z = LCA(x, nxt);
        T.add(dfn[z], 1);
    }
    if (it != stc[col[x]].begin()) {
        --it; pre = rk[*it], z = LCA(x, pre);
        T.add(dfn[z], 1);
    }
    if (nxt && pre) {
        z = LCA(nxt, pre);
        T.add(dfn[z], -1);
    }
    return;
}
int ask(int p, int v) {
    if (val[p] > v) return 0;
    for (int i = 20; i >= 0; i--) {
        if (val[st[p][i]] <= v) p = st[p][i];
    }
    return T.qry(dfn[p], dfn[p] + sz[p] - 1);
}
int found(int x) {
    return f[x] == x ? x : f[x] = found(f[x]);
}
int main() {
    ios::sync_with_stdio(0);
    cin.tie(0), cout.tie(0);
    cin >> r >> c >> q;
    for (int i = 1; i <= r; i++) {
        for (int j = 1, a; j <= c; j++) {
            cin >> a;
            val[ID(i, j)] = a;
        }
    }
    for (int i = 1; i <= r; i++) {
        for (int j = 1, b; j <= c; j++) {
            cin >> b;
            col[ID(i, j)] = b;
        }
    }
    n = r * c;
    for (int i = 1; i <= r; i++) {
        for (int j = 1; j <= c; j++) {
            for (int k = 0; k < 2; k++) {
                int x = i + fx[k], y = j + fy[k];
                if (x < 1 || x > r || y < 1 || y > c) continue;
                e[++tot] = {ID(i, j), ID(x, y), max(val[ID(i, j)], val[ID(x, y)])};
            }
        }
    }
    sort(e + 1, e + 1 + tot, cmp);
    id = n; 
    for (int i = 1; i <= n; i++) f[i] = i;
    for (int i = 1; i <= tot; i++) {
        int u = found(e[i].u);
        int v = found(e[i].v);
        if (u == v) continue;
        ++id; f[id] = id, f[u] = id, f[v] = id;
        add(id, u), add(id, v), val[id] = e[i].w;
    }
    rt = id, val[0] = 1e9 + 1, dfs(rt, 0);
    for (int i = 1; i <= n; i++) ins(i);
    int o, x, y, c;
    for (int i = 1; i <= q; i++) {
        cin >> o >> x >> y >> c;
        if (o == 1) {
            int u = ID(y, x);
            del(u), col[u] = c, ins(u);
        } else {
            cout << ask(ID(y, x), c) << '\n';
        }
    }
    return 0;
} 
```

搞笑做法没跑过带修莫队，更搞笑了。

如有错误，请指出。
