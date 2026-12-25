乱搞做法，我也不知道为啥对。

任意选取树上的一个点作为根，设结点 $i$ 的深度为 $\text{dep}_i$，用 $O(n \log n)$ 次操作可以将所有点按 $\text{dep}_i$ 排序，从而求出所有 $\text{dep}_i$。

考虑每次扩展一层，从 $1 \sim n$ 枚举 $d$，将 $\text{dep} = d$ 的点加入到树上，这个时候我们有两个直观的想法：

- 对于每个 $\text{dep} = d$ 的点 $u$，通过询问比较出它到所有 $\text{dep} = d - 1$ 的点中距离最小者为 $v$，则 $v$ 是 $u$ 的父亲。但是如果 $\text{dep} = d - 1$ 的点特别多的时候会炸。

- 对于每个 $\text{dep} = d$ 的点 $u$，由 $\text{deg} \le 3$ 是二叉树（特别地，根可能有 $3$ 个儿子，不过影响不大），于是可以在上面二叉搜索。但是树特别高的时候会炸。

所以我们这样做，对所有 $\text{dep} = d - 1$ 的点建虚树，然后在虚树上二叉搜索，这样好像就不太好卡了。

```cpp
#include <iostream>
#include <vector>
#include <algorithm>
#include <numeric>

using namespace std;
using Pii = pair<int, int>;

const int kN = 515;

int n, m; 
vector<int> st[kN], son[kN];
int fa[kN], dep[kN];
int dfn[kN], now;
vector<int> vt[kN];

int Query (int a, int b, int c) {
  cout << "? " << a << ' ' << b << ' ' << c << endl;
  int ret;
  cin >> ret; 
  return ret;
}

vector<int> Sort (int p, vector<int> v) {
  stable_sort(v.begin(), v.end(), [&](int a, int b) -> bool {
    return Query(p, a, b) == 1; 
  });
  return v;
}

void Dfs (int u) {
  dfn[u] = ++now;
  for (auto v : son[u]) Dfs(v);
}

int Lca (int u, int v) {
  if (dep[u] < dep[v]) swap(u, v);
  while (dep[u] > dep[v]) u = fa[u];
  while (u != v) u = fa[u], v = fa[v];
  return u;
}

int main () {
  cin >> n;
  vector<int> all(n - 1);
  iota(all.begin(), all.end(), 2);
  all = Sort(1, all);
  st[0].push_back(1);
  for (int i = 0; i < n - 1; ++i) {
    if (!i || Query(1, all[i - 1], all[i]) == 1) {
      ++m;
    }
    st[m].push_back(all[i]), dep[all[i]] = m;
  }
  vector<Pii> ans;
  for (int i = 1; i <= m; ++i) {
    // cout << "start i = " << i << '\n'; 
    now = 0, Dfs(1);
    vector<int> vec = st[i - 1];
    sort(vec.begin(), vec.end(), [&](int i, int j) -> bool {
      return dfn[i] < dfn[j];
    });
    for (int i = 0, tmp = vec.size(); i < tmp - 1; ++i) vec.push_back(Lca(vec[i], vec[i + 1]));
    sort(vec.begin(), vec.end(), [&](int i, int j) -> bool {
      return dfn[i] < dfn[j];
    });
    for (int i = 1; i <= n; ++i) vector<int>().swap(vt[i]);
    // cout << "d = " << i << '\n';
    for (int i = 0; i < vec.size() - 1; ++i) {
      int u = Lca(vec[i], vec[i + 1]), v = vec[i + 1];
      vt[u].push_back(v); 
      // cout << "vt " << u << ' ' << v << '\n';
    }
    int rt = vec[0];
    for (auto x : st[i]) {
      int cur = rt;
      while (true) {
        if (vt[cur].empty()) {
          // cout << "get " << cur << ' ' << x << '\n';
          fa[x] = cur;
          son[cur].push_back(x);
          ans.emplace_back(cur, x);
          break;
        }
        vector<int> lis = Sort(x, vt[cur]);
        cur = lis[0];
      }
    }
  }
  cout << "! " << endl;
  for (auto i : ans) cout << i.first << ' ' << i.second << endl;
  return 0; 
}
```
