想到支配关系是一个树状的关系后睡着了。

仔细想想，若 $x$ 支配 $y$ 而 $y$ 支配 $z$ 那么 $x$ 一定支配 $z$，还有若 $x,y$ 都支配 $z$ 那么 $x,y$ 之间也存在支配和被支配的关系。

首先这题数据范围可以 $O(n^2)$ 那么我们可以求出每个点被哪些点支配，具体而言，如果删除 $x$ 之后 $1$ 不可达 $y$ 就是 $y$ 被 $x$ 支配，搜一下即可（其实就是按题意模拟）。

想一想我们怎么构建出支配关系，考虑一个点在支配树上的父亲有什么特性，一个简单易判断的特性是，比起其他的祖先，父亲到根的距离肯定更长，那么能支配父亲的点肯定比其他祖先多，所以选取被支配得最多的点即可。

然后考虑加入一条边 $x,y$ 怎么做，假设存在支配点得改动，显然我们现在新路径必须要走 $x,y$ 这条边，考虑 $1 \rightarrow x$ 和 $y \rightarrow z$ 两条路径。

如果 $fa_z$ 在 $1 \rightarrow x$ 上那么还是必须通过 $fa_z$ 才能到达 $z$ 所以对于这些点没用，把没用的点标记，但是注意到被这些点支配的点其实还是有用的，可能可以从 $y$ 在原图中到达它们。

那我们从 $y$ 开始在原图上搜索，不能碰到有标记的点，那么搜出来多少个点答案就是多少。

复杂度 $O(n^2 + nq)$。

代码算是短的。

```cpp
#include <bits/stdc++.h>

using namespace std;

const int N = 3005, I = 1e9;

int n, m, q, fa[N];
vector<int> e[N], v[N], g[N];
bool b[N];

void Dfs(int x, int id) {
  if (x == id) {
    return;
  }
  b[x] = 1;
  for (int y : e[x]) {
    if (!b[y]) {
      Dfs(y, id);
    }
  }
}

int main() {
  ios::sync_with_stdio(0);
  cin.tie(0), cout.tie(0);
  cin >> n >> m >> q;
  for (int i = 1, x, y; i <= m; ++i) {
    cin >> x >> y;
    e[x].emplace_back(y);
  }
  for (int i = 1; i <= n; ++i) {
    fill_n(b + 1, n, 0), Dfs(1, i);
    for (int j = 1; j <= n; ++j) {
      if (i != j && !b[j]) {
        v[j].emplace_back(i);
      }
    }
  }
  for (int i = 2; i <= n; ++i) {
    for (int j : v[i]) {
      if (v[j].size() >= v[fa[i]].size()) {
        fa[i] = j;
      }
    }
    g[fa[i]].emplace_back(i);
  }
  for (int x, y; q--;) {
    cin >> x >> y;
    fill_n(b + 1, n, 0);
    while (x) {
      b[x] = 1;
      for (int i : g[x]) {
        b[i] = 1;
      }
      x = fa[x];
    }
    if (b[y]) {
      cout << "0\n";
      continue;
    }
    queue<int> q;
    q.emplace(y), b[y] = 1;
    int ans = 1;
    while (!q.empty()) {
      int x = q.front();
      q.pop();
      for (int y : e[x]) {
        if (b[y]) {
          continue;
        }
        b[y] = 1, q.emplace(y), ++ans;
      }
    }
    cout << ans << '\n';
  }
  return 0;
}
```

备注：本文参考了多篇题解的做法。
