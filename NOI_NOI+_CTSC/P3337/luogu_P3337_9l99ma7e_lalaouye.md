本题难度不高，但是考到了很多内容。

首先这道题我们令 $x_i$ 表示在序列第 $i$ 号位置上建了多少座塔，那么我们要求 $\min \sum c_ix_i$，限制是 $x_i\ge0$ 且对于第 $i$ 个限制我们要求 $\sum_{j=L_i}^{R_i}x_j\ge D_i$。

我们发现这是很经典的线性规划，这是一个求 $\min$ 的东西，我们自然想到去对偶。对偶后的问题，就是要求 $\max\sum D_iy_i$，并且对于第 $i$ 个限制我们要求 $\sum_{j=1}^n [L_j\le i\le R_j]\le c_i$，且要求 $y_i\ge 0$。

以防你不知道这个是怎么得到的，我们有经典的两个问题：

1. 限制为 $x\ge 0,Ax\le b$ 求 $\max c^Tx$。
2. 限制为 $y\ge 0,A^Ty\ge c$，求 $\min b^Ty$。

这两个问题等价。第一次看到可能会头大，~~其实我也不会证~~，但是感性理解一下就是 $y_i$ 其实相当于是第 $i$ 个限制的权重，然后凑一凑，总之最后有强对偶定理：$\max c^Tx=\min b^Ty$。

对这个很熟悉的人其实写出线性规划就能反应出对偶后的限制是区间覆盖次数的问题，因为矩阵 $A$ 的形式很特殊。

然后其实可以直接单纯型了。但是对于这种东西，如果我们可以证明存在最优整数解那么我们可以考虑费用流，比如说这道题，发现整数其实就够了，那么考虑建立费用流模型，一个位置至多被覆盖 $c_i$ 次，有 $m$ 种区间，每种区间有 $D_i$ 的价值，求最大价值和。

这是一个经典的费用流模型，最暴力的方法是直接上下界，但是由于其没有上界，所以我们可以使用一些魔法避开上下界费用流。首先我们还是 $(i,i+1)$ 连边，但是容量和思想是我们需要思考的。首先显然我们令 $(i,i+1)$ 中流过的流量为到 $i$ 这个位置富余的“区间容量”，然后我们在图中，对于一个区间我们考虑连 $(l,r+1,\inf,d)$，对于每个点富余数量的把控，我们可以考虑差分，若 $c_{i+1}>c_i$，就连 $(S,i+1,c_{i+1}-c_i,0)$，若 $c_{i+1}<c_i$ 则连边 $(i,T,c_i-c_{i+1},0)$，不难证明这样连边是对的。

最后发现 spfa 的费用流复杂度是 $\mathcal{O}(nmf)$，跑步过去。我们考虑使用 dijkstra 优化费用流，但是这道题我们把费用取相反数后求最短路会存在负边权，这是不允许的。所以我们可以采取类似 Johnson 全源最短路的方法，利用最短路极为优秀的性质对于边 $(u,v)$ 满足 $d_u+w\ge d_v$，我们先用 spfa $\mathcal{O}(nm)$ 求最短路，令最短距离数组为 $h$，然后令 $w\leftarrow w+h_u-h_v$，不难证明这样是非负的，并且最后答案减去 $h_T$ 即可。

然而在费用流过程中可能会解锁一些新的反向边，我们发现直接让 $h_i\leftarrow h_i+d_i$ 求好了，证明可以自己推一推，我这边就不写了，主要还是利用最短路优秀的性质。

代码：

```cpp
#include <bits/stdc++.h>
#define int long long
#define rep(i, l, r) for (int i (l); i <= (r); ++ i)
#define rrp(i, l, r) for (int i (r); i >= (l); -- i)
#define eb emplace_back
using namespace std;
#define pii pair <int, int>
#define inf 1000000000000000
#define ls (p << 1)
#define rs (ls | 1)
constexpr int N = 1e5 + 5, M = 1e6 + 5, B = 305, P = 1e9 + 7;
typedef long long ll;
typedef unsigned long long ull;
inline int rd () {
  int x = 0, f = 1;
  char ch = getchar ();
  while (! isdigit (ch)) {
    if (ch == '-') f = -1;
    ch = getchar ();
  }
  while (isdigit (ch)) {
    x = (x << 1) + (x << 3) + (ch ^ 48);
    ch = getchar ();
  }
  return x * f;
}
int qpow (int x, int y, int p = P) {
  int ret (1);
  for (; y; y >>= 1, x = x * x % p) if (y & 1) ret = ret * x % p;
  return ret;
}
int n, m, c[N];
int to[N], cap[N], nxt[N], val[N], h[N], H[N], dis[N], tot (1);
void add (int u, int v, int w, int c) {
  to[++ tot] = v;
  cap[tot] = w;
  val[tot] = c;
  nxt[tot] = h[u];
  h[u] = tot;
  to[++ tot] = u;
  cap[tot] = 0;
  val[tot] = -c;
  nxt[tot] = h[v];
  h[v] = tot;
}
int s, t;
bool vis[N];
void spfa () {
  rep (i, 0, t) H[i] = inf;
  queue <int> q;
  H[s] = 0; q.push (s);
  while (! q.empty ()) {
    int u (q.front ()); q.pop (); vis[u] = 0;
    for (int i (h[u]); i; i = nxt[i]) {
      int v (to[i]), w (cap[i]), c (val[i]);
      if (! w || H[v] <= H[u] + c) continue;
      H[v] = H[u] + c;
      if (! vis[v]) q.push (v), vis[v] = 1;
    }
  }
}
int incf[N], pre[N];
int dij () {
  priority_queue <pii> q;
  rep (i, 0, t) incf[i] = 0, dis[i] = inf, vis[i] = 0;
  dis[s] = 0, incf[s] = inf;
  q.push (pii (0, s));
  while (! q.empty ()) {
    int u (q.top ().second); q.pop ();
    if (vis[u]) continue; vis[u] = 1;
    for (int i (h[u]); i; i = nxt[i]) {
      int v (to[i]), w (cap[i]), c (val[i]);
      c += H[u] - H[v];
      if (! w || dis[v] <= dis[u] + c) continue;
      dis[v] = dis[u] + c;
      pre[v] = i;
      incf[v] = min (incf[u], w);
      q.push (pii (-dis[v], v));
    }
  } return incf[t];
}
int MCMF () {
  spfa ();
  int ans (0);
  while (dij ()) {
    rep (i, 0, t) H[i] += dis[i];
    ans += incf[t] * H[t];
    int u (t);
    while (u != s) {
      int i (pre[u]);
      cap[i] -= incf[t];
      cap[i ^ 1] += incf[t];
      u = to[i ^ 1];
    }
  } return ans;
}
int32_t main () {
  // freopen ("1.in", "r", stdin);
  // freopen ("1.out", "w", stdout);
  n = rd (), m = rd ();
  rep (i, 1, n) c[i] = rd ();
  t = n + 2;
  rep (i, 1, n) add (i, i + 1, inf, 0);
  add (0, 1, c[1], 0);
  rep (i, 2, n) {
    int v (c[i] - c[i - 1]);
    if (v == 0) continue;
    if (v < 0) add (i, t, -v, 0);
    else add (0, i, v, 0); 
  }
  add (n + 1, t, c[n], 0);
  rep (i, 1, m) {
    int l (rd ()), r (rd ()), d (rd ());
    add (l, r + 1, inf, -d);
  } cout << - MCMF ();
}
```
