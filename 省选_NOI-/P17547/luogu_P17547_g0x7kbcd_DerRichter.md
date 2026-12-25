## 题意

给定一棵树，你可以加一条边，然后在树上游走，最小化经过所有点的路径长度。

$1 \le n \le 5 \times 10 ^ 5$。

## 思路

我们首先考虑不加边的情况。此时的最优游走路径为：
- 从起点到终点的路径只走一遍；
- 其他路径都走两遍。

所以不加边的情况下，答案即为：$2 (N - 1) - L$。其中 $L$ 表示起点到终点的路径长度。

显然我们需要最大化 $L$。所以，沿着**直径**走，一定是最优的情况。

而添加了一条边之后，易知树变为了一棵基环树。在上面的讨论中，树上每条边的经过次数只有可能为一次或两次。这时自然就有一个问题：能否不经过环上的某条边？

下面按照这个问题的答案来分类讨论。

:::info[第一种情况：最优游走路径始终不经过某条边]

显然我们可以删去这条边，这时就变为了上面的情况。我们考虑先不加边，仅仅只删去这条边。这样，这棵树会变为两个连通块。显然，若此时加边，可以把这条新边连在两个连通块的直径的端点上。这样就可以延续两个连通块的答案。设两连通块的直径分别为 $d_1, d_2$，则加边之后的最优路径长度

$$
L = d_1 + d_2 + 1
$$

如何求出答案？答案由一棵子树的直径和整棵树去掉这棵子树后的直径相关。而子树直径是容易求出的，这个请读者自己推导并实现。难点在去子树直径上。读者可以尝试先自己思考，再来看解答。

下文默认 $w$ 为 $u$ 的儿子。定义 $upD_u$ 表示从 $u$ 往根方向走的最大距离（不同于**深度**），$downD_u$ 表示从 $u$ 往子树方向走的最大距离（等同于**高度**）。则

$$
upD_v = \max (upD_u, \max _ {w \neq v} downD_w) + 1
$$

即从 $u$ 出发往各个方向（除了 $v$ 子树方向）走的最远距离 $+1$。$downD_u$ 就表示高度，是容易求出的。

定义 $up_u$ 表示，将边 $(fa_u, u)$ 删去后，$fa_u$ 连通块内的直径长度。$u = 1$ 时我们钦定其为 $0$。定义 $down_u$ 表示以 $u$ 为根的子树直径长度。则

$$
up_v = \max \begin {cases} up_u \\ \max \limits _ {w \neq v} down_w \\ k_1 + k_2 \end {cases}
$$

其中 $k_1, k_2$ 为

$$
\Big \{ upD_u, downD_w \Big \}, \qquad w \neq v
$$

的最大和次大值。

分别代表了三种情况：
- 继承 $u$ 的答案；
- $u$ 的其他儿子子树的直径最大值；
- $u$ 往两个方向走（除 $v$ 子树方向）的最大长度之和。

按照这个转移式做换根 DP 即可。最后答案为：

$$
2(N - 1) - [\max (up_u + down_u) + 1]
$$
:::

::::info[第二种情况：走完整个环]
显然此时起点和终点会在同一棵子树内。因为如果不在同一棵子树内，那么因为这个点所在的子树的根节点间有两条可用路径，所以必定存在一条路径经过偶数次，另一条经过奇数次。而只需在经过偶数次的路径上随便找一条边删去，即可构成一棵树，此时的游走路径长度一定更优。

我们考虑两条路径：
- $P_1$：加边后形成的环上的原树边组成的路径；
- $P_2$：连接起点和终点的路径。

在游走中，这两条路径和新加的边都只会经过一次。

我们假设 $P_1, P_2$ 不共享边，且恰好相交于一个点 $u$。

:::info[为什么能够这样假设？]
因为 $P_1, P_2$ 和新边在最优游走中都只经过一次，所以我们需要最大化：

$$
\lvert P_1 \Delta P_2 \rvert + 1
$$

其中 $P_1 \Delta P_2$ 表示只属于 $P_1$ 或 $P_2$ 的边。

考虑 $P_1, P_2$ 完全不相交的情况。这里在原图上考虑。必定存在一条路径连接 $P_1, P_2$ 两条路径。我们在这条路径上选择一条边删除，树被分为两个连通块。然后重新考虑新增边。此时

$$
L = D_1 + D_2 + 1 \ge |P_1| + |P_2| + 1 = |P_1 \Delta P_2| + 1
$$

所以这种方案一定不优于第一种情况的方案。

然后考虑 $P_1, P_2$ 共边的情况。设两条路径如下：

$$
s_1 \Rightarrow x \Rightarrow y \Rightarrow e_1
$$

$$
s_2 \Rightarrow x \Rightarrow y \Rightarrow e_2
$$

此时我们可以重新构造路径：

$$
s_1 \Rightarrow x \Rightarrow s_2
$$

$$
e_1 \Rightarrow y \rightarrow e_2
$$

此时两条路径的 $\Delta$ 值是相等的。而这样重新构造出的路径完全不相交。这又回到了上一种情况。
:::

于是我们可以求出从 $u$ 出发沿着各个方向走的前四大之和。就是

$$
\Big \{ upD_u, downD_v + 1 \Big \}
$$


的前四大之和。最后，求出这个最大值 $M = |P_1| + |P_2| + 1$ 之后，答案即为：

$$
M + 2(N - M) = 2N - 1 - (|P_1| + |P_2|)
$$
::::

两种答案取较小值即可。一定要取最小值。

:::info[代码]
```cpp
#include <bits/stdc++.h>

using namespace std;
using ll = long long;

const int MAXN = 5e5 + 10;

int n, high[MAXN], down[MAXN], up[MAXN], upd[MAXN], ans, sum;
vector<int> g[MAXN];
array<int, 3> mx[MAXN];

void chkmax(pair<int, int> &res, int k) {
  if (k >= res.first) res.second = res.first, res.first = k;
  else if (k > res.second) res.second = k;
}

void chkmax(array<int, 3> &res, int k) {
  auto &[mx1, mx2, mx3] = res;
  if (k >= mx1) mx3 = mx2, mx2 = mx1, mx1 = k;
  else if (k >= mx2) mx3 = mx2, mx2 = k;
  else if (k > mx3) mx3 = k;
}

void chkmax(array<int, 4> &res, int k) {
  for (int i = 0; i < 4; i++) {
    if (k >= res[i]) {
      for (int j = 3; j > i; j--) res[j] = res[j - 1];
      res[i] = k;
      break;
    }
  }
}

int dfs(int u, int fa) {
  mx[u] = {0, 0, 0}, high[u] = down[u] = 0;
  for (int v : g[u]) {
    if (v == fa) continue;
    dfs(v, u);
    down[u] = max(down[u], down[v]);
    chkmax(mx[u], high[v] + 1);
  }
  auto &[mx1, mx2, mx3] = mx[u];
  down[u] = max(down[u], mx1 + mx2);
  return high[u] = mx1;
}

void solve(int u, int fa) {
  pair<int, int> kmx = {0, 0};
  array<int, 4> val = {0, 0, 0, 0};
  if (fa) chkmax(val, upd[u]);
  for (int v : g[u]) {
    if (v == fa) continue;
    chkmax(kmx, down[v]);
    chkmax(val, high[v] + 1);
  }
  sum = max(sum, val[0] + val[1] + val[2] + val[3]);
  array<int, 3> now = mx[u];
  chkmax(now, upd[u]);
  for (int v : g[u]) {
    if (v == fa) continue;
    auto [mx1, mx2, mx3] = now;
    int kmx1 = mx1, kmx2 = mx2;
    if (mx1 == high[v] + 1) kmx1 = kmx2, kmx2 = mx3;
    else if (mx2 == high[v] + 1) kmx2 = mx3;
    upd[v] = kmx1 + 1;
    up[v] = max({up[u], kmx1 + kmx2, kmx.first == down[v] ? kmx.second : kmx.first});
    ans = max(ans, up[v] + down[v] + 1);
    solve(v, u);
  }
}

void Solve() {
  cin >> n;
  for (int i = 1; i <= n; g[i++].clear());
  for (int i = 1, u, v; i < n; i++) {
    cin >> u >> v;
    g[u].push_back(v);
    g[v].push_back(u);
  }
  dfs(1, 0);
  up[1] = upd[1] = ans = sum = 0;
  solve(1, 0);
  cout << min(2 * (n - 1) - ans, 2 * n - sum - 1) << '\n';
}

int main() {
  cin.tie(0)->sync_with_stdio(0);
  int T;
  for (cin >> T; T--; Solve());
  return 0;
}
```
:::
