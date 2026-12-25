对于三个节点 $x$ 和 $y$ 和 $z$，如果 $f(x,y) \ne f(x,z) \oplus f(z,y)$，那么这个输入肯定是不合法的，其中有一个函数值肯定是不够小的。  
推广出来，我们对于每一个输入的 $x$ 和 $y$ 连边，以 $f(x,y)$ 作为边权，那么这个图中所有的环上的边，异或值都为 $0$。不然就会出现两点之间两条路径异或值不相等的情况，那么肯定是有至少一个边权还不够小。

假设已经满足了上面这个条件，则我们可以发现 $x$ 到 $y$ 中间已经有一条边长度为 $f(x,y)$，并且根据这个条件保护的性质使得剩下所有路径的异或值也是 $f(x,y)$，所以这种构造是可行的。

为了满足上面这个条件，我们可以从一个点出发进行 dfs，如果发现某个点的下一个节点已经被访问过但是异或距离并不符合就可以直接 `No` 了。具体细节看代码。


``` cpp
#include <bits/stdc++.h>
#define int long long

using namespace std;

const int N = 500005;

struct Edge {
  int v, w;
};

vector<Edge> g[N];
int dis[N], vis[N], ans[N];

void dfs(int u, int x) { // x 是调试遗留产物
  vis[u] = 1;
  for(auto v : g[u]) {
    if(vis[v.v] && dis[v.v] != (dis[u] ^ v.w)) { // 我们发现从一开始那个点开始，经过 u 到 v.v 和另一条到 v.v 的距离不相等
      cout << "No";
      exit(0);
    } else if(!vis[v.v]) {
      dis[v.v] = dis[u] ^ v.w;
      dfs(v.v, dis[v.v]);
    }
  }
}

signed main() {
  int n, m;
  cin >> n >> m;
  for(int i = 1; i <= m; i++) {
    int u, v;
    cin >> u >> v >> ans[i];
    g[u].push_back({v, ans[i]});
    g[v].push_back({u, ans[i]});
  }
  for(int i = 1; i <= n; i++) {
    if(!vis[i]) {
      dfs(i, 0);
    }
  }
  cout << "Yes\n";
  for(int i = 1; i <= m; i++) {
    cout << ans[i] << ' ';
  }
}
```
