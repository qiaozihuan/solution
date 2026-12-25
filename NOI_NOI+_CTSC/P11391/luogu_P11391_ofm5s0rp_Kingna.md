我们发现一条回路是多个三角形拼接形成的环状结构。

我们将有公共边的三角形连边，形成一颗树，求出树中的连通块数量。

如何将有公共边的三角形连边？考虑顶点 $u$ 的所有出边 $(u,v_i)$，将每个 $(u,v_i)$ 两侧的三角形连边。

如何求出连通块的数量？考虑树形 dp，$f_u=∏(f_v+1)$ 即可。

```cpp
#include <bits/stdc++.h>
using namespace std;

#define PII pair<int, int>
#define _for(i, a, b) for (int i = (a); i <= (b); i++)
#define _pfor(i, a, b) for (int i = (a); i >= (b); i--)
#define int long long
const int N = 3e5 + 5, mod = 1e9 + 7;

int n, idx, nidx, f[N], res;
vector<int> G[N], nG[N]; 
map<pair<int, int>, int> pos;
map<pair<int, pair<int, int> >, int> vis;

void dfs(int u, int fa) {
  f[u] = 1;
  for (auto v : nG[u]) {
    if (v == fa) continue;
    dfs(v, u);
//    cout << u << ' ' << v << endl;
    f[u] = f[u] * (f[v] + 1) % mod;
  }
}

void S(int &a, int &b, int &c) {
  if (a > b) swap(a, b);
  if (a > c) swap(a, c);
  if (b > c) swap(b, c);
//  cout << a << ' ' << b << ' ' << c << endl; 
}

int dis(int a, int b) {
  if (a <= b) return b - a;
  return b - a + n;
} 

signed main() {
  cin >> n;
  _for(i, 1, n - 1) G[i].push_back(i + 1), G[i + 1].push_back(i), pos[{i, i + 1}] = pos[{i + 1, i}] = ++idx;
  G[1].push_back(n); G[n].push_back(1); pos[{1, n}] = pos[{n, 1}] = ++idx;
  _for(i, 1, n - 3) {
    int u, v;
    cin >> u >> v;
    G[u].push_back(v);
    G[v].push_back(u);
    pos[{u, v}] = pos[{v, u}] = ++idx;
  }
  _for(i, 1, n) sort(G[i].begin(), G[i].end(), [&](int x, int y) {
    return dis(i, x) < dis(i, y);
  });
  _for(i, 1, n) {
    int sz = G[i].size();
    if (sz == 3) {
      int ta = pos[{i, G[i][0]}], tb = pos[{G[i][0], G[i][1]}], tc = pos[{G[i][1], i}]; S(ta, tb, tc);
      if (!vis[{ta, {tb, tc}}]) vis[{ta, {tb, tc}}] = ++nidx;
      int t1 = pos[{i, G[i][1]}], t2 = pos[{i, G[i][2]}], t3 = pos[{G[i][2], G[i][1]}]; S(t1, t2, t3);
      if (!vis[{t1, {t2, t3}}]) vis[{t1, {t2, t3}}] = ++nidx;
      int w1 = vis[{ta, {tb, tc}}];
      int w2 = vis[{t1, {t2, t3}}];
      nG[w1].push_back(w2);
      nG[w2].push_back(w1); 
//      cout << w1 << ' ' << w2 << endl; 
      continue; 
    } 
    _for(j, 1, sz - 2) {
      int u = G[i][j], v = G[i][j + 1];
      if (j == 1) {
        int tmp = min(u, i);
        int ta = pos[{i, G[i][0]}], tb = pos[{G[i][0], u}], tc = pos[{u, i}]; S(ta, tb, tc);
        if (!vis[{ta, {tb, tc}}]) vis[{ta, {tb, tc}}] = ++nidx;
        int t1 = pos[{i, u}], t2 = pos[{i, v}], t3 = pos[{u, v}]; S(t1, t2, t3);
        if (!vis[{t1, {t2, t3}}]) vis[{t1, {t2, t3}}] = ++nidx;
        int w1 = vis[{ta, {tb, tc}}];
        int w2 = vis[{t1, {t2, t3}}];
        nG[w1].push_back(w2);
        nG[w2].push_back(w1); 
//        cout << w1 << ' ' << w2 < < endl; 
      }
      else if (j == sz - 2) {
        int tmp = min(i, u);
        int ta = pos[{i, u}], tb = pos[{v, i}], tc = pos[{u, v}]; S(ta, tb, tc);  
        if (!vis[{ta, {tb, tc}}]) vis[{ta, {tb, tc}}] = ++nidx;
        int t1 = pos[{i, u}], t2 = pos[{i, G[i][sz - 3]}], t3 = pos[{G[i][sz - 3], u}]; S(t1, t2, t3);
        if (!vis[{t1, {t2, t3}}]) vis[{t1, {t2, t3}}] = ++nidx;
        int w1 = vis[{ta, {tb, tc}}];
        int w2 = vis[{t1, {t2, t3}}];
        nG[w1].push_back(w2);
        nG[w2].push_back(w1); 
//        cout << w1 << ' ' << w2 << endl; 
      } 
      else {
        int ta = pos[{i, G[i][j - 1]}], tb = pos[{i, u}], tc = pos[{u, G[i][j - 1]}]; S(ta, tb, tc);
        if (!vis[{ta, {tb, tc}}]) vis[{ta, {tb, tc}}] = ++nidx;
        int t1 = pos[{i, u}], t2 = pos[{i, v}], t3 = pos[{u, v}]; S(t1, t2, t3);
        if (!vis[{t1, {t2, t3}}]) vis[{t1, {t2, t3}}] = ++nidx;
        int w1 = vis[{ta, {tb, tc}}];
        int w2 = vis[{t1, {t2, t3}}];
        nG[w1].push_back(w2);
        nG[w2].push_back(w1); 
//        cout << w1 << ' ' << w2 << endl; 
      }
    } 
  }
  _for(i, 1, n) {
    sort(nG[i].begin(), nG[i].end());
    nG[i].erase(unique(nG[i].begin(), nG[i].end()), nG[i].end()); 
  } 
  dfs(1, 0);
  _for(i, 1, nidx) res = (res + f[i]) % mod;
  cout << max(1ll, res) << endl;
}
```
