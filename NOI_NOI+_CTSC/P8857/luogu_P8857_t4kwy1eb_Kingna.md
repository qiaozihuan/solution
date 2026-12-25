根据 Dilworth 定理，所求最小可重叠边链覆盖等于 $1\sim n$ 最大割，同时也等于 $1\sim n$ 对偶图最长路。那我们把对偶图建出来求最长路就行。

难点是建对偶图。题目有个关键条件，一个点的出边是从西到东依次排列，那么我们根据这个性质，从左到右遍历一个点的出边进行建图。

首先一个点相邻的的两个出边之间一定存在一个平面，这个平面长这样：

![](https://cdn.luogu.com.cn/upload/image_hosting/yfyjfco2.png)

如何构造这个平面：我们发现两边路径呈现 $S\to a_1\to a_2\to \dots \to a_k\to T$ 和 $S\to b_1\to b_2\to \dots \to b_k\to T$。其中 $S$ 是当前节点，$a_1$ 和 $b_1$ 是 $S$ 的两个相邻儿子，$a_{i+1}$ 是 $a_i$ 的最右边的儿子，$b_{i+1}$ 是 $b_i$ 的最左边的儿子。

对每条边维护它左边的平面编号 $l$ 和右边的平面编号 $r$，按照上述方法构造平面的同时，就可以更新 $l$ 和 $r$ 数组了。最后 $l\to r$ 连边即可。

代码：

```cpp
#include <bits/stdc++.h>
using namespace std;

// #define int long long
#define PII pair<int, int>
#define _for(i, a, b) for (int i = (a); i <= (b); i++)
#define _pfor(i, a, b) for (int i = (a); i >= (b); i--)

const int N = 5005;

int n, din[N], dep[N], tt[N], l[N][2500], r[N][2500], idx;
vector<int> path;
vector<int> G[N], nG[N];

void topsort() {
  queue<int> q;
  _for(i, 1, n) if (!din[i]) q.push(i);
  while (q.size()) {
    int u = q.front(); q.pop(); path.push_back(u);
    for (auto v : G[u]) {
      if (--din[v] == 0) q.push(v);
    }
  }
  _for(i, 0, path.size() - 1) tt[path[i]] = i;
}

int dist[N], st[N];

void spfa() {
  queue<int> q;
  memset(dist, -0x3f, sizeof dist);
  q.push(0); dist[0] = 0;
  while (q.size()) {
    int u = q.front(); q.pop();
    st[u] = 0;
    for (auto v : nG[u]) {
      if (dist[v] < dist[u] + 1) {
        dist[v] = dist[u] + 1;
        if (!st[v]) {
          q.push(v);
          st[v] = 1;
        }
      }
    }
  }
}

signed main() {
  // freopen("data.in", "r", stdin);
  cin >> n;
  _for(i, 1, n - 1) {
    int x;
    cin >> x;
    while (x--) {
      int y;
      cin >> y;
      G[i].push_back(y); din[y]++;
    }
  }
  topsort();
  _for(i, 1, n - 1) {
    int sz = G[i].size();
    _for(j, 0, sz - 2) {
      l[i][j + 1] = ++idx; r[i][j] = idx;
      int x = G[i][j], y = G[i][j + 1];
      while (x != y) {
        if (tt[x] < tt[y]) {
          r[x][G[x].size() - 1] = idx;
          x = G[x][G[x].size() - 1];
        }
        else {
          l[y][0] = idx;
          y = G[y][0];
        }
      }
    }
  }
  _for(i, 1, n - 1) {
    int sz = G[i].size();
    _for(j, 0, sz - 1) {
      if (l[i][j] == 0) l[i][j] = 0;
      if (r[i][j] == 0) r[i][j] = idx + 1;
      nG[l[i][j]].push_back(r[i][j]);
    }
  }
  spfa();
  cout << dist[idx + 1] << endl;
}
```
