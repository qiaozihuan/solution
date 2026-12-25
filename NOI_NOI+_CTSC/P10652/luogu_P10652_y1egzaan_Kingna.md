首先满足总长度最小的情况下，求出路径上相邻两个换乘点间火车上距离的平方和最大。那么先将最短路图建出来，我们在最短路图上求第二问答案。

最短路图上，定义 $f_i$ 表示 $1\sim i$ 的最大值。转移有 $f_i=f_j+(d_j-d_i)^2$，其中 $d_i$ 表示 $1\sim i$ 的最短路长度，且 $i,j$ 在同一轨道上。

具体的，我们在最短路图上对轨道进行重新编号。如何操作？因为题目给我们的是一条完整的路径，因为有些边不在最短路图上则会被删掉，则完整的路径会分散成小块。对这些小块进行重新编号即可。

然后对于每一种编号维护一个李超树进行 dp 即可。需要动态开点。

```cpp
#include <bits/stdc++.h>
using namespace std;

#define PII pair<int, int>
#define _for(i, a, b) for (int i = (a); i <= (b); i++)
#define _pfor(i, a, b) for (int i = (a); i >= (b); i--)
#define int long long

const int N = 2e6 + 5;

int n, m, re[N], dist[N], st[N], din[N], f[N], idx;
vector<int> path;
vector<PII> G[N], nG[N];

struct node {
  int u, v, w;
};
vector<node> tr[N], TR[N];

void dijstra(int s) {
  memset(dist, 0x3f, sizeof dist); dist[1] = 0;
  memset(st, 0, sizeof st);
  priority_queue<PII, vector<PII>, greater<PII>> q;
  q.push({0, s});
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

int root[N];

struct lc {
  struct edge {
    int k, b;
  }ed[N];
  int cnt = 0, lcnt = 0, tr[N << 3], ls[N << 3], rs[N << 3];
  void init() {
    fill(tr + 1, tr + cnt + 1, 0); fill(ls + 1, ls + cnt + 1, 0);
    fill(rs + 1, rs + cnt + 1, 0); cnt = lcnt = 0;
  }
  int calc(int num, int x) {
    if (num == 0) return -2e18;
    return 1ll * ed[num].k * x + ed[num].b;
  } 
  void modify(int num, int l, int r, int &p) {
    if (!p) p = ++cnt;
    int mid = (l + r) >> 1;
    if (calc(num, mid) > calc(tr[p], mid)) swap(num, tr[p]);
    if (calc(num, l) > calc(tr[p], l)) modify(num, l, mid, ls[p]);
    if (calc(num, r) > calc(tr[p], r)) modify(num, mid + 1, r, rs[p]);
  }
  void insert(int k, int b, int c) { 
    ed[++lcnt] = {k, b};
    modify(lcnt, 0, 1e9, root[c]);
  }
  long long query(int x, int l, int r, int p) {
    if (x < l || r < x || !p) return -2e18;
    long long mid = (l + r) >> 1, sum = calc(tr[p], x);
    if (l == r) return sum;
    return max({sum, query(x, l, mid, ls[p]), query(x, mid + 1, r, rs[p])});
  }
}t;

vector<int> color[N];

signed main() {
  cin >> n >> m;
  _for(i, 1, m) {
    int x;
    cin >> x;
    _for(j, 1, 2 * x + 1) cin >> re[j];
    _for(j, 1, 2 * x - 1) {
      if (j % 2 == 1) {
        tr[i].push_back({re[j], re[j + 2], re[j + 1]});
        G[re[j]].push_back({re[j + 2], re[j + 1]});
      }
    }
  }
  dijstra(1);
  _for(i, 1, m) {
    for (auto e : tr[i]) {
      int u = e.u, v = e.v, w = e.w;
      if (dist[v] == dist[u] + w) TR[i].push_back({u, v, w}), nG[u].push_back({v, w}), din[v]++;
    }
    tr[i].clear();
  }
  _for(i, 1, m) {
    int sz = TR[i].size();
    if (sz == 0) continue;
    idx++;
    tr[idx].push_back(TR[i][0]);
    color[TR[i][0].u].push_back(idx);
    color[TR[i][0].v].push_back(idx);
    _for(j, 1, sz - 1) {
      if (TR[i][j - 1].v != TR[i][j].u) {
        idx++;
        tr[idx].push_back(TR[i][j]);
        color[TR[i][j].u].push_back(idx);
        color[TR[i][j].v].push_back(idx);
      }
      else {
        tr[idx].push_back(TR[i][j]);
        color[TR[i][j].u].push_back(idx);
        color[TR[i][j].v].push_back(idx);
      }
    }
  }
  cout << dist[n] << ' ';
  _for(i, 1, n) {
    sort(color[i].begin(), color[i].end());
    color[i].erase(unique(color[i].begin(), color[i].end()), color[i].end());
  }
  queue<int> q;
  _for(i, 1, n) if (!din[i]) q.push(i);
  while (q.size()) {
    int u = q.front(); q.pop();
    path.push_back(u);
    for (auto v : nG[u]) {
      if (--din[v.first] == 0) q.push(v.first);
    }
  } 
//  cout << color[1][0] << ' ' << color[2][0] << endl;
  f[1] = 0;
  for (auto c : color[1]) {
    t.insert(-2 * dist[1], f[1] * f[1] + dist[1] * dist[1], c);
  }
  for (auto u : path) {
    if (u == 1 || dist[u] > 1e12) continue;
    for (auto c : color[u]) {
      f[u] = max(f[u], t.query(dist[u], 0, 1e9, root[c]) + dist[u] * dist[u]);
    }
    for (auto c : color[u]) {
      t.insert(-2 * dist[u], f[u] + dist[u] * dist[u], c);
    }
  }
  cout << f[n] << endl;
}
```
