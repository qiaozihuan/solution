https://www.luogu.com.cn/problem/P4737

正推十分困难，考虑倒推。

先考虑最终情况的时候每头水牛分别属于哪个人。

可以从上往下按 $x_i$ 扫描线，假设当前加入一个人 $A$，若 $y_A>y_B$ 且 $t_A < t_B$ 则可以将 $B$ 扔掉，将 $A$ 加入，因为以后不可能有水牛属于 $B$ 了。

至于如何查找当前行的水牛归属，其实就是查找当前水牛右边的最近的人，随便拿个数据结构维护一下即可，可以用 `set` 上二分。

这一步复杂度是均摊的，为 $\mathcal{O}(m\log m)$。

然后考虑如何从最终情况倒推，显然删除掉一个人时，要把这个人分割的两个区域合并，可以使用并查集维护。

具体的，把最终情况的每个区域看成一个结点，权为其内水牛数，每次合并两个结点，查询根的子树权之和即可。

:::success[参考实现]
```cpp
#include <bits/stdc++.h>
#define int long long
#define pii pair<int, int>
using namespace std;

const int MAXN = 6e5 + 10;

struct Node { int x, y, t; };

int n, m, siz[MAXN], par[MAXN], fa[MAXN], ans[MAXN];
vector<pii> nd[MAXN];

set<pii> S;

int find(int x) {
   return (fa[x] == x ? x : fa[x] = find(fa[x]));
}

void merge(int x, int y) {
   x = find(x), y = find(y);
   if (x == y) return;
   fa[x] = y;
   siz[y] += siz[x];
}

signed main() {
   // freopen("chest.in", "r", stdin);
   // freopen("chest.out", "w", stdout);
   cin.tie(0) -> sync_with_stdio(0);
   cin >> n;
   vector<Node> nd;
   for (int i = 1; i <= n; i ++) {
      int x, y; cin >> x >> y;
      nd.push_back({x, y, 0});
   }
   cin >> m;
   for (int i = 1; i <= m; i ++) {
      int x, y; cin >> x >> y;
      nd.push_back({x, y, i});
   }
   sort(nd.begin(), nd.end(), [](const Node &x, const Node &y) {
      if (x.y != y.y) return x.y > y.y;
      if (x.t != y.t) return x.t > y.t; // ATTENTION!!
      return x.x < y.x;
   });
   for (auto [xA, yA, tA] : nd) {
      if (tA) {
         S.insert({xA, tA});
         auto it = S.find({xA, tA});
         auto nxt = next(it);
         if (nxt != S.end()) par[tA] = nxt -> second;
         while (it != S.begin()) {
            auto pre = prev(it); // pre -> first <= xA
            if (pre -> second < tA) break;
            S.erase(pre);
         }
      } else {
         auto it = S.lower_bound({xA, -1});
         if (it != S.end()) siz[it -> second] ++;
      }
   }
   for (int i = 1; i <= m; i ++) fa[i] = i;
   for (int i = m; i >= 1; i --) {
      ans[i] = siz[find(i)];
      if (par[i]) merge(i, par[i]);
   }
   for (int i = 1; i <= m; i ++) cout << ans[i] << '\n';
}
```
:::
