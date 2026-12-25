竞选最短做法：

考虑随机两个点 $u,v$，对剩余点 $x$ 问 $(u,v,x)$，我们发现结果一定是点 $x$ 到路径 $(u,v)$ 上的最近点。

于是把相同结果的点分为一类，递归解决，路径链（所有出现过的结果）也放到一类递归解决即可。

边界条件为连通块大小 $\le 2$，复杂度参考随机链分治，实测最大点在 $28000$ 以下。


```cpp
#include <bits/stdc++.h>
using namespace std;

mt19937 rng('Hina');

void solve(vector<int> a) {
  int n = a.size();
  if (n <= 1) return;

  if (n == 2) {
    if (a[0] > a[1]) swap(a[0], a[1]);
    Bridge(a[0], a[1]);
    return;
  }

  shuffle(a.begin(), a.end(), rng);
  int x = a[0], y = a[1];

  map<int, vector<int>> g;
  g[x].push_back(x);
  g[y].push_back(y);

  for (int i = 2; i < n; i++)
    g[Query(x, y, a[i])].push_back(a[i]);

  vector<int> path;
  for (auto &[p, v] : g) {
    path.push_back(p);
    solve(v);
  }

  solve(path);
}

void Solve(int n) {
  vector<int> a(n);
  iota(a.begin(), a.end(), 0);
  solve(a);
}
```
