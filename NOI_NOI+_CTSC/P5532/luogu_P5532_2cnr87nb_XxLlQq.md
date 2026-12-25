## Solution
本题采用图论差分约束建模。
需要将网格中的连通块作为整体处理，每个连通块的下落距离仅受其下方连通块限制。

逐列考察，记连通块 $i$ 可下降的格子数为 $dis_i$。
若上方连通块 $i$ 的 `#` 与下方连通块 $j$ 的 `#` 之间间隔 $t$ 个 `.`，得到约束：
$$dis_i \le dis_j + t$$
含义：连通块 $i$ 的下落距离受下方连通块 $j$ 限制。

为处理地面边界约束，在第 $n+1$ 行增设一行全为 `#` 的虚拟行，避免块无限下落。

解题步骤：
1. $\text{BFS}$ 找出所有连通块，给每个格子标记所属连通块编号。
2. 每列从下往上倒序扫描，建立差分约束系统的有向边。
3. 跑最短路求出每个连通块最大可下降行数。
4. 根据 $dis$ 数组把字符回填网格并输出。

## Code
```cpp
#include<algorithm>
#include<iostream>
#include<iomanip>
#include<cstring>
#include<cstdio>
#include<string>
#include<vector>
#include<queue>
#include<map>
using namespace std;

const int N = 2000005;
int n, m, tot, dis[N];
int fa[N], vis[N];
int dx[4] = {0, 1, -1, 0};
int dy[4] = {1, 0, 0, -1};

string s[N];
string prt[N];

struct edge {
    int x, y;
};
queue<edge> q11;
vector<edge> e[N];
priority_queue<edge> q;

int get_pos(int x, int y) {
    return (x - 1) * m + y;
}

bool operator <(edge hh, edge mm) {
    return hh.y > mm.y;
}

void dj() {
    memset(vis, 0, sizeof(vis));
    memset(dis, 0x3f, sizeof(dis));
    dis[tot] = 0;
    q.push({tot, 0});
    while(!q.empty()) {
        int u = q.top().x;
        q.pop();
        if(vis[u]) continue;
        vis[u] = 1;
        for(auto v : e[u]) {
            int vv = v.x, ww = v.y;
            if(dis[vv] < dis[u] + ww) continue;
            dis[vv] = dis[u] + ww;
            q.push({vv, dis[vv]});
        }
    }
}

void bfs(int x1, int y1) {
    q11.push({x1, y1});
    fa[get_pos(x1, y1)] = ++tot;
    while(!q11.empty()) {
        edge u = q11.front();
        q11.pop();
        int x = u.x, y = u.y;
        if(vis[get_pos(x, y)]) continue;
        vis[get_pos(x, y)] = 1;
        for(int i = 0; i <= 3; i++) {
            int xx = x + dx[i], yy = y + dy[i];
            if(xx == 0 || yy == 0 || xx == n + 1 || yy == m + 1) continue;
            if(s[xx][yy] == '.' || vis[get_pos(xx, yy)]) continue;
            fa[get_pos(xx, yy)] = tot;
            q11.push({xx, yy});
        }
    }
}

signed main() {
    ios::sync_with_stdio(0);
    cin.tie(0), cout.tie(0);
    cin >> n >> m;
    for(int i = 1; i <= n; i++) cin >> s[i];
    for(int i = 1; i <= n; i++) s[i] = " " + s[i];
    s[n + 1] = string(m + 2, '#');

    for(int i = 1; i <= n; i++) prt[i].resize(m + 1, '.');

    for(int i = 1; i <= n; i++) {
        for(int j = 1; j <= m; j++) {
            if(vis[get_pos(i, j)] || s[i][j] == '.') continue;
            bfs(i, j);
        }
    }
    tot++;
    for(int i = 1; i <= m; i++) fa[get_pos(n + 1, i)] = tot;

    for(int i = 1; i <= m; i++) {
        int pre = n + 1;
        for(int j = n; j >= 1; j--) {
            if(s[j][i] == '.') continue;
            int v = fa[get_pos(j, i)];
            int u = fa[get_pos(pre, i)];
            if(u == v) {
                pre = j;
                continue;
            }
            e[u].push_back({v, pre - j - 1});
            pre = j;
        }
    }

    dj();
    int minn = 1000000;
    for(int i = 1; i <= tot; i++) minn = min(minn, dis[i]);
    for(int i = 1; i <= tot; i++) dis[i] -= minn;
    for(int i = 1; i <= tot; i++) if(dis[i] > n) dis[i] = 0;

    for(int i = 1; i <= m; i++) {
        for(int j = n; j >= 1; j--) {
            if(s[j][i] == '#') {
                prt[j + dis[fa[get_pos(j, i)]]][i] = s[j][i];
            }
        }
    }

    for(int i = 1; i <= n; i++) {
        for(int j = 1; j <= m; j++) cout << prt[i][j];
        cout << '\n';
    }
    return 0;
}
