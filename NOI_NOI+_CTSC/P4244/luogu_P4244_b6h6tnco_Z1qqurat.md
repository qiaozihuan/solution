求仙人掌直径，考虑类比树形 dp 求树上直径的做法。**有一个很好的性质就是仙人掌可以恰好分为若干条桥和一些简单环**。维护 $f_u$ 表示对于一个圆点 $u$，以它为链顶的最长链长度。假如现在我们按照 tarjan 的 dfs 顺序遍历到了一个圆点，且 $u$ 不在任何一个环上，也就是说 $u$ 的所有儿子 $v\in son(u)$ 都是圆点，那么可以直接通过树形 dp 的求最大次大值更新直径：

![](https://pic.imgdb.cn/item/65bafde6871b83018a1aa513.jpg)

1. 假如现在我们按照 tarjan 求割边的 dfs 顺序遍历到了一个圆点 $u$，且 $u$ 不在任何一个环上，也就是说 $u$ 的所有儿子 $v\in son(u)$ 都是圆点，那么可以直接通过树形 dp 的求最大次大值更新直径，也就是说 $d\gets\max(d,f_u+f_v+1),f_u\gets\max(f_u,f_v+1)$。此时 $u\to v$ 必然是一条割边，所以判定条件就是 $dfn_u<low_v$（$v$ 无法通过一条返祖边走到 $u$ 之上，说明这没有形成一个环）。
2. $u,v$ 构成了一条 $v\to u$ 的返祖边，那么 $v\to u$ 的链上组成一个环，也就是说 $u$ 是这个环的“根节点”。取出这个环并将 $u$ 作为第一个节点，断环为链复制一遍，相当于我们要选出两点 $i,j\in[1,2len],0<j-i\le \left\lfloor\frac{len}{2}\right\rfloor$，使得 $j-i+f_j+f_i$ 最大。固定 $j$，相当于求一个最大的 $i$ 满足 $i\ge j+\left\lfloor\frac{len}{2}\right\rfloor$，使得 $f_i-i$ 最大。这是一个滑动窗口状物，直接用优先队列维护就行了。最后记得用环上非根点的 $f$ 来更新 $f_u$。

总体来说虽然没有建出圆方树，但是借鉴了圆方树的思路（感觉仙人掌问题本质上就是分开处理圆点方点 $\to$ 割边与简单环的情况，和基环树有点像的）。往往就是在圆方树转化下把仙人掌问题用树上问题的思路解决。

```cpp
#include <bits/stdc++.h>
#define ALL(v) begin(v), end(v)
#define All(v, l, r) &v[l], &v[(r) + 1]
using i64 = int64_t;
using db = double;
using std::cin;
using std::cout;
constexpr int N = 5e4 + 5;

int n, m, tot, diam;
std::array<std::vector<int>, N> G;
std::array<int, N> f, fa, dfn, low;
std::array<int, N << 1> w, q;

auto dp_circle(int u, int v) {
   auto len = 1; w[1] = f[u];
   for (auto i = v; i != u; i = fa[i]) w[++len] = f[i];
   for (auto i = 1; i <= len; ++i) w[i + len] = w[i];

   auto head = 0, tail = 0; q[0] = 1;
   for (auto i = 2; i <= (len << 1); ++i) {
      while (head <= tail && i - q[head] > (len >> 1)) head++;
      diam = std::max(diam, w[i] + i + w[q[head]] - q[head]);
      while (head <= tail && w[q[tail]] - q[tail] < w[i] - i) tail--;
      q[++tail] = i;
   }

   for (auto i = 2; i <= len; ++i)
      f[u] = std::max(f[u], w[i] + std::min(i - 1, len - i + 1));
   return ;
}

auto tarjan(int u, int ff) -> void {
   dfn[u] = low[u] = ++tot;
   for (auto v : G[u]) {
   	if (v == ff) continue;
      if (!dfn[v])
         fa[v] = u, tarjan(v, u), low[u] = std::min(low[u], low[v]);
      else low[u] = std::min(low[u], dfn[v]);
      if (low[v] > dfn[u]) {
         diam = std::max(diam, f[u] + f[v] + 1);
         f[u] = std::max(f[u], f[v] + 1);
      }
   }
   for (auto v : G[u])
      if (v != ff && dfn[v] > dfn[u] && fa[v] != u) dp_circle(u, v);
   return ;
}

auto main() -> int {
   std::ios::sync_with_stdio(false);
   cin.tie(nullptr), cout.tie(nullptr);

   cin >> n >> m;
   for (auto i = 1, k = 0, u = 0, v = 0; i <= m; ++i) {
      cin >> k >> u;
      for (auto j = 2; j <= k; ++j)
         cin >> v, G[u].emplace_back(v), G[v].emplace_back(u), u = v;
   }
   tarjan(1, 0);
   cout << diam << "\n";
   return 0;
}
