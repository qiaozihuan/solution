先将网格图黑白染色，然后将相邻不同色的点连边，那么能密铺当且仅当这个二分图存在完美匹配。

由于一开始存在完美匹配，所以图中黑白点数相同，设都为 $k$ 个，因为删除两个点后不存在完美匹配，所以有两种情况：
1. 删除后黑白点数不同，那么删了两个同色点。
2. 删除后黑白点数相同，那么删了两个异色点。
情况 $1$ 的方案为 $2\binom{k}{2} = k(k-1)$，因为答案要和 $10^6$ 取 $\min$，所以可以认为 $k \le 1000$。

那么考虑情况 $2$，则删除后最大匹配 $< k - 1$，我们考虑删除 $u$ 和 $v$ 后的最大匹配如何变化：若删除后 $u$ 和 $v$ 的匹配点 $p_u, p_v$ 之间存在一条增广路，那么最大匹配会减少 $1$，因为删除后这些边的匹配状态都会翻转，否则的话无法找到一种方案使得 $p_u, p_v$ 重新匹配上，并且其它点也能匹配上，所以会减少 $2$。而满足这个条件的 $(u, v)$ 个数可以枚举 $u$ 然后 dfs 得到。

时间复杂度 $\mathcal{O}(nm + V)$，其中 $V = 10^6$。
```cpp
namespace Loop1st {
const int D[4][2] = {{-1, 0}, {1, 0}, {0, -1}, {0, 1}};
int n, m, tot, col[N], id[N][N], p[N], b[N], ok[N];
char s[N][N];
ll ans = 0;
vector<int>e[N];
bool match(int u) {
    for (int v : e[u]) if (!b[v]) {
        b[v] = 1;
        if (!p[v] || match(p[v])) {
            p[v] = u; p[u] = v;
            return 1;
        }
    }
    return 0;
}
void dfs(int u) {
    ok[u] = 1;
    for (int v : e[u]) if (!ok[p[v]]) dfs(p[v]);
}
void Main(int tc) {
    cin >> n >> m;
    for (int i = 1; i <= n; i++) {
        cin >> (s[i] + 1);
        for (int j = 1; j <= m; j++) if (s[i][j] != '#') {
            id[i][j] = ++tot;
            col[tot] = (i + j) & 1;
        }
    }
    int k = tot >> 1;
    ans = (ll)k * (k - 1);
    if (ans >= M) {
        ans = M;
        cout << ans << '\n';
        return ;
    }
    for (int i = 1; i <= n; i++) {
        for (int j = 1; j <= m; j++) if (s[i][j] != '#' && col[id[i][j]]) {
            for (int d = 0; d < 4; d++) {
                int x = i + D[d][0], y = j + D[d][1];
                if (x < 1 || x > n || y < 1 || y > m || s[x][y] == '#') continue;
                e[id[i][j]].push_back(id[x][y]);
                e[id[x][y]].push_back(id[i][j]);
            }
        }
    }
    for (int i = 1; i <= tot; i++) if (col[i]) {
        for (int j = 1; j <= tot; j++) b[j] = 0;
        match(i);
    }
    for (int i = 1; i <= tot; i++) if (col[i]) {
        for (int j = 1; j <= tot; j++) ok[j] = 0;
        dfs(p[i]);
        for (int j = 1; j <= tot; j++) ans += (!col[j] && !ok[j]);
        if (ans >= M) ans = M;
    }
    cout << ans << '\n';
}

}
```
