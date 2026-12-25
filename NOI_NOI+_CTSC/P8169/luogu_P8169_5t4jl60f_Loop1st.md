记 `., o, S` 是安全的。
考虑根据当前已知信息求出可能的起点集合 $s$，因为 $|s| \le 60$ 所以可以用一个 `long long` 存下。然后考虑 bfs，只有对于当前所有可能的集合来说，相对位移为 $(i, j)$ 的点都是安全的才能走上去，不然不合法。然后考虑根据已知的视野来分裂 $s$，递归下去做，最多分裂 $|s|$ 次，bfs 时可以预处理然后 $\mathcal{O}(1)$ 判断，所以 bfs 是 $\mathcal{O}(nm)$ 的，总时间复杂度 $\mathcal{O}(nm|s|)$。

```cpp
namespace Loop1st {
const int D1[4][2] = {{-1, 0}, {1, 0}, {0, -1}, {0, 1}};
const int D2[9][2] = {{0, 0}, {-1, 0}, {1, 0}, {0, -1}, {0, 1}, {-1, -1}, {-1, 1}, {1, -1}, {1, 1}};
int n, m, S, sx[N], sy[N];
char str[N][N], d[N][N];
ll f[N][N], g[N][N][3]; // f[i][j]: 和 s 相对位移为 (i, j) 的点是非安全点的 s 集合，g[i][j][k]: 和 s 相对位移为 (i, j) 的点在视野中看到是 ./#/o 的 s 集合
bool vis[N][N], in[N][N]; // 是否访问过，是否在视野中
int solve(ll s) {
    memset(vis, 0, sizeof vis); memset(in, 0, sizeof in);
    queue<pii>q; q.push({D, D}); vis[D][D] = 1;
    while (!q.empty()) {
        auto [x, y] = q.front(); q.pop();
        for (int i = 0; i < 9; i++) {
            int xx = x + D2[i][0], yy = y + D2[i][1];
            if (xx < 1 || xx > M || yy < 1 || yy > M) continue;
            in[xx][yy] = 1;
        }
        for (int i = 0; i < 4; i++) {
            int xx = x + D1[i][0], yy = y + D1[i][1];
            if (xx < 1 || xx > M || yy < 1 || yy > M || vis[xx][yy] || (s & f[xx][yy])) continue;
            vis[xx][yy] = 1;
            q.push({xx, yy});
        }
    }
    for (int i = 1; i <= M; i++) for (int j = 1; j <= M; j++) if (in[i][j]) for (int k = 0; k < 3; k++) {
        ll t = s & g[i][j][k];
        if (t && t != s) return min(solve(t), solve(s ^ t));
    }
    int res = 0;
    for (int i = 1; i <= M; i++) for (int j = 1; j <= M; j++) if (vis[i][j] && (s & g[i][j][2]) == s) res++;
    return res;
}
void Main() {
    cin >> n >> m;
    for (int i = 1; i <= n; i++) {
        cin >> (str[i] + 1);
        for (int j = 1; j <= m; j++) if (str[i][j] == 'S') sx[S] = i, sy[S] = j, S++;
    }
    for (int k = 0; k < S; k++) {
        memset(d, 0, sizeof d);
        for (int i = 1; i <= n; i++) {
            for (int j = 1; j <= m; j++) {
                d[i - sx[k] + D][j - sy[k] + D] = str[i][j];
            }
        }
        for (int i = 1; i <= M; i++) {
            for (int j = 1; j <= M; j++) {
                if (d[i][j] == 'X' || d[i][j] == '#') f[i][j] |= 1ll << k;
                if (d[i][j] == '#') g[i][j][1] |= 1ll << k;
                else if (d[i][j] == 'o') g[i][j][2] |= 1ll << k;
                else if (d[i][j]) g[i][j][0] |= 1ll << k;
            }
        }
    }
    cout << solve((1ll << S) - 1) << '\n';
}

}
```
