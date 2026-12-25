## Pre-story

一开始直接就往二进制汉明距离上面想了，然后又是建中转点，卡我挺久。

## Solution

本题需要用到二进制和完全图方面的小 trick，还是比较难想的。

如果直接按照题目要求建图，边数是 $4^k$ 级别的，卡的你起飞。

由于 $x, y$ 之间的比特数不好处理，所以需要**转化**一下：$y$ 即为 $x$ 在二进制下翻转 $k$ 位（$0$ 变 $1$，$1$ 变 $0$）的结果。

那么，考虑令一个虚拟点 $(x, y, z)$ 表示当前考虑前 $y$ 位，反转了 $z$ 位，值为 $x$。

接下来，我们分**正常边、翻转边、结算边**分别考虑建图。

对于原来的一条**正常边** $u \to v$，那么显然可以建立 $(u, 0, 0) \to (v, 0, 0)$，边权为 $c$。

接下来考虑建立**翻转边**。

对于一个点 $(x, y, z)$ 且满足 $y < k$（没有考虑完毕二进制位），你可以选择：

+ 不翻转第 $y + 1$ 位，值不变，翻转位数不变，连边 $(x, y, z) \to (x, y + 1, z)$，边权为 $0$；
+ 翻转第 $y + 1$ 位，值的第 $y + 1$ 位需要异或 $1$，翻转位数加 $1$，连边 $(x, y, z) \to (x \oplus 2^y, y + 1, z + 1)$，边权为 $0$。

最后是**结算边**。

显然，当 $y = k$（已经考虑完毕二进制位）时，$(x, 0, 0)$ 就可以花费 $a_z$ 的代价走到 $(x', y, z)$（注意此时 $x$ 值不同）。

如果直接暴力建翻转边和结算边是不行的。需要在跑 Dijkstra 时每一次对正常边**松弛**之后对当前点跑动态 BFS，用来处理这一些边。

可以看看代码。

## Code

```cpp
#include <bits/stdc++.h>

using namespace std;

using ll = long long;
using ull = unsigned long long;

const int kMaxN = 2e5 + 20, kMaxK = 19;

ll k, n, m, s, dis[kMaxN], a[kMaxK];
bool v1[kMaxN], v2[kMaxN][kMaxK][kMaxK];
vector<pair<ll, ll>> e[kMaxN];
priority_queue<pair<ll, ll>, vector<pair<ll, ll>>, greater<pair<ll, ll>>> q;

struct Node {
  ll x, y, z;
}; // 数字 x，考虑前 y 位，反转 z 位

void Dijkstra() {
  fill(dis, dis + n, 1e18);
  dis[s] = 0;
  for (q.push({0, s}); q.size(); ) {
    auto x = q.top();
    q.pop();
    if (v1[x.second]) {
      continue;
    } 
    v1[x.second] = 1;
    for (auto i : e[x.second]) {
      if (dis[i.first] > dis[x.second] + i.second) {
        dis[i.first] = dis[x.second] + i.second;
        q.push({dis[i.first], i.first});
      }
    }
    queue<Node> q2;
    for (q2.push({x.second, 0, 0}); q2.size(); ) {
      auto x2 = q2.front();
      q2.pop();
      if (v2[x2.x][x2.y][x2.z]) {
        continue;
      } 
      v2[x2.x][x2.y][x2.z] = 1;
      if (x2.y == k) {
        if (dis[x2.x] > dis[x.second] + a[x2.z]) {
          dis[x2.x] = dis[x.second] + a[x2.z];
          q.push({dis[x2.x], x2.x});
        }
      } else if (x2.y < k) {
        q2.push({x2.x, x2.y + 1, x2.z});
        q2.push({x2.x ^ (1ll << x2.y), x2.y + 1, x2.z + 1});
      }
    }
  }
}

int main() {
  ios::sync_with_stdio(0), cin.tie(0), cout.tie(0);
  cin >> k >> m >> s, n = (1ll << k);
  for (int i = 1; i <= k; ++ i) {
    cin >> a[i];
  }
  for (ll i = 1, u, v, w; i <= m; ++ i) {
    cin >> u >> v >> w;
    e[u].push_back({v, w});
    e[v].push_back({u, w});
  }
  Dijkstra();
  for (int i = 0; i < n; ++ i) {
    cout << dis[i] << ' ';
  }
  cout << '\n';
  return 0; 
}
```
