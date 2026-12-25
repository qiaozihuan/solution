我会 $0$ 个 trick。

#### Statement

给定一棵树，每个点有点权 $a_i$，小 A 可以修改树上的任意**一个**点权为 $\Z$ 中的任意数，小 B 会在修改之前和修改之后分别选择树的最大独立集 $S$ 和 $S'$，小 A 希望 $|S \Delta S'|$ 尽量小，小 B 希望 $|S \Delta S'|$ 尽量大，求两人使用最优策略时，最终 $|S \Delta S'|$ 的值。$n \le 10^6$。

#### Solution

考虑 $f_{u,0/1}$ 表示 $u$ 子树内选 $u$ 或不选 $u$ 点权和的最大值。转移是简单的，即 $f_{u,0} \gets \sum\limits_{v \in \operatorname{son}(u)} \max(f_{v,0},f_{v,1})$，$f_{u,1} \gets a_u+\sum\limits_{v \in \operatorname{son}(u)} f_{v,0}$。然而你发现如果 $f_{u,0} \ge f_{u,1}$ 的话，选不选 $u$ 对答案不会造成影响，且在最优策略下一定会不选 $u$。但是如果 $f_{u,0}<f_{u,1}$，那么 $S$ 和 $S'$ 在经过小 A 的修改之下是可以一个包含 $u$ 一个不包含 $u$ 的，因此考虑 $g_u$ 表示强制反转 $u$ 集合对称差的最小值，则 $g_u \gets 1+\sum\limits_{v \in \operatorname{son}(u)} g_v \cdot [f_{v,0}<f_{v,1}]$。直接做是 $\mathcal O(n^2)$ 的，换根可以做到 $\mathcal O(n)$。

#### code

```cpp
constexpr int Maxn = 1e6 + 5;

int n, a[Maxn], g[Maxn];
int64 f[Maxn][2];
vector <int> G[Maxn];

void dfs(int u, int fa) {
  f[u][1] = a[u]; g[u] = 1;
  for (int v : G[u]) {
    if (v == fa) continue;
    dfs(v, u);
    f[u][0] += max(f[v][0], f[v][1]);
    f[u][1] += f[v][0];
    g[u] += (f[v][0] < f[v][1]) * g[v];
  }
}

void dp(int u, int fa) {
  for (int v : G[u]) {
    if (v == fa) continue;
    int64 fv0 = f[v][0], fv1 = f[v][1];
    g[v] += (f[u][0] - max(fv0, fv1) < f[u][1] - fv0 ? g[u] - (fv0 < fv1) * g[v] : 0);
    f[v][1] = fv1 + f[u][0] - max(fv0, fv1);
    f[v][0] = fv0 + max(f[u][1] - fv0, f[u][0] - max(fv0, fv1));
    dp(v, u);
  }
}

void Main() {
  n = readInt();
  for (int i = 1; i <= n; i++) {
    a[i] = readInt();
  }
  for (int i = 1; i < n; i++) {
    int u = readInt(), v = readInt();
    G[u].push_back(v), G[v].push_back(u);
  }
  dfs(1, 0); dp(1, 0);
  int ans = 0;
  for (int u = 1; u <= n; u++) {
    if (f[u][0] ^ f[u][1]) ans = max(ans, g[u]);
  }
  writeInt(ans), putchar('\n');
  for (int u = 1; u <= n; u++) {
    f[u][0] = f[u][1] = g[u] = 0;
    G[u].clear();
  }
}
```
