https://www.luogu.com.cn/problem/P17878

看见中位数先考虑二分答案 $x$。

定义一个连通块其内部点权和如果大于等于 $x$ 贡献就是 $1$，否则是 $-1$，方便地给她设个函数叫 $val$。

问有没有构造方案使得所有连通块的贡献之和大于 $0$。

我们考虑在树上做一个自底向上的 dp。

随便设个状态 $f_u[0/1]$ 表示考虑子树 $u$，第二维代表当前选的块数的奇偶性。

每个状态维护若干二元组 $(s,d)$，$s$ 表示所有内部块的贡献和，$d$ 表示 $u$ 所在的开放的块的权。

初始状态 $f_u[1]=\{(0,w_u)\}$。

对于一对父子关系 $(u,v)$，取出两个状态 $(s_u,d_u,p_u)\in f_u,(s_v,d_v,p_v)\in f_v$，转移显然：

$$
f_u\leftarrow (s_u+s_v,d_u+d_v,p_u\oplus p_v\oplus 1)\\
f_u\leftarrow (s_u+s_v+val(d_v),d_u,p_u\oplus p_v)
$$

显然不能保留所有状态，对于同一奇偶性 $p$，假若两个状态：

$$
(s_1,d_1),\quad (s_2,d_2)
$$

若 $s_1\ge s_2$ 且 $d_1\ge d_2$，则前者严格偏序后者，后者直接扔掉。

这个劲还不够大，我们发现如果 $s_1\ge s_2 + 2$，那后者永远不如前者，因为当前开放块贡献最大为 $1$，最小为 $-1$，差为 $2$，这无法抵消前者的优势。

所以我们求当前 $f_u[p]$ 中的最大 $S$，找到 $s=S$ 中 $d$ 最大的和 $s=S-1$ 中 $d$ 最大的，保留这两个即可。

复杂度 $\mathcal{O}(n\log V)$，这么一说这题好像还挺套路的。

:::success[参考实现]
本代码常数挺大的，但是可读性比较高，实际提交把 vector 换成静态数组即可通过，请自行实现。

```cpp
#include <bits/stdc++.h>
#define int long long
#define pii pair<int, int>
using namespace std;

const int MAXN = 1e5 + 10;
const int inf = 2e18;

struct State { int s, d; };

int X, n, val[MAXN];
vector<State> f[MAXN][2];
vector<int> adj[MAXN];

inline int getval(int w) { return w >= X ? 1 : -1; }

inline void compress(vector<State> &vec, vector<State> &res) {
   if (vec.empty()) return;
   int maxs = -inf;
   for (auto &st : vec) maxs = max(maxs, st.s);
   int d0 = -inf, d1 = -inf;
   for (auto &st : vec) {
      if (st.s == maxs) d0 = max(d0, st.d);
      else if (st.s == maxs - 1) d1 = max(d1, st.d);
   }
   res.clear();
   if (d0 != -inf) res.push_back({maxs, d0});
   if (d1 != -inf) res.push_back({maxs - 1, d1});
}

inline void dfs(int u, int pre) {
   f[u][0].clear(), f[u][1].clear();
   f[u][1].push_back({0, val[u]});
   static vector<State> cand[2];
   for (int v : adj[u]) {
      if (v == pre) continue;
      dfs(v, u);
      cand[0].clear(), cand[1].clear();
      for (int pu = 0; pu < 2; pu ++)
         for (auto &A : f[u][pu])
            for (int pv = 0; pv < 2; pv ++)
               for (auto &B : f[v][pv]) {
                  cand[pu ^ pv ^ 1].push_back({A.s + B.s, A.d + B.d});
                  cand[pu ^ pv].push_back({A.s + B.s + getval(B.d), A.d});
               }
      for (int p = 0; p < 2; p ++) compress(cand[p], f[u][p]);
   }
}

inline bool check(int x) {
   X = x; dfs(1, 0);
   for (auto &st : f[1][1])
      if (st.s + getval(st.d) > 0) return true;
   return false;
}

inline void solve() {
   cin >> n;
   int L = 0, R = 0;
   for (int i = 1; i <= n; i ++) {
      cin >> val[i];
      L += val[i], R += abs(val[i]);
   }
   for (int i = 1; i <= n; i ++) adj[i].clear();
   for (int i = 1; i < n; i ++) {
      int u, v; cin >> u >> v;
      adj[u].push_back(v), adj[v].push_back(u);
   }
   int l = L - 5, r = R + 5, ans = -1;
   while (l <= r) {
      int mid = (l + r) / 2;
      if (check(mid)) l = mid + 1, ans = mid;
      else r = mid - 1;
   }
   cout << ans << '\n';
}

signed main() {
   cin.tie(0) -> sync_with_stdio(0);
   int C, T; cin >> C >> T;
   while (T --) solve();
}
```
:::
