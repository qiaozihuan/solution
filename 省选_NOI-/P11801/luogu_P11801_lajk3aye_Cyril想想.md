提供一个好想又好写的小常数 $ \log^2 $ 做法。

考虑初始点全部灭着的一张空图。我们将点按编号从小往大依次在图中点亮，然后维护此时图上的连通块。枚举到点 $i$ 时，我们发现，如果曾经到过点 $i$，那么其所在连通块内所有点都可以**免费**到达。这启发我们在**并查集**维护连通块的时候，维护一个连通块临域能到达的最大点编号。

我们令 $mx_{i,u}$ 表示点亮了点 $1 \sim i$ 时，以 $u$ 为根的并查集的临域最大点编号。于是，我们从 $u := s$ 开始跳，每一次一定往 $mx_{u,u}$ 跳，直到 $t$ 和 $u$ 在点亮了点 $1 \sim u$ 时处于同一连通块就结束。跳的次数 $+ 1$ 即为答案（$+1$ 是起始点）。

这样贪心跳的正确性显然，考虑反证：如果存在最短路径 $s \to u_1' \to t$ 与 $u_1 \to u_2 \to t$ 满足 $u_1' < u_1$，那么我们一定可以从 $u_1$ 直接跳到 $t$，因为显然存在路径 $u_1 (\to s \to u_1') \to t$ （打括号的路径是免费的），所以第二种路径肯定不优。得证。

接下来我们考虑优化这个过程。首先把跳改成倍增，然后再维护一个可持久化的并查集（只有 `fa` 需要可持久化，`mx` 显然不需要）就能把时间做到 $O(n \log n + q \log^2 n)$。

细节可以看代码。不要路径压缩，用按秩合并会好写很多，时间也是对的。

```cpp
std::vector<int> g[N], tr[N];
std::vector<std::pair<int,int>> fa[N];
int sz[N], mx[N];
int jmp[N][K+1];
inline void umax(int &x, int y) { if (x < y) x = y; }
inline int find(int u) {
    while (u != fa[u].back().second)
        u = fa[u].back().second;
    return u;
}
inline int find(int u, int t) {
    int f = u;
    do u = f, f = std::prev(std::upper_bound(fa[u].begin(), fa[u].end(), std::make_pair(t, (int)1e9)))->second;
    while (u != f);
    return u;
}
int main() {
    int Tid, n, m, q; in(Tid), in(n), in(m), in(q);
    for (int u, v; m--; ) in(u), in(v), g[v].push_back(u), g[u].push_back(v);
    for (int i = 1; i <= n; i++) {
        fa[i].emplace_back(0, i);
        sz[i] = 1, mx[i] = i;
    }
    for (int i = 1; i <= n; i++) {
        for (int j : g[i]) {
            if (j < i) {
                int u = find(i), v = find(j);
                if (u == v) continue;
                if (sz[u] < sz[v]) std::swap(u, v);
                mx[u] = std::max(mx[u], mx[v]);
                sz[u] += sz[v];
                fa[v].emplace_back(i, u);
            }
            else umax(mx[find(i)], j);
        }
        jmp[i][0] = mx[find(i)];
    }
    for (int k = 1; k <= K; k++)
        for (int i = 1; i <= n; i++)
            jmp[i][k] = jmp[jmp[i][k-1]][k-1];
    for (int s, t; q--; ) {
        in(s), in(t);
        if (find(s, s) == find(t, s)) { out(1); continue; }
        int cnt = 2; // 这里是加上了倍增的最后一跳。
        for (int k = K; k >= 0; k--)
            if (find(jmp[s][k], jmp[s][k]) != find(t, jmp[s][k]))
                s = jmp[s][k], cnt += 1<<k;
        out(cnt);
    }
    return 0;
}
```
