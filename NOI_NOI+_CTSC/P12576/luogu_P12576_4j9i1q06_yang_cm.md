https://www.luogu.com.cn/problem/P12576

下面我们称瓦西里为 Alice，彼得里克为 Bob。

先考虑 subtask4，对于 Alice，如果当前点为 $2$，她可以直接结束行动，否则她必须走到 $2$，不然 Bob 就获胜了；对于 Bob，如果当前点为 $1$，她可以结束，否则必须走到 $1$。

故棋子在 $(u,v)$ 上移动的前提是 $a_u\not= a_v$，把满足条件的边放到一张图里。

然后这好像就变成了一个普通图博弈，可以反拓排求解，不断从图中删去出度为 $0$ 的点，并更新所有能走到她的点的状态，直到没有出度为 $0$ 的点。
 
唯一不同的是这里有环。当反拓排结束后，查看当前 $1$ 的状态有没有被更新，如果没有，就是 Alice 败，因为她一定会在一个环里绕圈，而 $10^{100}$ 是个偶数，而经过点权如下：

$$
1\to 2\to 1\to 2\to \cdots\to 2\to 1
$$

所以最终取 $1$，即 Bob 胜。

反拓排复杂度是 $\mathcal{O}(n+m)$ 的，然后来考虑正解。

不难发现二分答案 $x$ 即可，将 $\ge x$ 的点设为 $2$，$<x$ 的点设为 $1$，直接做完。

复杂度 $\mathcal{O}((n+m)\log V)$，代码在反拓排实现那里有点细节。

:::success[参考实现]
```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;

const int MAXN = 2.5e5 + 10;

int n, m, a[MAXN], in[MAXN];
bool sg[MAXN], vis[MAXN]; // sg[i] 表示当前在 i 点的人 必胜/必输

vector<int> e[MAXN], adj[MAXN];

bool check(int x) {
   if (a[1] >= x) return true;
   for (int i = 1; i <= n; i ++) in[i] = 0, sg[i] = vis[i] = false, adj[i].clear();
   for (int u = 1; u <= n; u ++)
      for (int v : e[u]) if ((a[v] >= x) ^ (a[u] >= x))
         { adj[v].push_back(u); in[u] ++; }
   queue<int> q;
   for (int i = 1; i <= n; i ++) if (!in[i]) q.push(i);
   while (!q.empty()) {
      int u = q.front(); q.pop();
      for (int v : adj[u]) {
         -- in[v]; if (sg[v]) continue;
         sg[v] = !sg[u]; if (!sg[u] || !in[v]) q.push(v);
      }
   }
   return sg[1];
}

signed main() {
   // freopen("game.in", "r", stdin);
   // freopen("game.out", "w", stdout);
   cin.tie(0) -> sync_with_stdio(0);
   cin >> n >> m;
   for (int i = 1; i <= n; i ++) cin >> a[i];
   for (int i = 1; i <= m; i ++) {
      int x, y; cin >> x >> y;
      e[x].push_back(y);
   }
   int l = 1, r = 1e9, res = -1;
   while (l <= r) {
      int mid = (l + r) >> 1;
      if (check(mid)) res = mid, l = mid + 1;
      else r = mid - 1;
   }
   cout << res << '\n';
}
```
:::
