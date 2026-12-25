### 分析

一个空格子最多被两种方式覆盖，一种是水平覆盖，一种是竖直覆盖，多了的话，根据「光路可逆」，炮台就会互相攻击。

所以，可以预处理出每个空格子对应的炮台。

由于一个空格子最多被两种方式覆盖，而且是「或」的关系，所以考虑 2-SAT 算法。

将每个炮台拆成两个点，一个点表示状态 $0$，即竖直覆盖，另一个点表示状态 $1$，即水平覆盖。

**下文中约定：${\neg1=0,\neg0=1}$**。

然后枚举所有空格子。分两种情况：

1. 若该格子只可能被一个炮台以一种状态 $k$ 覆盖（其中 $k\in\{0,1\}$），就找到那个炮台，然后连一条边 $\neg k\to k$。表示：若是选 $\neg k$，则推出也要选 $k$，显然矛盾。所以这样连边就相当于跑 2-SAT 时必须选方式 $k$。

2. 若该格子能以两种方式 $k_1,k_2$ 覆盖，那么找到对应的炮台，连两条边，$\neg k_1\to k_2$ 和 $\neg k_2\to k_1$，表示 $k_1,k_2$ 至少要选择一个。

解决了空格子的问题后，再枚举所有炮台：

若发现炮台的 $k$ 状态不能选，则连一条边 $k\to \neg k$，同样表示必须选方式 $\neg k$。若两种状态都不能选，就判无解。

细节见代码：

```cpp
#include <cstdio>
#include <cstring>
#include <iostream>
using namespace std;
const int MAXN = 55, N = 1e4 + 10, M = 2e4 + 10;
int T, n, m, top[MAXN][MAXN];
// top 表示每个空格子已经搜到的对应的炮台个数。
char a[MAXN][MAXN];
// a 表示地图。
bool st[MAXN][MAXN][2];
// st 中 true 表示炮台不能选的状态。
struct Vis {
    int x, y, k;
} vis[MAXN][MAXN][2];
// vis 表示每个空格子已经搜到的对应的炮台的坐标和状态。
int h[M], e[M], ne[M], idx;
int low[M], dfn[M], ts, stk[M], ins[M], stktop, cnt, id[M];
// 建图用数组和 2-SAT 用数组。
struct Pos {
    int x, y;
    Pos operator+(Pos t)
    {
        return (Pos) { x + t.x, y + t.y };
    }
} dlt[4] = { (Pos) { -1, 0 }, (Pos) { 0, 1 }, (Pos) { 1, 0 }, (Pos) { 0, -1 } };
void add(int a, int b)
{
    e[idx] = b, ne[idx] = h[a], h[a] = idx++;
}
void tarjan(int u)
{
    low[u] = dfn[u] = ++ts;
    stk[++stktop] = u, ins[u] = true;
    for (int i = h[u]; ~i; i = ne[i]) {
        int v = e[i];
        if (!dfn[v]) {
            tarjan(v), low[u] = min(low[u], low[v]);
        } else if (ins[v]) {
            low[u] = min(low[u], dfn[v]);
        }
    }
    if (low[u] == dfn[u]) {
        cnt++;
        do {
            id[u] = cnt;
            u = stk[stktop];
            stktop--;
            ins[u] = false;
        } while (low[u] != dfn[u]);
    }
}
int main()
{
    ios::sync_with_stdio(false);
    cin.tie(0), cout.tie(0);
    cin >> T;
    while (T--) {
        memset(st, false, sizeof st);
        memset(top, 0, sizeof top);
        memset(h, -1, sizeof h);
        memset(ins, false, sizeof ins);
        memset(id, 0, sizeof id);
        memset(dfn, 0, sizeof dfn);
        memset(low, 0, sizeof low);
        idx = ts = stktop = cnt = 0;
        cin >> n >> m;
        for (int i = 1; i <= n; i++)
            cin >> (a[i] + 1);
        for (int i = 1; i <= n; i++) {
            for (int j = 1; j <= m; j++) {
                if (a[i][j] != '-' && a[i][j] != '|')
                    continue;
                for (int k = 0; k < 4; k++) { // 这一段搜了两遍，第一遍求 st，第二遍求 vis。
                    if (st[i][j][k % 2])
                        continue;
                    int dir = k;
                    Pos now = { i, j };
                    now = now + dlt[dir];
                    while (1) {
                        int x = now.x, y = now.y;
                        if (x < 1 || y < 1 || x > n || y > m || a[x][y] == '#') {
                            break;
                        } else if (a[x][y] == '-' || a[x][y] == '|') {
                            st[i][j][k % 2] = true;
                            break;
                        } else if (a[x][y] == '/') {
                            dir ^= 1;
                        } else if (a[x][y] == '\\') {
                            dir ^= 3;
                        }
                        now = now + dlt[dir];
                    }
                }
                for (int k = 0; k < 4; k++) {
                    if (st[i][j][k % 2])
                        continue;
                    int dir = k;
                    Pos now = { i, j };
                    now = now + dlt[dir];
                    while (1) {
                        int x = now.x, y = now.y;
                        if (x < 1 || y < 1 || x > n || y > m || a[x][y] == '#') {
                            break;
                        } else if (a[x][y] == '-' || a[x][y] == '|') {
                            break;
                        } else if (a[x][y] == '/') {
                            dir ^= 1;
                        } else if (a[x][y] == '\\') {
                            dir ^= 3;
                        } else if (a[x][y] == '.') {
                            vis[x][y][top[x][y]++] = (Vis) { i, j, k % 2 };
                        }
                        now = now + dlt[dir];
                    }
                }
            }
        }
        for (int i = 1; i <= n; i++) { // 建图。
            for (int j = 1; j <= m; j++) {
                if (a[i][j] == '.') {
                    if (!top[i][j])
                        goto imp;
                    if (top[i][j] == 1) {
                        auto t = vis[i][j][0];
                        add(t.x * m + t.y + (!t.k) * N, t.x * m + t.y + t.k * N);
                    } else {
                        auto p = vis[i][j][0], q = vis[i][j][1];
                        add(p.x * m + p.y + (!p.k) * N, q.x * m + q.y + q.k * N);
                        add(q.x * m + q.y + (!q.k) * N, p.x * m + p.y + p.k * N);
                    }
                } else if ((a[i][j] == '-' || a[i][j] == '|') && st[i][j][0] && st[i][j][1])
                    goto imp;
            }
        }
        for (int i = 1; i <= n; i++) {
            for (int j = 1; j <= m; j++) {
                if (a[i][j] == '-' || a[i][j] == '|') {
                    if (st[i][j][0])
                        add(i * m + j, i * m + j + N);
                    else if (st[i][j][1]) {
                        add(i * m + j + N, i * m + j);
                    }
                }
            }
        }
        for (int i = 1; i <= n; i++) {
            for (int j = 1; j <= m; j++) {
                if (a[i][j] == '-' || a[i][j] == '|') {
                    if (!dfn[i * m + j])
                        tarjan(i * m + j);
                    if (!dfn[i * m + j + N])
                        tarjan(i * m + j + N);
                }
            }
        }
        for (int i = 1; i <= n; i++) {
            for (int j = 1; j <= m; j++) {
                if (a[i][j] == '-' || a[i][j] == '|') {
                    if (id[i * m + j] == id[i * m + j + N])
                        goto imp;
                }
            }
        }
        cout << "POSSIBLE" << endl;
        for (int i = 1; i <= n; i++) {
            for (int j = 1; j <= m; j++) {
                if (a[i][j] == '-' || a[i][j] == '|') {
                    cout << (id[i * m + j] < id[i * m + j + N] ? '|' : '-');
                } else
                    cout << a[i][j];
            }
            cout << endl;
        }
        continue;
    imp:
        cout << "IMPOSSIBLE" << endl;
    }
    return 0;
}
```
