### 思路
首先第一眼看到这题，萌新首先想到的是以每个像素高度为变量，构建差分约束，但是这样有负边权，spfa 貌似被卡了，所以不行。

正解：先用并查集统计每个像素所属的物体。按照每个物品的下落高度为变量，构建差分约束：如果两个像素高度差为 $a$，则从下方像素所属物体向上方像素所属物体连边权为 $a$ 的边，这样可以保证上方物体至多比下方物体多下落 $a$ 格；如果一个高度为 $a$ 的像素下方没有任何其他像素，则从源点向它所属的物体连边权为 $a$ 的边，可以保证这个物体至多下落 $a$ 格。之后从源点开始跑 dijkstra 统计最短路即可。

### 代码

```cpp
// Problem: P5532 [CCO 2019] Sirtet
// Contest: Luogu
// URL: https://www.luogu.com.cn/problem/P5532
// Memory Limit: 500 MB
// Time Limit: 1500 ms
//
// Powered by CP Editor (https://cpeditor.org)

#include <bits/stdc++.h>
using namespace std;
int n, m;
int fa[1000005], sz[1000005];
string st[1000005];
bool vis[1000005];
int dis[1000005];
struct Edge {
  int v, w;
};
struct cmp {
  bool operator()(Edge a, Edge b) { return a.w > b.w; }
};
vector<Edge> e[1000005];
inline int id(int x, int y) { return (x - 1) * m + y; }
inline int getfa(int x) { return fa[x] == x ? x : fa[x] = getfa(fa[x]); }
inline void merge(int x, int y) {
  int fx = getfa(x), fy = getfa(y);
  if (fx != fy) {
    if (sz[fx] > sz[fy]) swap(fx, fy);
    fa[fx] = fy;
    sz[fy] += sz[fx];
  }
}
inline bool che(int x, int y) { return x >= 1 && x <= n && y >= 1 && y <= n; }
inline void ade(int x1, int y1, int x2, int y2, int w) {
  e[getfa(id(x1, y1))].push_back((Edge){getfa(id(x2, y2)), w});
}
void dijkstra(int x) {
  memset(dis, 0x3f, sizeof(dis));
  priority_queue<Edge, vector<Edge>, cmp> q;
  q.push((Edge){x, 0});
  dis[x] = 0;
  while (!q.empty()) {
    Edge now = q.top();
    q.pop();
    if (vis[now.v]) continue;
    vis[now.v] = true;
    for (auto [v, w] : e[now.v]) {
      if (now.w + w < dis[v]) {
        dis[v] = now.w + w;
        if (!vis[v]) q.push((Edge){v, dis[v]});
      }
    }
  }
}
vector<char> ans[1000005];
int main() {
  cin >> n >> m;
  for (int i = 1; i <= n; i++) {
    st[i] += " ";
    for (int j = 1; j <= m; j++) {
      char c;
      cin >> c;
      st[i] += c;
    }
  }
  for (int i = 1; i <= n * m; i++) {
    fa[i] = i;
    sz[i] = 1;
  }
  for (int i = 1; i <= n; i++)
    for (int j = 1; j <= m; j++) {
      if (st[i][j] != '#') continue;
      if (i > 1 && st[i - 1][j] == '#') merge(id(i, j), id(i - 1, j));
      if (i < n && st[i + 1][j] == '#') merge(id(i, j), id(i + 1, j));
      if (j > 1 && st[i][j - 1] == '#') merge(id(i, j), id(i, j - 1));
      if (j < n && st[i][j + 1] == '#') merge(id(i, j), id(i, j + 1));
    }
  for (int j = 1; j <= m; j++) {
    int l = 0;
    for (int i = 1; i <= n; i++) {
      if (st[i][j] == '#') {
        if (l) ade(i, j, l, j, i - l - 1);
        l = i;
      }
    }
    if (l) ade(1, 0, l, j, n - l);
  }
  dijkstra(0);
  for (int i = 1; i <= n; i++) ans[i].resize(m + 1);
  for (int i = 1; i <= n; i++)
    for (int j = 1; j <= m; j++)
      if (st[i][j] == '#') ans[i + dis[getfa(id(i, j))]][j] = '#';
  for (int i = 1; i <= n; i++) {
    for (int j = 1; j <= m; j++) {
      if (ans[i][j] != '#') ans[i][j] = '.';
      cout << ans[i][j];
    }
    cout << endl;
  }
}
```
