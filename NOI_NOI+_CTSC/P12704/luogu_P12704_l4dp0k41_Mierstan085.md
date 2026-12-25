巧妙图论题。

我们盯一下“每个格子只有一个禁止方向”的条件看了半天，可以想到这其实是在网格上画了一堆单向墙，然后可达性就变成了墙内墙外的故事。

感谢出题人提供这么优美的性质，赞美出题人。

### 结论 1：不可达

**定义：墙**  
我们定义，再相邻格子之间，禁止移动的方向刚好堵住了的一条边为一堵“墙”。具体地：

- 横向边：格子 $(i,j)$ 和 $(i,j+1)$ 之间，若 $(i,j)$ 是 `R` 或者 $(i,j+1)$ 是 `L`，则这道竖线是墙。
- 纵向边：格子 $(i,j)$ 和 $(i+1,j)$ 之间，若 $(i,j)$ 是 `D` 或者 $(i+1,j)$ 是 `U`，则这道横线是墙。

**定义：合法矩形：**  我们称，若一个矩形区域 $R=[x_1,x_2]\times[y_1,y_2]$，若它的四条边界（四个角可以不管）全是墙，而且方向一致：
- 上边界是 `D` 墙（阻止向下），
- 下边界是 `U` 墙（阻止向上），
- 左边界是 `R` 墙（阻止向右），
- 右边界是 `L` 墙（阻止向左），

称它是一个合法矩形。

**结论：**  $s$ 不能到达 $t$，当且仅当存在一个合法矩形 $R$，使得 $t\in R$ 且 $s\notin R$。

**证明** 是困难的：

- **充分性**：若存在这样的矩形 $R$，那么矩形内部的人想出去，就要跨过某条边界墙，而墙的方向恰好禁止从内部往外走（比如上边界全是 `D` 墙，那么内部格子向下走时会撞墙）。于是矩形外部的人同样无法进入内部。既然 $s$ 在外面，$t$ 在里面，$s$ 当然永远到不了 $t$。$\square$

- **必要性**：若 $s$ 不能到达 $t$，那么从 $s$ 出发走不到的点集会形成一个“无法跨越的边界”。取最靠近可达区域的那一层墙，我们断言它一定是一个合法矩形。  
假设它不是矩形，比如有一个内凹的拐角：那这个拐角处的格子只能有一个禁止方向，也就是只有一面有墙。从可达区域出发的人就能从另外三个方向溜进去，矛盾。所以边界只能是凸的，且四四方方，即矩形。

 
再检查四条边的墙的方向：若某条边上出现了不一致的墙（比如上边界混入了一个 `U` 墙），那在混合处就会出现一个“缺口”，人就可以穿过。因此每条边的墙方向必须统一，正好是我们定义的那四种。所以这个边界就是一个合法矩形，且 $t$ 在内部、$s$ 在外部。$\square$

### 结论 2：合法矩形之间的关系

**任意两个不同的合法矩形，要么一个完全包含另一个，要么互不相交，不可能部分重叠。**

**证明** 也是困难的：设它们相交但不包含，那么在交叠的区域边界会出现一条边，其同时属于两个矩形的边界，如既是甲的上边界又是乙的下边界。但上边界必须是 `D` 墙，下边界必须是 `U` 墙，同一段墙不可能既是 `D` 又是 `U`，冲突。因此不可能。$\square$

这样一来，所有包含 $t$ 的合法矩形就排成了一个嵌套的套娃。其中最小的那个，记作 $R(t)$，就是紧贴着 $t$ 的那一层“牢笼”。

**推论**：$s$ 能到达 $t$ 当且仅当 $s$ 在 $R(t)$ 里面。  

因为若 $s$ 在 $R(t)$ 内，但假设走不到 $t$，则会有一个更小的合法矩形把 $t$ 包住而把 $s$ 排除，违背 $R(t)$ 的最小性；若 $s$ 在外面，那 $R(t)$ 本身就是那堵隔开它们的墙，充分性已经保证走不到。

### 结论 3：用反图求 $R(t)$

把原图的边全部反过来得到反图。容易发现：在反图上从 $t$ 出发能走到的所有点，恰好拼成 $R(t)$ 内部的点集。  
直观理解：原图里矩形内部的人出不去，反过来就是外面的人进不来，所以 $t$ 在反图上能到达的范围就刚好被锁在矩形内部。严格证明可以用墙的单向性说明。

于是问题变成：对于每个询问，求 $t$ 在反图上的可达点集的包围盒，再看 $s$ 在不在里面。

### 算法实现

1. **建原图**：每个格子向非禁止方向且不越界的相邻格子连有向边。
2. **Tarjan 缩点**：求出所有强连通分量，顺便记下每个 SCC 内部点的最小/最大行列，作为初始包围盒。
3. **构建 DAG 并做拓扑 DP**：原图中，若 SCC $u$ 能走到 SCC $v$，就连边 $u\to v$。然后按拓扑序把前驱的包围盒合并到后继去。这样最终每个 SCC 的包围盒就变成了“原图中能到达该 SCC 的所有点”的包围盒。根据结论 3 的对称性，这也就是 $t$ 所在 SCC 的 $R(t)$。
4. **回答询问**：对每个 $(s,t)$，设 $t$ 的 SCC 编号为 $c$，检查 $s$ 的行列是否落在 $c$ 的包围盒内，输出 `1/0`。

时间复杂度 $\mathcal{O}(nm+q)$，空间也是 $\mathcal{O}(nm)$，足以通过最大数据。

这题把方向转化为墙体真太妙了。

### 参考代码

```cpp
#include <bits/stdc++.h>
using namespace std;

const int N = 1505, M = N * N;

int n, m, q, seed;
char a[N][N];
vector<int> g[M];
int dfn[M], low[M], tot, stk[M], tp, scc[M], cnt;
bool inS[M];
int xl[M], xr[M], yl[M], yr[M];
vector<int> dag[M];
int deg[M];
char ans[M];

mt19937_64 R;
void init_rand(int s) { R = mt19937_64(s); }
int get(int l, int r) { uniform_int_distribution<int> d(l, r); return d(R); }

inline int id(int i, int j) { return (i - 1) * m + j; }

void build() {
    for (int i = 1; i <= n; ++i)
        for (int j = 1; j <= m; ++j) {
            int u = id(i, j);
            if (a[i][j] != 'U' && i > 1) g[u].push_back(id(i - 1, j));
            if (a[i][j] != 'D' && i < n) g[u].push_back(id(i + 1, j));
            if (a[i][j] != 'L' && j > 1) g[u].push_back(id(i, j - 1));
            if (a[i][j] != 'R' && j < m) g[u].push_back(id(i, j + 1));
        }
}

void tarjan(int u) {
    dfn[u] = low[u] = ++tot;
    stk[++tp] = u; inS[u] = 1;
    for (int v : g[u]) {
        if (!dfn[v]) {
            tarjan(v);
            low[u] = min(low[u], low[v]);
        } else if (inS[v]) low[u] = min(low[u], dfn[v]);
    }
    if (low[u] == dfn[u]) {
        ++cnt;
        xl[cnt] = yl[cnt] = 1e9;
        xr[cnt] = yr[cnt] = -1e9;
        int v;
        do {
            v = stk[tp--]; inS[v] = 0; scc[v] = cnt;
            int x = (v - 1) / m + 1, y = (v - 1) % m + 1;
            xl[cnt] = min(xl[cnt], x); xr[cnt] = max(xr[cnt], x);
            yl[cnt] = min(yl[cnt], y); yr[cnt] = max(yr[cnt], y);
        } while (v != u);
    }
}

void topo() {
    for (int u = 1; u <= n * m; ++u)
        for (int v : g[u]) {
            int su = scc[u], sv = scc[v];
            if (su != sv) dag[su].push_back(sv), ++deg[sv];
        }
    queue<int> qq;
    for (int i = 1; i <= cnt; ++i) if (!deg[i]) qq.push(i);
    while (!qq.empty()) {
        int u = qq.front(); qq.pop();
        for (int v : dag[u]) {
            xl[v] = min(xl[v], xl[u]); xr[v] = max(xr[v], xr[u]);
            yl[v] = min(yl[v], yl[u]); yr[v] = max(yr[v], yr[u]);
            if (--deg[v] == 0) qq.push(v);
        }
    }
}

int main() {
    ios::sync_with_stdio(false); cin.tie(0);
    cin >> n >> m >> q >> seed;
    for (int i = 1; i <= n; ++i)
        for (int j = 1; j <= m; ++j)
            cin >> a[i][j];

    int qsx[M] = {0}, qsy[M] = {0}, qtx[M] = {0}, qty[M] = {0};
    cin >> ws;
    if (cin.peek() != EOF && isdigit(cin.peek())) {
        for (int i = 0; i < q; ++i) cin >> qsx[i] >> qsy[i] >> qtx[i] >> qty[i];
    } else {
        init_rand(seed);
        for (int i = 0; i < q; ++i) {
            qsx[i] = get(1, n); qsy[i] = get(1, m);
            qtx[i] = get(1, n); qty[i] = get(1, m);
        }
    }

    build();
    int total = n * m;
    for (int i = 1; i <= total; ++i) if (!dfn[i]) tarjan(i);
    topo();

    for (int i = 0; i < q; ++i) {
        int t_scc = scc[id(qtx[i], qty[i])];
        if (xl[t_scc] <= qsx[i] && qsx[i] <= xr[t_scc] &&
            yl[t_scc] <= qsy[i] && qsy[i] <= yr[t_scc])
            ans[i] = '1';
        else ans[i] = '0';
    }
    for (int i = 0; i < q; ++i) cout << ans[i];
    cout << '\n';
    return 0;
}
```
