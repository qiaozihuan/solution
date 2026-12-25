## P12491

每个点上有两个权值，$a$ 和 $b$，一条路径上的权值定义为 $a$ 的最小值乘上 $b$ 的和。

求出路径权值 $\le V$ 的路径中 $b$ 的和最小的。

那么可以使用点分治，这个算法的主要问题就是无法在维护 $a$ 的最小值的同时计算 $b$，因为最小值拼接时需要和前面的相比较，无法直接维护。

可以使用另外一种技巧，我们可以先将 $rt$ 的子树中所有的路径的 $a$ 值和 $b$ 值全部求出来，将 $a$ 的最小值从大到小进行排序，那么处理时，就能保证当前的 $a$ 就是所有的路经的最小值。

从而，这里需要我们找到大于一个值 $val$ 的 $b$ 之和的最小值，可以使用树状数组维护后缀最小值。

由于值域较大，需要使用离散化处理，或者动态开点线段树。

但是使用 multiset 可以更好的处理。

发现一个问题，由于开始时进行了排序，所以不能直接计算，有可能出现在同一棵子树内的情况，可以对子树进行染色处理。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
const int N = 2e5 + 5;
struct kkk {
  int m, s, id;
  bool operator<(const kkk& e) const {
    return (m != e.m ? m > e.m : s < e.s);
  }
};
struct edge {
  int v, col, mi, sum;
};
int n, V;
int clt;
int a[N], b[N];
int ans = 9e18;
int siz[N];
bool vis[N];
vector<int> g[N];
void getsiz(int u, int fa) {
  siz[u] = 1;
  for (int i = 0; i < g[u].size(); i++) {
    int v = g[u][i];
    if (v != fa && !vis[v]) {
      getsiz(v, u);
      siz[u] += siz[v];
    }
  }
}
void getclt(int u, int fa) {
  int maxn = 0;
  for (int i = 0; i < g[u].size(); i++) {
    int v = g[u][i];
    if (v != fa && !vis[v]) {
      getclt(v, u);
      if (clt != -1) return;
      maxn = max(maxn, siz[v]);
    }
  }
  maxn = max(maxn, n - siz[u]);
  if (maxn <= n / 2) clt = u;
}
void work(int u, int fa, int col, int root, vector<kkk>& e) {
  vector<edge> st;
  st.push_back({u, fa, a[u], b[u]});
  while (!st.empty()) {
    edge uu = st.back();
    st.pop_back();
    e.push_back({min(a[root], uu.mi), uu.sum, col});
    for (int i = 0; i < g[uu.v].size(); i++) {
      int v = g[uu.v][i];
      if (v != uu.col && !vis[v]) {
        st.push_back({v, uu.v, min(uu.mi, a[v]), uu.sum + b[v]});
      }
    }
  }
}
void calc(int u) {
  if ((__int128)a[u] * b[u] >= V) ans = min(ans, b[u]);
  vector<kkk> e;
  e.push_back({a[u], 0, 0});
  int col = 0;
  for (int i = 0; i < g[u].size(); i++) {
    int v = g[u][i];
    if (!vis[v]) {
      col++;
      work(v, u, col, u, e);
    }
  }
  sort(e.begin(), e.end());
  multiset<pair<int, int> > st;
  int sb = b[u];
  for (kkk& it : e) {
    int val = (V + it.m - 1) / it.m - it.s - sb;
    auto op = st.lower_bound({val, -1});
    while (op != st.end() && op->second == it.id) op++;
    if (op != st.end()) ans = min(ans, it.s + op->first + sb);
    st.insert({it.s, it.id});
  }
}
void solve(int u) {
  calc(u);
  vis[u] = 1;
  for (int i = 0; i < g[u].size(); i++) {
    int v = g[u][i];
    if (!vis[v]) {
      getsiz(v, 0);
      n = siz[v];
      clt = -1;
      getclt(v, 0);
      solve(clt);
    }
  }
}
signed main() {
  ios::sync_with_stdio(false);
  cin.tie(0);
  cout.tie(0);
  cin >> n >> V;
  for (int i = 1; i <= n; i++) cin >> a[i] >> b[i];
  for (int i = 1; i < n; i++) {
    int u, v;
    cin >> u >> v;
    g[u].push_back(v);
    g[v].push_back(u);
  }
  clt = -1;
  getsiz(1, 0);
  getclt(1, 0);
  solve(clt);
  cout << ans << '\n';
  return 0;
}
```
