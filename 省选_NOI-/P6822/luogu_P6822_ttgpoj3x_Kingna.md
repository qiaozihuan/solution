### P6822 [PA 2012 Finals] Tax

考虑加上 $\max$ 之后比不加 $\max$ 的路径多算的贡献：对于一个点的入边边权 $w_1$ 小于出边边权 $w_2$，那么额外增加 $w_2-w_1$，否则为 $0$。

那么直接将一条边拆成入边和出边，首先出边和入边连一条边权为 $w$ 的边。再遍历每个点 $u$ 的所有相邻边，枚举连向 $u$ 的边 $w_1$ 和连出 $u$ 的边 $w_2$，$w_1$ 向 $w_2$ 连一条边权 $\max(w_2-w_1,0)$ 的边，直接连有 $O(n^2)$ 条。但实际上将出边边权排序后，相邻两个连一条边权为 $w_{i+1}-w_i$ 的边即可。

::::info[]
```cpp
#include <bits/stdc++.h>
using namespace std;

#define int long long
#define PII pair<int, int>
#define _for(i, a, b) for (int i = (a); i <= (b); i++)
#define _pfor(i, a, b) for (int i = (a); i >= (b); i--)

const int N = 4e5 + 5;

int n, m, dist[N], st[N];
vector<PII> G[N];
vector<PII> tmp[N];

void dijstra(int s) {
  memset(dist, 0x3f, sizeof dist);
  memset(st, 0, sizeof st);
  priority_queue<PII, vector<PII>, greater<PII> > q;
  q.push({0, s}); dist[s] = 0;
  while (q.size()) {
    int u = q.top().second; q.pop();
    if (st[u]) continue;
    st[u] = 1; 
    for (auto e : G[u]) {
      int v = e.first, w = e.second;
      if (dist[v] > dist[u] + w) {
        dist[v] = dist[u] + w;
        q.push({dist[v], v});
      }
    }
  }
}

signed main() {
  cin >> n >> m;
  _for(i, 1, m) {
    int u, v, w;
    cin >> u >> v >> w;
    G[2 * i - 1].push_back({2 * i, w});
    G[2 * i].push_back({2 * i - 1, w});
    tmp[u].push_back({w, 2 * i - 1});
    tmp[v].push_back({w, 2 * i});
    if (u == 1) G[0].push_back({2 * i - 1, w});
    if (v == 1) G[0].push_back({2 * i, w});
    if (u == n) G[2 * i - 1].push_back({2 * m + 1, 0});
    if (v == n) G[2 * i].push_back({2 * m + 1, 0}); 
  }
  _for(i, 1, n) {
    int sz = tmp[i].size();
    sort(tmp[i].begin(), tmp[i].end());
    _for(j, 0, sz - 2) {
      G[tmp[i][j].second].push_back({tmp[i][j + 1].second, tmp[i][j + 1].first - tmp[i][j].first});
      G[tmp[i][j + 1].second].push_back({tmp[i][j].second, 0});
    }
  }
  dijstra(0);
  cout << dist[2 * m + 1] << endl;
}
```
