# [步道](https://www.luogu.com.cn/problem/P17138)

推销我的[博客园](https://www.cnblogs.com/wnsyou-blog/p/22971917/P17138_solution)。
## 题意

给定一棵 $n$ 个点的树，边有边权 $L_i$，点有点权 $A_i$。

对于一条路径，定义 $S$ 为路径长度，$M$ 为路径上的点权最大值。求 $S-M$ 的最大值对应的任意一组路径端点。

### 数据范围

- $1\leqslant n\leqslant 3 \times 10^5$。
- $1\leqslant A_i \leqslant 10^{18}$。
- $1\leqslant L_i \leqslant 10^{12}$。

## 思路

由于需要减去路径上的点权最大值，可以用排序从小到大依次加点的方式来简单处理，接下来思考如何动态维护直径。

当加入一个新点时，考虑将这个点与其相邻的已加入的点所在连通块进行合并。

这里有一个经典的 trick，合并两个点集时，**新的直径的端点只会出现在原本两个点集对应的四个端点之间**。

也就是说，合并两个连通块时，新直径只需要暴力对于 $6$ 种端点匹配情况都求出路径长度即可，路径长度只需预处理加 LCA 即可。

同时本题也有点分治做法，只不过较复杂且复杂度不优，所以赛时选择了这种，~~怎么写的还没别人快~~。

### 复杂度

- 时间：$O(n\log n)$。
- 空间：$O(n\log n)$，树剖可以优化至 $O(n)$。

## Code

:::info[点击查看代码]
```cpp
#include <iostream>
#include <vector>
#include <algorithm>
#define _1 (__int128)1

using namespace std;
using ll = long long;
using pii = pair<int, int>;
using pil = pair<int, ll>;

void FileIO (const string s) {
  freopen((s + ".in").c_str(), "r", stdin);
  freopen((s + ".out").c_str(), "w", stdout);
}

const int N = 3e5 + 10;
const ll INF = 1e18;

struct Node {
  ll x;
  int id;
} nd[N];

int n, c[N], fa[N][20], dep[N], fa_[N];
ll dis[N], u[6];
vector<pil> g[N];
ll p, ans = -INF;
pii id[N], aid;
bool f[N];

int Find (int x) {
  return (fa_[x] ? fa_[x] = Find(fa_[x]) : x); // 合并连通块采用并查集维护。
}

void init (int x) {
  for (int i = 1; i <= 18; i++)
    fa[x][i] = fa[fa[x][i - 1]][i - 1]; // 预处理倍增
  for (auto [i, j] : g[x])
    if (i != fa[x][0])
      fa[i][0] = x, dis[i] = dis[x] + j, dep[i] = dep[x] + 1, init(i);
}

int lca (int x, int y) {
  if (dep[x] < dep[y]) swap(x, y);
  for (int i = 18; i >= 0; i--)
    if ((dep[x] - dep[y]) >> i & 1)
      x = fa[x][i];
  if (x == y) return x;
  for (int i = 18; i >= 0; i--)
    if (fa[x][i] != fa[y][i])
      x = fa[x][i], y = fa[y][i];
  return fa[x][0];
}

ll Dis (int x, int y) { // lca 求路径长度
  // 注意选取路径端点必须不同，用 0 表示未选出另一端点，此时路径长度应为 -INF
  if (!x || !y) return -INF;
  return dis[x] + dis[y] - 2 * dis[lca(x, y)];
}

signed main () {
  ios::sync_with_stdio(0), cin.tie(0);
  // FileIO("");
  cin >> n;
  for (int i = 1; i <= n; i++) cin >> nd[i].x, nd[i].id = i, id[i] = {i, 0};
  for (int i = 1; i < n; i++) cin >> c[i];
  for (int i = 1; i < n; i++) 
    cin >> p, g[i].push_back({c[i], p}), g[c[i]].push_back({i, p});
  init(1);
  sort(nd + 1, nd + n + 1, [](const Node &i, const Node &j){return i.x < j.x;});
  for (int i = 1; i <= n; i++) {
    int x = nd[i].id;
    f[x] = 1;
    for (auto [j, k] : g[x]) if (f[j]) {
      int t = Find(j);
      fa_[t] = x;
      u[0] = Dis(id[x].first, id[x].second), u[1] = Dis(id[x].first, id[t].first), u[2] = Dis(id[x].first, id[t].second);
      u[3] = Dis(id[x].second, id[t].first), u[4] = Dis(id[x].second, id[t].second), u[5] = Dis(id[t].first, id[t].second);
      ll len = max({u[0], u[1], u[2], u[3], u[4], u[5]}); // 暴力枚举 6 种情况并选取最大值
      if (u[0] == len) id[x] = {id[x].first, id[x].second};
      else if (u[1] == len) id[x] = {id[x].first, id[t].first};
      else if (u[2] == len) id[x] = {id[x].first, id[t].second};
      else if (u[3] == len) id[x] = {id[x].second, id[t].first};
      else if (u[4] == len) id[x] = {id[x].second, id[t].second};
      else if (u[5] == len) id[x] = {id[t].first, id[t].second};
    }
    ll len = Dis(id[x].first, id[x].second);
    if (len - nd[i].x > ans) ans = len - nd[i].x, aid = {id[x].first, id[x].second}; // 更新答案
  }
  cout << aid.first << ' ' << aid.second;
  return 0;
}
```
:::
