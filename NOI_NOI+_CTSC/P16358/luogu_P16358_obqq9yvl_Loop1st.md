考虑对于每行，把连续的 `#` 缩成一个点，相邻两行且有交的两段，在这两段对应的点之间连边。我们发现一个性质：最后会形成一棵树：因为如果有环，就会把这个环中间的水和外界隔开，不符合要求。

那么是一棵树就很好做了，可以树上倍增，但是注意到 $x, y$ 其实是独立的，我们对着横着的段建树，竖着的段也建一棵树，把两棵树的树上距离加一下即可。
```cpp
namespace Loop1st {
int n, Q;
char s[N][N];
struct Tree {
    int tot, idx, bel[N][N], dep[M], dfn[M], st[20][M];
    vector<int>e[M];
    int get(int x, int y) { return dfn[x] < dfn[y] ? x : y; }
    void dfs(int u, int fa) {
        dfn[u] = ++idx; st[0][idx] = fa;
        for (int v : e[u]) if (v != fa) dep[v] = dep[u] + 1, dfs(v, u);
    }
    int lca(int u, int v) {
        if (u == v) return u;
        u = dfn[u]; v = dfn[v];
        if (u > v) swap(u, v);
        int x = __lg(v - u++);
        return get(st[x][u], st[x][v - (1 << x) + 1]); 
    }
    int getdis(int u, int v) { return dep[u] + dep[v] - (dep[lca(u, v)] << 1); }
    int ask(int r1, int c1, int r2, int c2) {
        return getdis(bel[r1][c1], bel[r2][c2]);
    }
    void build() {
        for (int i = 1; i <= n; i++) {
            for (int j = 1; j <= n; j++) if (s[i][j] == '#') {
                tot++;
                while (s[i][j] == '#') {
                    if (s[i - 1][j] == '#' && (s[i - 1][j - 1] != '#' || s[i][j - 1] != '#')) {
                        int u = tot, v = bel[i - 1][j];
                        e[u].push_back(v);
                        e[v].push_back(u);
                    }
                    bel[i][j] = tot;
                    j++;
                }
            }
        }
        dfs(1, 0);
        for (int d = 1; d < 20; d++) for (int i = 1; i <= tot - (1 << d) + 1; i++) st[d][i] = get(st[d - 1][i], st[d - 1][i + (1 << d - 1)]);
    }
} t1, t2;
void Main(int tc) {
    cin >> n >> Q;
    for (int i = 1; i <= n; i++) cin >> (s[i] + 1);
    t1.build();
    for (int i = 1; i <= n; i++) for (int j = 1; j < i; j++) swap(s[i][j], s[j][i]);
    t2.build();
    while (Q--) {
        int r1, c1, r2, c2; cin >> r1 >> c1 >> r2 >> c2;
        cout << t1.ask(r1, c1, r2, c2) + t2.ask(c1, r1, c2, r2) << '\n';
    }
}

}
```
