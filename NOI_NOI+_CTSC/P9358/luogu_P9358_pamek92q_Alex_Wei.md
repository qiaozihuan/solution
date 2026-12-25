### [P9358 [ICPC 2022 Xi'an R] Bridge](https://www.luogu.com.cn/problem/P9358)

因为没走过的桥是必须走，所以从每个位置出发的路径是唯一的。初始路径是 $n$ 条 $(x, 1)\to (x, 2) \to \cdots \to (x, m + 1)$ 的链，一次操作相当于交换 $(a, b)$ 和 $(a + 1, b)$ 指向的点，所以任何时候的路径都是 $n$ 条链。

考虑最简单的做法，就是显式的维护每个点指向的点，修改 $\mathcal{O}(1)$，查询 $\mathcal{O}(m)$。

首先的问题是存不下，因为一共有 $\mathcal{O}(nm)$ 个点。但注意到链上大部分是没有桥连接的点，可以把一段极长的这样的点缩起来，也就是只保留和桥相连的关键点。这样空间就可以接受了。

对于这种修改和查询不平衡的问题，最直接的就是分块。本题无论是对 $n$，$m$ 还是时间轴分块都是可以的。官方解法是对时间轴分块，实现起来较复杂。我们考虑对 $m$ 分块，只保留所有国家的编号在 $[l, r)$ 的点，每次修改后 $\mathcal{O}(B)$ 更新被修改的两条链是从哪个国家到哪个国家，做到 $\mathcal{O}(1)$ 查询。一共有 $q\frac {m} B$ 次查询，取 $B = \sqrt m$ 得到时间复杂度 $\mathcal{O}((n + q)\sqrt m)$。

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;
constexpr int N = 3e5 + 5;
constexpr int B = 333;
int n, m, q, op[N], x[N], y[N];
int anc[N], pre[N], nxt[N], to[N];
vector<pair<int, int>> buc[N];
int main() {
  ios::sync_with_stdio(0), cin.tie(0), cout.tie(0);
  cin >> n >> m >> q;
  for(int i = 1; i <= q; i++) {
    cin >> op[i] >> x[i];
    if(op[i] == 1) cin >> y[i];
  }
  for(int l = 1; l < m + 1; ) {
    int r = min(m + 1, l + B);
    for(int i = 1; i <= q; i++) {
      if(op[i] == 1) {
        if(y[i] >= l && y[i] < r) {
          buc[x[i]].push_back({y[i], n + i});
          buc[x[i] + 1].push_back({y[i], n + q + i});
        }
      }
    }
    for(int i = 1; i <= n; i++) {
      to[i] = i;
      if(buc[i].empty()) continue;
      sort(buc[i].begin(), buc[i].end());
      int cur = i;
      for(auto _ : buc[i]) {
        int id = _.second;
        nxt[cur] = id, pre[id] = cur;
        anc[cur = id] = i;
      }
      nxt[cur] = -i;
      buc[i].clear();
    }
    auto update = [&](int p) {
      int ini = p;
      while(p >= 0) anc[p] = ini, p = nxt[p];
      to[ini] = -p;
    };
    for(int i = 1; i <= q; i++) {
      if(op[i] == 1 && y[i] >= l && y[i] < r) {
        int id1 = n + i, id2 = n + q + i, tmp = anc[id2];
        swap(nxt[pre[id1]], nxt[pre[id2]]);
        swap(pre[id1], pre[id2]);
        update(anc[id1]), update(tmp);
      }
      if(op[i] == 2) x[i] = to[x[i]];
    }
    l = r;
  }
  for(int i = 1; i <= q; i++) {
    if(op[i] == 2) cout << x[i] << "\n";
  }
  return 0;
}
```
