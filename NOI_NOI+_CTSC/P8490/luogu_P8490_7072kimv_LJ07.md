容易设计出一个暴力 dp：$dp_{i,j}$ 表示前 $i$ 列，第 $i$ 列所修筑的堤坝高度为 $j$ 的能抓住的鲶鱼的最大总重量。

通过观察样例和简单思考，能够发现状态总数为 $O(m)$ 的（状态总数为鱼下一格和顶满整列和整列为空的总和）。

不太会优化，于是通过简单手模只有 $3$ 列的情况，容易发现此时有一种堤坝形态一定不是最优，可以替代：中间不断开且形状是单谷。如果是单谷且中间不断开，等价于中间断开。

那么扩展到 $n$ 列，就有（下面数字均指堤坝高度）：
1. 不存在连续 $3$ 列为 $0$ 一定不劣（如果存在，中间一列随便搞都不会更劣）。
1. 被 $0$ 分隔的若干列连续段不存在谷，也就是递增，递减或单峰。

那么就可以设计 dp : $f_{i,0/1}$ 表示考虑到第 $x_i$ 行，堤坝高度为 $y_i - 1$，现在位于连续段的上升或下降段的能抓住的鲶鱼的最大总重量，$g_i$ 表示第 $i$ 行堤坝高度为 $0$ 且前一行高度不为 $0$ 的能抓住的鲶鱼的最大总重量。

那么转移：($w_i(l,r)$ 表示第 $i$ 列位于 $l\cdots r$ 行的鱼重量总和，$l>r$ 时为 $0$）

1. $f_{i,0}=\max(g_{i-1},g_{i-2}+w_i(1,y_i-1),\max_{x_j=x_i-1,y_j\le y_i}\{f_{j,0}+w_i(y_j,y_i-1)\})$
1. $f_{i,1}=\max(f_{i,0},\max_{x_j=x_i-1,y_j\ge y_i}\{f_{j,0}+w_i(y_i,y_j-1)\})$
1. $g_i=\max_{x_j=x_i-1}\{f_{j,1}+w_i(1,y_j-1)\}$

转移 $O(n+m)$ 扫一遍即可。

```cpp
#include <bits/stdc++.h>
#define U(i, l, r) for (int i(l); i <= r; ++i)
using namespace std;
long long max_weights(int n, int m, vector<int> X, vector<int> Y, vector<int> W) {
  #define ep emplace_back
  vector<int> x, y, w; 
  U(i, 0, m - 1) {
    x.ep(X[i] + 1), y.ep(Y[i] + 1), w.ep(W[i]);
  }
  U(i, 1, n) {
    x.ep(i), y.ep(n + 1), w.ep(0);
  }
  m += n;
  vector<vector<int>> vec(n + 1);
  vector<vector<long long>> f(2, vector<long long>(m));
  vector<long long> g(n + 1);
  U(i, 0, m - 1) {
    vec[x[i]].emplace_back(i);
  }
  U(i, 1, n) {
    sort(vec[i].begin(), vec[i].end(), [&](int a, int b) {
      return y[a] < y[b];
    });
  }
  U(i, 1, n) {
    const int SZ1(vec[i - 1].size()), SZ2(vec[i].size());    
    long long mx(-1e17), s(0);
    int p(0);
    for (int j : vec[i - 1]) {
      while (p < SZ2 && y[vec[i][p]] < y[j]) {
        s += w[vec[i][p++]];
      }
      g[i] = max(g[i], f[1][j] + s);
    }
    p = 0, s = 0;
    for (int j : vec[i]) {
      while (p < SZ1 && y[vec[i - 1][p]] < y[j]) {
        mx = max(mx, f[0][vec[i - 1][p]] - s);
        s += w[vec[i - 1][p++]];
      }
      f[0][j] = max({mx + s, g[i - 1], (i > 1) * (g[i - 2] + s)});
      if (p < SZ1 && y[vec[i - 1][p]] == y[j]) {
        f[0][j] = max(f[0][j], f[0][vec[i - 1][p]]);
      }
    } 
    p = SZ1 - 1, s = 0, mx = -1e17;
    for (int j(SZ2 - 1); ~j; --j) {
      while (p >= 0 && y[vec[i - 1][p]] > y[vec[i][j]]) {
        mx = max(mx, f[1][vec[i - 1][p--]] - s);
      }
      s += w[vec[i][j]];
      f[1][vec[i][j]] = max(f[0][vec[i][j]], mx + s);
      if (p >= 0 && y[vec[i - 1][p]] == y[vec[i][j]]) {
        f[1][vec[i][j]] = max(f[1][vec[i][j]], f[1][vec[i - 1][p]]);
      }
    }
  }
  long long res(g[n]);
  U(i, 0, m - 1)  {
    res = max({res, f[1][i], f[0][i]});
  }
  return res;
}
```

很好写，除开 CE 一遍 AC。
