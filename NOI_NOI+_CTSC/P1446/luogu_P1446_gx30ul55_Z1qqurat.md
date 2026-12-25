闲话：HN 选手突然发现很多远古 HNOI 题都好有意思啊……而且都是做起来非常舒服，有难度有收获但不是盲目堆积毒瘤元素的那种。虽然这是个 Polya & Burnside 模板题但是这么多年前就考如此前卫的计数技巧属实有点厉害了。

读题发现可以将洗牌方式当作一个群（群内的运算可按照题目声明定义为洗牌方式的叠加），洗牌方式就是该群的函数，题目中保证了**任意多次洗牌都可用这 $m$ 种洗牌法中的一种代替，且对每种洗牌法，都存在一种洗牌法使得能回到原状态。** 这保证了这些洗牌方式就是群的函数，并且不需要复合就可以凑出所有洗牌。所以算上不洗牌，一共有 $m+1$ 种函数。那么题目要求的就是一个置换群计数。

置换群计数考虑 Polya 定理，或者说是 Burnside 引理。回顾一下 Burnside 引理的内容：假设该群的函数集合为 $S_f$，对于每个函数 $f$，它的不动点集合为 $\text{Sta}(f)$。那么置换群数量为 $\frac{\sum\limits_{f\in S_f} |\text{Sta}(f)|}{|S_f|}$。

考虑这个题我们怎么做，也就是怎么求不动点个数：对于每一种群函数，将点进行分组，即每一组内的点都要染上相同的颜色。我们将其转化为图论模型，每种洗牌方式的 $X_i$ 与 $i$ 连边，一个连通块内的点都要连相同的颜色。那么这个函数的不动点就是将最后染色染成 $red$ 个红点，$blue$ 个蓝点，$green$ 个绿点的方案数。直接把一个连通块当作一个物品，跑一个记录方案数的 01 背包即可。设 $f_{i,j,k}$ 表示目前一共染了 $i$ 个点，其中有 $j$ 个红点，$k$ 个蓝点，转移的时候发现因为物品顺序不影响最后结果，滚掉第一维，只用记录红点和蓝点个数，绿点个数也是确定的。最后答案累加上 $f_{red, blue}$ 即可。注意不洗牌也是一个函数，别忘了处理。

$P$ 很小所以不用开 `int64_t`，实现起来没啥细节，1A 了。

```cpp
#include <bits/stdc++.h>
#define ALL(v) begin(v), end(v)
using i64 = int64_t;
using std::cin;
using std::cout;
constexpr int N = 65, M = 25;

int cnt, n, m, red, blue, green, P, ans;
std::array<int, N> siz;
std::array<std::array<int, M>, M> f, g;
std::array<bool, N> vis;
std::array<std::vector<int>, N> G;

auto addedge(int x, int y) {
   G[x].emplace_back(y), G[y].emplace_back(x);
   return ;
}

auto qpow(int x, int y) {
   auto ret{1};
   for (; y; x = x * x % P, y >>= 1) {
      if (y & 1) ret = ret * x % P; 
   }
   return ret;
}

auto clear2(std::array<std::array<int, M>, M> &f) {
   for (auto i = 0; i <= red; ++i) f[i].fill(0);
   return ;
}

auto dfs(int u) -> void {
   vis[u] = 1, siz[cnt]++;
   for (auto v : G[u]) 
      if (!vis[v]) dfs(v);
   return ;
}

auto solve(int type) {
   clear2(f), siz.fill(0), vis.fill(0);
   for (auto i = 0; i <= n; ++i) G[i].clear();
   cnt = 0;
   if (type)
      for (auto i = 1, x = 0; i <= n; ++i)
         cin >> x, addedge(i, x);
   
   for (auto i = 1; i <= n; ++i) 
      if (!vis[i]) cnt++, dfs(i);
   
   f[0][0] = 1; auto sum{0};
   for (auto i = 1; i <= cnt; ++i) {
      clear2(g);
      for (auto j = 0; j <= std::min(red, sum); ++j) {
         for (auto k = 0; k <= std::min(blue, sum); ++k) {
            (g[j + siz[i]][k] += f[j][k]) %= P;
            (g[j][k + siz[i]] += f[j][k]) %= P;
            (g[j][k] += f[j][k]) %= P;
         }
      }
      sum += siz[i], f = g;
   }
   ans = (ans + f[red][blue]) % P;
   return ;
}

auto main() -> int {
   std::ios::sync_with_stdio(false);
   cin.tie(nullptr), cout.tie(nullptr);

   cin >> red >> blue >> green >> m >> P;
   n = red + blue + green;
   solve(0);
   for (auto i = 1; i <= m; ++i) solve(1);
   ans = ans * qpow(m + 1, P - 2) % P;
   cout << ans << "\n";
   return 0;
}
