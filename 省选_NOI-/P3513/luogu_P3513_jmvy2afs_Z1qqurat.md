可以说是特殊情况下的 2-SAT 方案数统计，我并不认为别的情况也能这样求方案数。

首先我们将后勤视作 $0$，同谋视作 $1$，如果 $u$ 认识 $v$，那么如果 $u=1$ 的话 $v\ne 1$，即 $u=1\to v=0$；如果 $u$ 不认识 $v$，那么如果 $u=0$ 的话 $v\ne 0$，即 $u=0\to v=1$，注意这里 $u\ne v$。

然后我们试图通过先随便构造一组可行解，来得出其他的解。容易发现，如果在目前这组可行解 $S_0,S_1$ 中，$u,v$ 都在 $S_0$ 中，那么 $u,v$ 不可能同时移到 $S_1$ 中，因为 $u,v$ 互相认识。所以我们每次调整一组方案，至多从 $S_0,S_1$ 中各选出 $0/1$ 个节点挪到对面集合中，这样的调整至多 $n^2$ 种。

考虑如何快速判断一种调整是否可行。记录对于目前的任意解，$cnt_u$ 表示 $u$ 在对面集合中有多少熟人，通过选出来交换的两数 $u,v$ 之间的熟人关系以及预处理好的 $cnt_u,cnt_v$ 便可以 $\mathcal{O}(1)$ 判断某种调整是否可行。注意 $|S_0|,|S_1|$ 都要 $>0$ 的限制，有一些小细节。

```cpp
#include <bits/stdc++.h>
#define ALL(v) begin(v), end(v)
#define All(v, l, r) &v[l], &v[(r) + 1]
#define NOSOL return cout << "0\n", 0
using i64 = int64_t;
using db = double;
using std::cin;
using std::cout;
constexpr int N = 5005, M = 1e4 + 5;

int n;
std::array<std::array<bool, N>, N> a;
std::array<int, N> cnt;

std::array<std::vector<int>, M> G;
int tot, id;
std::array<bool, M> ons;
std::array<int, M> dfn, low, scc;
std::stack<int> stk;

auto tarjan(int u) -> void {
   dfn[u] = low[u] = ++tot;
   stk.emplace(u), ons[u] = 1;
   for (auto v : G[u]) {
      if (!dfn[v]) tarjan(v), low[u] = std::min(low[u], low[v]);
      else if (ons[v]) low[u] = std::min(low[u], dfn[v]);
   }

   if (low[u] == dfn[u]) {
      id++;
      while (!stk.empty()) {
         auto v = stk.top(); stk.pop();
         ons[v] = 0, scc[v] = id;
         if (v == u) break;
      }
   }
   return ;
}

std::array<std::vector<int>, 2> s;

auto main() -> int {
   std::ios::sync_with_stdio(false);
   cin.tie(nullptr), cout.tie(nullptr);

   cin >> n;
   for (auto i = 1, k = 0, x = 0; i <= n; ++i) {
      cin >> k;
      while (k--) cin >> x, a[i][x] = 1;
      for (auto j = 1; j <= n; ++j) {
      	if (i == j) continue;
         if (a[i][j]) G[i + n].emplace_back(j);
         else G[i].emplace_back(j + n);
      }
   }

   for (auto i = 1; i <= (n << 1); ++i) if (!dfn[i]) tarjan(i);
   for (auto i = 1; i <= n; ++i)
      if (scc[i] == scc[i + n]) NOSOL;
   for (auto i = 1; i <= n; ++i)
      s[scc[i] > scc[i + n]].emplace_back(i);
   for (auto u : s[0])
      for (auto v : s[1]) cnt[u] += a[u][v], cnt[v] += a[v][u];
   
   auto ans = 0;
   if (s[0].size() > 1)
   	for (auto u : s[0]) if (!cnt[u]) ans++;
   if (s[1].size() > 1)
   for (auto v : s[1]) if (cnt[v] == s[0].size()) ans++;
   if (s[0].size() && s[1].size()) {
   	ans++;
   	for (auto u : s[0])
      	for (auto v : s[1])
         	if (cnt[u] - a[u][v] == 0 && cnt[v] - a[u][v] == s[0].size() - 1) ans++;
   }
   cout << ans << "\n";
   return 0;
}
```
