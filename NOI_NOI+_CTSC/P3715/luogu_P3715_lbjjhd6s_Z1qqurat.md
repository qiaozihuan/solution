启发：发现一些奇怪的不好处理的数据范围时，可以观察数据特殊性质，考虑“测试点分治”；矩阵乘法优化 dp 有时不只是 $[f_i]$，如果转移牵扯到多个前项的话考虑把相关项都列到矩乘的向量里就可以丝滑转化。

本题可以看作是 AC 自动机上 dp 的模板题，主要思路就是将不可出现串放上自动机，然后记录当前串长、目前匹配到的自动机上结点等信息，暴力/矩阵乘法优化枚举转移即可。

首先如果不管 $L$ 的大小，那么很容易想出解法：把忌讳词汇放上 AC 自动机，然后在自动机上 dp，设 $f_{i,j}$ 表示目前串长为 $i$，串尾已经匹配到了自动机上点 $j$ 的位置，求方案数。直接暴力枚举下一个用的基础词汇，在 trie 图上跳这个词汇即可（注意要满足 $u$ 的 fail 树上到根链没有任何一个忌讳词汇结尾结点，这可以通过建出 fail 树再 dfs 做到），这个下一个会跳到的结点可以预处理，$g_{i,j}$ 表示从自动机上点 $i$ 开始跳单词 $j$ 之后会到自动机上哪个点，如果跳的过程中遇到任何一个不合法点，那么该 $g_{i,j}$ 无效，设为 $-1$。暴力转移 $f$ 可以做到 $\mathcal{O}(nL\sum|S_{basic}|)$。可以通过前 $60$ 分。

考虑后面的 $40$ 分，基础词汇长度 $\le2$。如果基础词汇长度恰好为 $1$，那么可以矩阵乘法简单转移。但其实 $\le2$ 也是一样的，类似于斐波那契数列的转移，我们将 $[f_i,f_i+1]$ 放在一起，写一个大的转移矩阵 $h$（提前取出有效点个数 $cnt$，减少状态数可以减小常数），将 $f_{i,1\sim cnt}\to 1\sim cnt,f_{i+1,1\sim cnt}\to cnt+1\sim 2cnt$：

1. 对于 $i\in[cnt+1,2cnt],j\in[cnt+1,2cnt]$，$h_{i,j}$ 表示填长度为 $1$ 词汇的转移。
2. 对于 $i\in[1,cnt],j\in[cnt+1,2cnt]$，$h_{i,j}$ 表示填长度为 $2$ 词汇的转移。
3. 对于 $i\in[cnt+1,2cnt],j\in[1,cnt]$，$h_{i,j}$ 表示原样保留 $f_i$，直接填一个单位矩阵即可。
4. 对于 $i\in[1,cnt],j\in[1,cnt]$，$h_{i,j}$ 本来表示填长度为 $1$ 词汇的转移，但是**为了防止与情况 $1$ 算重，直接留白**。

于是我们写出转移矩阵后，对 $[f_0,f_1]$ 赋初值：$f_{0,1}=1,f_1$ 暴力手动转移即可（这里 $f_{0,1}$ 对应的是第一个自动机上有效点，也就是 $0$）。然后转移 $l$ 次，答案在左半段。

代码不小心写长了……不过我觉得我写得比较清楚就是了。

```cpp
#include <bits/stdc++.h>
#define ALL(v) begin(v), end(v)
#define All(v, l, r) &v[l], &v[(r) + 1]
using i64 = int64_t;
using std::cin;
using std::cout;
constexpr int N = 55, M = 105;
constexpr i64 P = 1e9 + 7;

int n, m, l, tot;
std::array<std::string, N> s; //basic words
std::array<std::array<int, 26>, M> tr;
std::array<int, M> nxt;
std::array<bool, M> tag;
std::array<std::vector<int>, M> T;
std::array<std::array<int, N>, M> g;
std::array<std::array<i64, M>, M> f;

auto insert(std::string s) {
   auto n = (int)s.size(), u = 0;
   for (auto i = 0; i < n; ++i) {
      auto k = s[i] - 'a';
      if (!tr[u][k]) tr[u][k] = ++tot;
      u = tr[u][k];
   }
   tag[u] = 1; return ;
}

auto build_fail() {
   std::queue<int> q;
   for (auto i = 0; i < 26; ++i)
      if (tr[0][i]) q.emplace(tr[0][i]);
   
   while (!q.empty()) {
      auto u = q.front(); q.pop();
      for (auto i = 0; i < 26; ++i) {
         auto v = tr[u][i];
         if (v) nxt[v] = tr[nxt[u]][i], q.emplace(v);
         else tr[u][i] = tr[nxt[u]][i];
      }
   }

   for (auto i = 1; i <= tot; ++i)
      T[nxt[i]].emplace_back(i);
   return ;
}

auto dfs(int u) -> void {
   for (auto v : T[u])
      tag[v] |= tag[u], dfs(v);
   return ;
}

auto init_trans() {
   for (auto i = 0; i <= tot; ++i) {
      if (tag[i]) continue;
      for (auto j = 1; j <= n; ++j) {
         auto len = (int)s[j].size(), u = i;
         for (auto k = 0; k < len; ++k) {
         	if (tag[u]) {
         		u = -1; break;
				}
            u = tr[u][s[j][k] - 'a'];
         }
         if (u == -1) g[i][j] = -1;
         else g[i][j] = (tag[u] ? -1 : u);
      }
   }
   return ;
}

auto solve_small() { //l<=100
   f[0][0] = 1;
   for (auto i = 0; i < l; ++i) { //current length
      for (auto j = 0; j <= tot; ++j) { //current node on ACAM
         if (tag[j] || !f[i][j]) continue;
         for (auto k = 1; k <= n; ++k) { //next basic word
            auto v = g[j][k];
            if (v > -1 && !tag[v] && i + s[k].size() <= l)
               (f[i + s[k].size()][v] += f[i][j]) %= P;
         }
      }
   }
   auto ans = (i64)0;
   for (auto i = 0; i <= tot; ++i)
		if (!tag[i]) ans = (ans + f[l][i]) % P;
   cout << ans << "\n";
   return ;
}

int cnt;
std::array<int, M> id, pt;

struct Matrix {
   std::array<std::array<i64, M << 1>, M << 1> a;
   auto init() {
      for (auto &i : a) std::fill(ALL(i), 0);
   }
   auto init_I() {
      init();
      for (auto i = 1; i <= (cnt << 1); ++i) a[i][i] = 1;
   }
   Matrix operator* (const Matrix &y) const {
      Matrix z; z.init();
      for (auto k = 1; k <= (cnt << 1); ++k) {
         for (auto i = 1; i <= (cnt << 1); ++i) {
            for (auto j = 1; j <= (cnt << 1); ++j)
               (z.a[i][j] += a[i][k] * y.a[k][j] % P) %= P;
         }
      }
      return z;
   }
};
Matrix operator^ (Matrix x, int y) {
   Matrix ret; ret.init_I();
   for (; y; x = x * x, y >>= 1)
      if (y & 1) ret = ret * x;
   return ret;
}
Matrix h;

auto init_h() {
	std::fill(ALL(id), -1);
   for (auto i = 0; i <= tot; ++i)
      if (!tag[i]) pt[++cnt] = i, id[i] = cnt;
   for (auto i = 1; i <= cnt; ++i) {
      for (auto j = 1; j <= n; ++j) {
         auto k = g[pt[i]][j];
         if (k < 0) continue;
         if (s[j].size() == 1) h.a[i + cnt][id[k] + cnt]++;
         else h.a[i][id[k] + cnt]++;
      }
   }
   for (auto i = 1; i <= cnt; ++i) h.a[i + cnt][i] = 1;
   return ;
}

std::array<i64, M << 1> dp;

auto operator* (std::array<i64, M << 1> x, Matrix y) {
   std::array<i64, M << 1> z; std::fill(ALL(z), 0);
   for (auto i = 1; i <= (cnt << 1); ++i) { //column
      for (auto j = 1; j <= (cnt << 1); ++j) { //row
         (z[i] += x[j] * y.a[j][i] % P) % P;
      }
   }
   return z;
}

auto solve_big() {
   init_h();
   dp[1] = 1;
   for (auto i = 1; i <= n; ++i) {
      if (s[i].size() == 2) continue;
      auto u = tr[0][s[i][0] - 'a'];
      if (!tag[u]) dp[id[u] + cnt]++;
   }
   h = h ^ l, dp = dp * h;
   auto ans = (i64)0;
   for (auto i = 1; i <= cnt; ++i) ans = (ans + dp[i]) % P;
   cout << ans << "\n";
   return ;
}

auto main() -> int {
   std::ios::sync_with_stdio(false);
   cin.tie(nullptr), cout.tie(nullptr);

   cin >> n >> m >> l;
   for (auto i = 1; i <= n; ++i) cin >> s[i];
   for (auto i = 1; i <= m; ++i) {
      std::string t; cin >> t, insert(t);
   }
   build_fail(), dfs(0), init_trans();
   if (l <= 100) solve_small();
   else solve_big();
   return 0;
}
