> 每个获得奖金的人的直接上级必须获得至少 $1$ 的奖金。

这句话可以转化为每个获得奖金的人可以使得他们的下级可以有资格获得奖金。

我们按照 dfn 序从小到大进行 dp：
* 若当前 $u$ 不获得奖金，那么 $u$ 的子树也不会获得奖金。那么直接跳转到 $dfn_u+sz_u$ 位置进行 dp。
* 若当前 $u$ 获得奖金，那么跳转到 $dfn_u+1$ 进行 dp。同时获得奖金有两种情况：获得 $1$ 奖金或者获得 $c_i$ 奖金。

```cpp
#include <bits/stdc++.h>
using namespace std;

#define PII pair<int, int>
#define _for(i, a, b) for (int i = (a); i <= (b); i++)
#define _pfor(i, a, b) for (int i = (a); i >= (b); i--)
#define int long long
const int N = 3e5 + 5, M = 5005;

int n, m, p[N], c[N], din[N], sz[N], idx, f[M][M], vv[N];
vector<int> G[N]; 

void dfs(int u, int fa) {
  din[u] = ++idx; vv[idx] = u; sz[u] = 1;
  for (auto v : G[u]) {
    dfs(v, u);
    sz[u] += sz[v];
  } 
}

signed main() {
  cin >> n >> m;
  memset(f, -0x3f, sizeof f); 
  _for(i, 2, n) {
    int x; cin >> x;
    G[x].push_back(i);
  }
  _for(i, 1, n) cin >> p[i];
  _for(i, 1, n) cin >> c[i];
  dfs(1, 0);
  f[1][0] = 0;
  _for(i, 1, n) {
    _for(j, 0, m) {
      f[i + sz[vv[i]]][j] = max(f[i + sz[vv[i]]][j], f[i][j]);
      if (j + 1 <= m) f[i + 1][j + 1] = max(f[i + 1][j + 1], f[i][j]);
      if (j + c[vv[i]] <= m) f[i + 1][j + c[vv[i]]] = max(f[i + 1][j + c[vv[i]]], f[i][j] + p[vv[i]]); 
    }
  }
  int res = 0;
  _for(i, 0, m) res = max(res, f[n + 1][i]);
  cout << res << endl; 
}
```
