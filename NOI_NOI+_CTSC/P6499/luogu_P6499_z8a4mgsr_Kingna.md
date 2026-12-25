可以观察到 $k>\sqrt n$ 直接有解。设根节点深度为 $0$，也就是深度大于 $k$ 的部分全部斩了。再观察到第 $i$ 次标记一定在深度 $i$，一定互不相同。再观察将标记放在节点 $x$，那么节点 $x$ 内的所有深度为 $k$ 的节点不再可达。我们的目标就是在深度 $1
\sim k$ 各选定一个节点，放标记，使得所有深度为 $k$ 的节点不再可达。

用状压 dp 完成。复杂度是 $O(n2^k)$ 的！

```cpp
#include <bits/stdc++.h>
using namespace std;

#define int long long
#define PII pair<int, int>
#define _for(i, a, b) for (int i = (a); i <= (b); i++)
#define _pfor(i, a, b) for (int i = (a); i >= (b); i--)

const int N = 405;

int n, k, L[N], R[N], son[N], dep[N], idx, vis[N], f[N][1000000], fat[N];
vector<PII> has[N];
vector<int> G[N]; 

void dfs(int u, int fa, int depth) {
  vis[u] = 1; fat[u] = fa; dep[u] = depth;
  if (dep[u] >= k) {
    L[u] = idx + 1; idx++; R[u] = idx; 
    return; 
  }
  L[u] = idx + 1;
  for (auto v : G[u]) {
    if (v == fa) continue;
    son[u]++;
    dfs(v, u, depth + 1);
  }
  R[u] = idx;
}

signed main() {
  cin >> n >> k;
  if (k >= 20) puts("DA"), exit(0);
  _for(i, 1, n - 1) {
    int u, v;
    cin >> u >> v;
    G[u].push_back(v);
    G[v].push_back(u);
  }
  dfs(1, 0, 0);
  _for(i, 1, n) if (vis[i] && i != 1) has[L[i]].push_back({R[i], dep[i]});
  f[0][0] = 1;
  _for(i, 1, idx) {
    _for(j, 0, (1 << k) - 1) {
      for (auto v : has[i]) {
        if ((j & (1 << (v.second - 1))) == 0) f[v.first][j | (1 << (v.second - 1))] |= f[i - 1][j];
      }
    } 
  }
  int res = 0;
  _for(i, 0, (1 << k) - 1) res |= f[idx][i];
  if (res) puts("DA");
  else puts("NE");
}
```
