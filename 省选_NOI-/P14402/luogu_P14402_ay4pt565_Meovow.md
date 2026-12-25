## [题目传送门](https://www.luogu.com.cn/problem/P14402)

### Description

给你一个矩阵还有不能到达的障碍点，每次出发的地方在出发后会变为障碍点，其中每次出发会一直往前滑，知道撞到冰块为止，问你从一个点到另外一个点的最短路。

### Solution

我们尝试模拟一下滑冰的过程。

首先很显然，从 $(x, y)$ 可以花费一步滑到它上下左右四个方向之中任意方向的冰块的前面一个。

你要是想从 $(x, y)$ 滑到 $(x, y - 1)$，那么此时你可以先滑动到它左边第一个冰块的右边，然后 $(x, y)$ 就会有一个冰块，那么我们再滑回来，就可以到 $(x, y - 1)$ 了。花费两步。剩下三个方向同理。

那么对于任意一个点，可以连出 $8$ 条双向边。

剩下的就是跑 Dijkstra 了。

:::success[AC code]
```cpp
#include <bits/stdc++.h>
#define int long long

using namespace std;

int dx[] = {0, 0, -1, 1};
int dy[] = {-1, 1, 0, 0};

const int N = 1005;

struct Node {
    int x, y, w;
    bool operator <(const Node &i) const {
        return w > i.w;
    }
};

int n, m, sx, sy, tx, ty, ans = LLONG_MAX, dist[N][N];
int Up[N][N], Dn[N][N], Lt[N][N], Rt[N][N];
char c[N][N];

void init() {
    for (int i = 1; i <= n; i++) {
        Lt[i][1] = 0; 
        for (int j = 2; j <= m; j++) {
            if (c[i][j] == '#') {
                Lt[i][j] = 0;
            } else if (c[i][j - 1] == '#') {
                Lt[i][j] = 0;
            } else {
                Lt[i][j] = Lt[i][j - 1] + 1;
            }
        }
        Rt[i][m] = 0;
        for (int j = m - 1; j >= 1; j--) {
            if (c[i][j] == '#') {
                Rt[i][j] = 0;
            } else if (c[i][j + 1] == '#') {
                Rt[i][j] = 0;
            } else {
                Rt[i][j] = Rt[i][j + 1] + 1;
            }
        }
    }
    for (int j = 1; j <= m; j++) {
        Up[1][j] = 0;
        for (int i = 2; i <= n; i++) {
            if (c[i][j] == '#') {
                Up[i][j] = 0;
            } else if (c[i - 1][j] == '#') {
                Up[i][j] = 0;
            } else {
                Up[i][j] = Up[i - 1][j] + 1;
            }
        }
        Dn[n][j] = 0;
        for (int i = n - 1; i >= 1; i--) {
            if (c[i][j] == '#') {
                Dn[i][j] = 0;
            } else if (c[i + 1][j] == '#') {
                Dn[i][j] = 0;
            } else {
                Dn[i][j] = Dn[i + 1][j] + 1;
            }
        }
    }
}

void slip(int k, int &x, int &y) {
    if (k == 0) { 
        if (Lt[x][y] > 0) {
        	y -= Lt[x][y];
		} else { 
			x = -1, y = -1; 
		}
    } else if (k == 1) { 
        if (Rt[x][y] > 0) {
            y += Rt[x][y];
        } else { 
            x = -1, y = -1; 
        }
    } else if (k == 2) {
        if (Up[x][y] > 0) {
            x -= Up[x][y];
        } else { 
            x = -1, y = -1; 
        }
    } else {
        if (Dn[x][y] > 0) {
            x += Dn[x][y];
        } else { 
            x = -1, y = -1; 
        }
    }
}

void Dijkstra() {
    priority_queue<Node> q;
    q.push({sx, sy, 0});
    while (!q.empty()) {
        Node it = q.top();
        q.pop();
        int x = it.x, y = it.y, dis = it.w;
        if (x == tx && y == ty) {
            ans = min(ans, dis);
            return;
        }
        for (int i = 0; i < 4; i++) {
            int nx = x + dx[i], ny = y + dy[i];
            if (nx < 1 || nx > n || ny < 1 || ny > m || c[nx][ny] == '#') continue;
            if (dist[nx][ny] > dist[x][y] + 2) {
                dist[nx][ny] = dist[x][y] + 2;
                q.push({nx, ny, dist[nx][ny]});
            }
        }
        for (int k = 0; k < 4; k++) {
            int nx = x, ny = y;
            slip(k, nx, ny);
            if (nx == -1 || nx < 1 || nx > n || ny < 1 || ny > m || c[nx][ny] == '#') continue;
            if (dist[nx][ny] > dist[x][y] + 1) {
                dist[nx][ny] = dist[x][y] + 1;
                q.push({nx, ny, dist[nx][ny]});
            }
        }
    }
}

signed main() {
    ios::sync_with_stdio(false);
    cin.tie(0), cout.tie(0);
    cin >> n >> m;
    for (int i = 1; i <= n; i++) {
        for (int j = 1; j <= m; j++) {
            cin >> c[i][j];
        }
    }
    cin >> sx >> sy >> tx >> ty;
    init();
    memset(dist, 0x3f, sizeof dist);
    dist[sx][sy] = 0;
    Dijkstra();
    cout << (ans == LLONG_MAX ? -1 : ans);
    return 0;
}
```
:::
