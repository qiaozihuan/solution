> 你需要构造一个 $n \times n$ 的矩阵 $a_{i,j}$。每行每列的和已经给定，并且给出 $m$ 个位置的值。要求 $a_{i,j}\in [-2^{63},2^{63})$ 且是整数。输出构造或报告无解。
>
> 多测，$\sum n^2 \le 4 \times 10^6$，$0 \le m \le n^2$，1 秒，512 MB。

先考虑给出的值如何处理。将对应行列和减去这个值，那么就相当于一部分格子不存在，我们要填数去满足和的约束。

考虑图论建模，对于每个存在的格子 $(x,y)$，连边 $x \to y$ 形成一张二分图。二分图的左右部点都带权，存下对应的行列和。那么问题就转化为赋一组边权，使得每个点的出边权值之和等于这个点的点权。

注意到二分图不一定连通，而每个连通块显然独立，可以单独处理。对于连通二分图的一种合法方案，左部点点权和必然等于右部点点权和，可以用带权并查集维护，判掉无解。

剩余情况我们发现限制非常松，于是断言有解。但是图上只要带环，在环权值和不变的情况下，就可以进行局部调整，也就有无穷组解，这不利于我们找构造。

考虑直接 DFS 出一棵生成树，剩余边权填 $0$，把问题转化到树上。此时未知数和限制的数目恰好相同，并且在树上解方程有很好的性质：

考虑每个叶子的出度都是 $1$，因此返祖边的边权就是叶子的点权；将其父亲的点权减去叶子点权后，删去这个叶子，其父亲就变成了新的叶子，归纳构造即可，于是总是有解。

复杂度可以做到 $O(n^2)$。

```cpp line-numbers
const int N = 2005;
int n, m, fa[2 * N];
bool vis[N][N];
i64 a[2 * N], ans[N][N], sl[2 * N], sr[2 * N];
int find(int x) {return x == fa[x] ? x : fa[x] = find(fa[x]);}
bool unite(int x, int y) {
    x = find(x), y = find(y);
    if (x == y) return false;
    fa[x] = y, sl[y] += sl[x], sr[y] += sr[x]; 
    return true;
} 
vector<tuple<int, int, int>> e[N << 1];
void dfs(int u, int fa, int x, int y) {
    for (auto [v, nx, ny] : e[u]) if (v != fa) dfs(v, u, nx, ny);
    if (x != -1 && y != -1) ans[x][y] = a[u], a[fa] -= a[u], a[u] = 0;
}

void _main() {
    cin >> n >> m;
    iota(fa + 1, fa + 2 * n + 1, 1), fill(sl + 1, sl + 2 * n + 1, 0), fill(sr + 1, sr + 2 * n + 1, 0);
    for (int i = 1; i <= 2 * n; i++) e[i].clear();
    for (int i = 1; i <= n; i++) fill(ans[i] + 1, ans[i] + n + 1, 0), fill(vis[i] + 1, vis[i] + n + 1, 0);
    for (int i = 1; i <= 2 * n; i++) cin >> a[i];
    for (i64 i = 1, p, q; i <= m; i++) {
        cin >> p >> q;
        int x = (p - 1) / n + 1, y = (p - 1) % n + 1;
        ans[x][y] = q, vis[x][y] = true, a[x] -= q, a[y + n] -= q; 
    }
    copy(a + 1, a + n + 1, sl + 1), copy(a + n + 1, a + 2 * n + 1, sr + n + 1);
    for (int x = 1; x <= n; x++) 
        for (int y = 1; y <= n; y++) {
            if (vis[x][y]) continue;
            if (!unite(x, y + n)) continue; 
            e[x].emplace_back(y + n, x, y), e[y + n].emplace_back(x, x, y);
        }
    for (int i = 1; i <= 2 * n; i++) 
        if (i == fa[i] && sl[i] != sr[i]) return cout << "No Solution\n", void();
    for (int i = 1; i <= 2 * n; i++) if (i == fa[i]) dfs(i, 0, -1, -1); 
    cout << "OK\n";
    for (int x = 1; x <= n; x++) for (int y = 1; y <= n; y++) cout << ans[x][y] << ' ';
    cout << '\n';
} 
```
