## [P4895 独钓寒江雪](https://www.luogu.com.cn/problem/P4895)

### 题目大意

给定一棵无根树，求其中本质不同的独立集的个数。

### 题目思路

首先这是一个无根树，为了避免计算重复，我们选择重心为根计算答案。如果重心有两个，我们最后考虑如何进行答案合并。

现在开始计数。定义 $f_{i,0/1}$ 表示以 $i$ 为根且 $i$ 为黑色或者白色的方案数。显然从 $u$ 的子节点 $v$ 转移到 $u$ 有：$f_{u,0}=\sum f_{v,0}+f_{v,1}$ 和 $f_{u,1}=\sum f_{v,0}$。

但事实上答案会算重复。我们这样思考，如果 $u$ 有三个子节点全部同构，那么这三个子节点选择情况 $[3,3,2]$ 和选择情况 $[3,2,3]$ 其实是一样的，也就是计算时需要将这种情况去除。数字在这里代表独立集的形态。

形式化的，如果 $u$ 有 $k$ 个子节点全部同构，则子节点的 $f_0$ 和 $f_1$ 都相同，现在每个子节点都可以从 $f_0+f_1$ 或 $f_0$ 种方案中选择一种独立集情形，但是不能出现 $[3,3,2]$ 和 $[3,2,3]$ 这种排序后是一样的情况。 则方案数为 $\binom{f_0+f_1+k-1}{k}$ 种。

处理完重心为根的答案后，考虑合并两个重心（两个重心一定被一条边相连）：

* 若这两个重心为根的子树同构，那么一个重心可以染黑，另一个可以染白。或者两个都染白色，此时需要考虑去重，方案数为 $\binom{f_0+1}{2}$。
* 若这两个重心为根的子树不同构，此时没有重复。

```cpp
#include <bits/stdc++.h>
using namespace std;

#define int long long
#define PII pair<int, int>
#define _for(i, a, b) for (int i = (a); i <= (b); i++)
#define _pfor(i, a, b) for (int i = (a); i >= (b); i--)

const int N = 1e6 + 5, mod = 998244857, Mod = 1e9 + 7;

int n, prime[N], cnt, vis[N], sz[N], szw[N], rt1, rt2, maxn[N];
int f[N], invfac[N], fac[N], g[N][2];
vector<int> G[N];

int qpow(int a, int k, int p) {
  int res = 1;
  while (k) {
    if (k & 1) res = res * a % p;
    a = a * a % p;
    k >>= 1;
  }
  return res;
}

mt19937 rnd(time(0));

void init(int n) {
  fac[0] = 1;
  _for(i, 1, N - 5) fac[i] = fac[i - 1] * i % Mod;
  invfac[N - 5] = qpow(fac[N - 5], Mod - 2, Mod);
  _pfor(i, N - 6, 0) invfac[i] = invfac[i + 1] * (i + 1) % Mod;
  _for(i, 2, n) {
    if (!vis[i]) prime[++cnt] = i;
    for (int j = 1; j <= cnt && i * prime[j] <= n; j++) {
      vis[i * prime[j]] = 1;
      if (i % prime[j] == 0) break;
    } 
  }
  shuffle(prime + 1, prime + cnt + 1, rnd);
}

void init_G(int u, int fa) {
  sz[u] = 1;
  for (auto v : G[u]) {
    if (v == fa) continue;
    init_G(v, u);
    sz[u] += sz[v];
  }
}

void find_root(int u, int fa) {
  int res = 0;
  for (auto v : G[u]) {
    if (v == fa) continue;
    find_root(v, u);
    res = max(res, sz[v]);
  }
  res = max(res, n - sz[u]);
  maxn[u] = res;
}

void dfs(int u, int fa) {
  szw[u] = 1;f[u] = 1;
  for (auto v : G[u]) {
    if (v == fa) continue;
    dfs(v, u); szw[u] += szw[v];
    f[u] = (f[u] + f[v] * prime[szw[v]] % mod) % mod; 
  }
}

int C(int n, int m) {
  int res = 1;
  _pfor(i, n, n - m + 1) res = res * (i % Mod) % Mod;
  res = res * invfac[m] % Mod;
  return res;
}

PII Ft[N];

void dp(int u, int fa) {
  int tot = 0;
  for (auto v : G[u]) {
    if (v == fa) continue;
    dp(v, u);
  }
  for (auto v : G[u]) {
    if (v == fa) continue;
    Ft[++tot] = {f[v], v};
  }
  sort(Ft + 1, Ft + tot + 1);
  g[u][0] = g[u][1] = 1;
  _for(i, 1, tot) {
    int r = i - 1;
    while (r + 1 <= tot && Ft[r + 1].first == Ft[i].first) r++;
    g[u][0] = g[u][0] * C(r - i + 1 + g[Ft[r].second][0] + g[Ft[r].second][1] - 1, r - i + 1) % Mod;
    g[u][1] = g[u][1] * C(r - i + 1 + g[Ft[r].second][0] - 1, r - i + 1) % Mod;
    i = r;
  } 
}

signed main() {
  cin >> n; init(N - 5);
  _for(i, 1, n - 1) {
    int u, v;
    cin >> u >> v;
    G[u].push_back(v);
    G[v].push_back(u);
  } 
  init_G(1, 0);
  find_root(1, 0);
  int all_min = 2e9;
  _for(i, 1, n) all_min = min(all_min, maxn[i]);
  _for(i, 1, n) {
    if (maxn[i] == all_min) {
      if (!rt1) rt1 = i;
      else rt2 = i;
    }
  }
  if (rt2 == 0) {
    dfs(rt1, 0);
    dp(rt1, 0);
    cout << (g[rt1][0] + g[rt1][1]) % Mod << endl;
  }
  else {
    dfs(rt1, rt2); dfs(rt2, rt1);
    dp(rt1, rt2); dp(rt2, rt1);
    if (f[rt1] == f[rt2]) cout << (C(g[rt1][0] + 1, 2) + g[rt1][0] * g[rt2][1] % Mod) % Mod << endl;
    else cout << (g[rt1][0] * g[rt2][0] % Mod + g[rt1][0] * g[rt2][1] % Mod + g[rt1][1] * g[rt2][0] % Mod) % Mod << endl;
  }
}
```
