# P4806 题解

## 分析

我们将前 $n-1$ 条边称为实边，剩下的称为虚边。

首先考虑一下 $D=0$ 的情况。显然，就是一个最小生成树的模板，唯一值得一提的就是为了确保边权和最小的前提下虚边最少，需要把边的虚实作为第二关键字处理。

然后就是 $D\neq0$ 的情况。诚然，好像对所有方案都是公平的，没有什么影响。但是减去的实际上是 $\min(w,D)$，也就是当 $w\leq D$ 时，$w$ 将总是变为 $0$。这就导致可能出现下面一种情况：存在这样一条实边，可以替换掉一条生成树上的边权最大的虚边，且因为它们的边权都 $\leq D$，所以对最后的边权和没有影响。这种情况下，最终答案要减去 $1$。

整理一下答案减 $1$ 的充要条件：

存在边 $x$、$y$，$x$ 是非树实边，$y$ 是树上虚边且为树上权值最大。使得 $y \in$ 生成树上连接 $x$ 的两个端点的路径。且两者权值皆 $\leq D$。

即树上路径最值问题，这很容易用倍增维护，重链剖分也可以。

# 代码实现

```cpp
#include <bits/stdc++.h>
using namespace std;
template <typename T>
inline void read(T &x) {
    x = 0; T f = 1; char ch = getchar();
    while (!isdigit(ch)) {if (ch == '-') f = -1; ch = getchar();}
    while (isdigit(ch)) {x = x * 10 + (ch - '0'); ch = getchar();}
    x *= f;
}
template <typename T>
inline void print(T x, char suf = 0) {
    if (x < 0) {putchar('-'); x = -x;}
    if (x > 9) print(x / 10, 0);
    putchar(x % 10 + '0');
    if (suf) putchar(suf);
}
const int N = 2e5 + 5;
int n, m, d, cnt, sum;
int f[N], dep[N], fa[N][20], num[N][20];
vector<pair<int, int>> a[N];
struct Edge {
    int u, v, w, vir, chosen;
};
vector<Edge> vec;
int find(int x) {
    return f[x] == x ? x : f[x] = find(f[x]);
}
void init() {
    for (int i = 1; i <= n; i++) {
        f[i] = i;
    }
}
int max_edge_idx(int i, int j) {
    if (i == -1) return j;
    if (j == -1) return i;
    if (vec[i].w != vec[j].w) 
        return vec[i].w > vec[j].w ? i : j;
    return vec[i].vir > vec[j].vir ? i : j;
}
void dfs(int u, int p, int edge_idx) {
    dep[u] = dep[p] + 1;
    fa[u][0] = p;
    num[u][0] = edge_idx;
    for (int i = 1; i < 20; i++) {
        fa[u][i] = fa[fa[u][i-1]][i-1];
        num[u][i] = max_edge_idx(num[u][i-1], num[fa[u][i-1]][i-1]);
    }
    for (auto &[v, idx] : a[u]) {
        if (v == p) continue;
        dfs(v, u, idx);
    }
}
int lca(int u, int v) {
    if (dep[u] < dep[v]) swap(u, v);
    int res = -1;
    for (int i = 19; i >= 0; i--) {
        if (dep[fa[u][i]] >= dep[v]) {
            res = max_edge_idx(res, num[u][i]);
            u = fa[u][i];
        }
    }
    if (u == v) return res;
    for (int i = 19; i >= 0; i--) {
        if (fa[u][i] != fa[v][i]) {
            res = max_edge_idx(res, num[u][i]);
            res = max_edge_idx(res, num[v][i]);
            u = fa[u][i];
            v = fa[v][i];
        }
    }
    res = max_edge_idx(res, num[u][0]);
    res = max_edge_idx(res, num[v][0]);
    return res;
}
int main() {
    read(n), read(m), read(d);
    for (int i = 0; i < m; i++) {
        int u, v, w;
        read(u), read(v), read(w);
        int vir = (i >= n - 1) ? 1 : 0;
        vec.push_back({u, v, w, vir, 0});
    }
    init();
    sort(vec.begin(), vec.end(), [](Edge a, Edge b) {
        if (a.w != b.w) return a.w < b.w;
        return a.vir < b.vir;
    });
    int tot = 0;
    sum = 0;
    for (int i = 0; i < m; i++) {
        int u = vec[i].u, v = vec[i].v;
        int fu = find(u), fv = find(v);
        if (fu == fv) continue;
        f[fu] = fv;
        vec[i].chosen = 1;
        cnt += (vec[i].vir == 0);
        sum = max(sum, min(d, vec[i].w));
        a[u].push_back({v, i});
        a[v].push_back({u, i});
        tot++;
        if (tot == n - 1) break;
    }
    dep[0] = 0;
    dfs(1, 0, -1);
    int ans = cnt;
    for (int i = 0; i < m; i++) {
        if (vec[i].chosen || vec[i].vir == 1) continue;
        int u = vec[i].u, v = vec[i].v;
        int id = lca(u, v);
        if (id == -1) continue;
        if (vec[id].vir == 0) continue;
        if (sum == vec[id].w + min(d, vec[i].w) - vec[i].w) {
            ans = cnt + 1;
            break;
        }
    }
    print(n - 1 - ans, '\n');
    return 0;
}
```
