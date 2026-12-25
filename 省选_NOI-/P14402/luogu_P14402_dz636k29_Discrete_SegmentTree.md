### P14402 [JOISC 2016] 危险的滑冰 / Dangerous Skating
#### 题意简述

在一个 $R \times C$ 的网格溜冰场上，每次移动只能向东、西、南、北四个方向之一滑行，一直滑到前方遇到冰块的前一格才停下。每完成一次移动，**起点格子会变成冰块**。求从起点 $(r_1,c_1)$ 出发，最终恰好停在终点 $(r_2,c_2)$ 的最少移动次数；若无法到达则输出 `-1`。

#### 思路
考虑把每个可通行格子看作图中的一个节点，建图：

1. **滑行边**：从当前格沿某个方向滑到停下的格子，花费 $1$ 次移动，连一条边权为 $1$ 的有向边。
2. **相邻边**：从当前格停在相邻格。直接滑通常无法停在相邻格，需要先滑出去，再反向滑回来；由于起点已经变成冰块，反向滑回时会恰好停在相邻格，共花费 $2$ 次移动，因此对相邻可通行格连一条边权为 $2$ 的边。

建图后从起点到终点跑 Dijkstra 最短路即可。若不可达输出 `-1`。

当然，需要再连边之前预处理四个方向最近冰块的位置：

- `up[i][j]`：上方最近的冰块行号，向上滑停在 `up[i][j] + 1`；
- `down[i][j]`：下方最近的冰块行号，向下滑停在 `down[i][j] - 1`；
- `lb[i][j]`：左侧最近的冰块列号，向左滑停在 `lb[i][j] + 1`；
- `rb[i][j]`：右侧最近的冰块列号，向右滑停在 `rb[i][j] - 1`。

**注意：节点编号用 $(x-1) \times C + y$ 表示。**

#### 代码实现

```cpp
//代码经过DS润色
#include <bits/stdc++.h>
using namespace std;

const int N = 1010;
const int INF = 0x3f3f3f3f;

int R, C, r1, c1, r2, c2;
int up[N][N], down[N][N], lb[N][N], rb[N][N];
int dx[4] = {0, 1, 0, -1}; // 右、下、左、上
int dy[4] = {1, 0, -1, 0};
char mp[N][N];

int id(int x, int y) {
    return (x - 1) * C + y;
}

struct Edge {
    int v, w;
};

struct Node {
    int d, u;
    bool operator<(const Node &other) const {
        return d > other.d;
    }
};

vector<Edge> e[N * N];
int dis[N * N];
bool vis[N * N];

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    cin >> R >> C;
    for (int i = 1; i <= R; ++i)
        for (int j = 1; j <= C; ++j)
            cin >> mp[i][j];

    cin >> r1 >> c1;
    cin >> r2 >> c2;
    for (int j = 1; j <= C; ++j) {
        up[0][j] = 0;
        down[R + 1][j] = R + 1;
    }
    for (int i = 1; i <= R; ++i) {
        lb[i][0] = 0;
        rb[i][C + 1] = C + 1;
    }

    // 预处理每个格子向上方看最近的冰块行号
    for (int i = 1; i <= R; ++i) {
        for (int j = 1; j <= C; ++j) {
            if (mp[i][j] == '#') up[i][j] = i;
            else up[i][j] = up[i - 1][j];
        }
    }

    // 预处理每个格子向下方看最近的冰块行号
    for (int i = R; i >= 1; --i) {
        for (int j = 1; j <= C; ++j) {
            if (mp[i][j] == '#') down[i][j] = i;
            else down[i][j] = down[i + 1][j];
        }
    }

    // 预处理每个格子向左方看最近的冰块列号
    for (int i = 1; i <= R; ++i) {
        for (int j = 1; j <= C; ++j) {
            if (mp[i][j] == '#') lb[i][j] = j;
            else lb[i][j] = lb[i][j - 1];
        }
    }

    // 预处理每个格子向右方看最近的冰块列号
    for (int i = 1; i <= R; ++i) {
        for (int j = C; j >= 1; --j) {
            if (mp[i][j] == '#') rb[i][j] = j;
            else rb[i][j] = rb[i][j + 1];
        }
    }

    // 建图
    for (int x = 1; x <= R; ++x) {
        for (int y = 1; y <= C; ++y) {
            if (mp[x][y] == '#') continue;

            int u = id(x, y);

            // 1. 与上下左右相邻的可通行格连边权为 2 的边
            for (int d = 0; d < 4; ++d) {
                int nx = x + dx[d];
                int ny = y + dy[d];
                if (nx < 1 || nx > R || ny < 1 || ny > C) continue;
                if (mp[nx][ny] == '#') continue;
                e[u].push_back({id(nx, ny), 2});
            }

            // 2. 四个方向一次滑行到达的停点，边权为 1
            int ux = up[x][y] + 1, uy = y;
            int dx2 = down[x][y] - 1, dy2 = y;
            int lx = x, ly = lb[x][y] + 1;
            int rx = x, ry = rb[x][y] - 1;

            e[u].push_back({id(ux, uy), 1});
            e[u].push_back({id(dx2, dy2), 1});
            e[u].push_back({id(lx, ly), 1});
            e[u].push_back({id(rx, ry), 1});
        }
    }

    // Dijkstra 最短路
    int s = id(r1, c1);
    int t = id(r2, c2);

    memset(dis, 0x3f, sizeof(dis));
    dis[s] = 0;

    priority_queue<Node> pq;
    pq.push({0, s});

    while (!pq.empty()) {
        Node cur = pq.top();
        pq.pop();

        int u = cur.u;
        if (vis[u]) continue;
        vis[u] = true;

        for (auto &edge : e[u]) {
            int v = edge.v;
            int w = edge.w;
            if (dis[v] > dis[u] + w) {
                dis[v] = dis[u] + w;
                pq.push({dis[v], v});
            }
        }
    }

    if (dis[t] == INF) cout << -1 << '\n';
    else cout << dis[t] << '\n';

    return 0;
}
```

#### 复杂度

- 预处理四个方向最近冰块：$O(RC)$。
- 建图：每个可通行格最多连出 $4$ 条滑行边和 $4$ 条相邻边，总边数 $O(RC)$。
- Dijkstra 最短路：$O(RC \log(RC))$。
- 总时间复杂度：$O(RC \log(RC))$，空间复杂度 $O(RC)$。
