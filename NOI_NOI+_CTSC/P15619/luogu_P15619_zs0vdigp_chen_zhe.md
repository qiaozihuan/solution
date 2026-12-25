***这是官方题解的 AI 中文翻译**

设 $adj(i)$ 为与交叉口 $i$ 直接相连的交叉口集合。同时，设 $distS_i$ 为从交叉口 $S$ 到交叉口 $i$ 所需的最小能量， $distT_i$ 为从交叉口 $T$ 到交叉口 $i$ 所需的最小能量。可以使用单源最短路径算法，分别从交叉口 $S$ 和 $T$ 开始，计算出所有 $i$ 的 $distS_i$ 和 $distT_i$。

存在 3 种可能的情况：
1. 要改变海拔的是交叉口 $S$。
2. 要改变海拔的是交叉口 $T$。
3. 要改变海拔的是交叉口 $i$，其中 $i \ne S$ 且 $i \ne T$。

在第一种情况下，我们只需将 $H_S$ 改为 $H_i$ (其中 $i \in adj(S)$)，从而使得连接 $S$ 与其直接邻居的道路的通行能量为 0。这种情况下所需的最小能量等于 $distT_j$，其中 $j \in adj(S)$。使用类似的方法，我们也可以找到第二种情况下的最小能量。

至于第三种情况，设 $f(i)$ 为如果我们改变 $H_i$，从 $S$ 到 $T$ 的最小能量。下面的公式表示 $f(i)$：
$f(i) = \min_{u,v \in adj(i)} \{distS_u + distT_v + d(u, v)\}$
$d(u, v) = (H_u - \text{opt}(u, v))^2 + (H_v - \text{opt}(u, v))^2$
其中 $\text{opt}(u, v)$ 表示能使 $d(u, v)$ 最小化的新海拔。可以证明，最优的 $\text{opt}(u, v)$ 等于 $\frac{H_u+H_v}{2}$ (证明略)。

将最优的 $\text{opt}(u, v)$ 代入，我们可以将 $f(i)$ 改写为：
$f(i) = \min_{u,v \in adj(i)} \{ distS_u + distT_v + \frac{H_u^2}{2} + \frac{H_v^2}{2} - H_u H_v \}$

对每个 $i$ 使用直接的方法 (测试所有 $u, v \in adj(i)$ 的配对) 来求解这个公式，会因为 $O(|adj(i)|^2)$ 的时间复杂度而超时。通过将公式重新排列为：
$f(i) = \min_{u \in adj(i)} \{ distS_u + \frac{H_u^2}{2} + \min_{v \in adj(i)} \{ distT_v + \frac{H_v^2}{2} - H_u H_v \} \}$

我们可以看到， $distT_v + \frac{H_v^2}{2} - H_u H_v$ 是一个依赖于 $H_u$ 的线性方程。因此，我们可以利用凸包技巧或李超树 (Li Chao Tree) 来找到最优的 $i$ 及其新的 $H_i$ 值。第三种情况的时间复杂度取决于你使用的技巧，例如，使用凸包技巧的时间复杂度为 $O(M \log M)$。

```cpp
#include <bits/stdc++.h>

std::vector<long long> dijkstra(int u, const std::vector<int> &h,
                                const std::vector<std::vector<int>> &adj) {
  int N = h.size();
  std::vector<long long> dist(N, 1e18);
  dist[u] = 0;
  std::priority_queue<std::pair<long long, int>> pq;
  pq.emplace(0LL, u);

  while (!pq.empty()) {
    long long d; int u;
    std::tie(d, u) = pq.top();
    pq.pop();
    d = -d;

    if (d != dist[u]) continue;

    for (int v : adj[u]) {
      long long nd = d + 1LL * (h[u] - h[v]) * (h[u] - h[v]);
      if (nd >= dist[v]) continue;
      dist[v] = nd;
      pq.emplace(-nd, v);
    }
  }
  return dist;
}

int main() {
  int N, M, S, T;
  scanf("%d %d %d %d", &N, &M, &S, &T);
  --S, --T;
  std::vector<int> H(N);
  for (int i = 0; i < N; ++i) {
    scanf("%d", &H[i]);
  }
  std::vector<std::vector<int>> adj(N);
  for (int j = 0; j < M; ++j) {
    int U, V;
    scanf("%d %d", &U, &V);
    --U, --V;

    adj[U].push_back(V);
    adj[V].push_back(U);
  }

  std::vector<long long> distS = dijkstra(S, H, adj);
  std::vector<long long> distT = dijkstra(T, H, adj);

  long long ans = distS[T];
  for (int v : adj[S]) ans = std::min(ans, distT[v]);  // Change S altitude
  for (int v : adj[T]) ans = std::min(ans, distS[v]);  // Change T altitude
  ans *= 2;

  int maxHull = 0;
  for (int u = 0; u < N; ++u) {
    // 2distS[x] + 2distT[y] + (H[x] - H[y])^2
    // 2distS[x] + H[x]^2 - 2H[x]H[y] + 2distT[y] + H[y]^2

    using Line = std::pair<int, long long>;

    std::vector<Line> lines, hull;
    for (int v : adj[u]) {
      lines.emplace_back(-2 * H[v], 2 * distS[v] + 1LL * H[v] * H[v]);
    }
    std::sort(lines.begin(), lines.end(), std::greater<Line>());

    auto cross = [&](const Line &p, const Line &q, const Line &r) {
      return (q.second - p.second) * (q.first - r.first) - (r.second - q.second) * (p.first - q.first);
    };

    for (Line line : lines) {
      while (!hull.empty() && hull.back().first == line.first) hull.pop_back();
      while (hull.size() >= 2 && cross(hull.end()[-2], hull.end()[-1], line) >= 0) hull.pop_back();
      hull.push_back(line);
    }

    auto eval = [&](const Line &l, int x) { return 1LL * l.first * x + l.second; };

    for (int v : adj[u]) {
      int l = 0, r = hull.size() - 1;
      while (l <= r) {
        int mid = (l + r) / 2;
        if (mid + 1 < hull.size() && eval(hull[mid + 1], H[v]) < eval(hull[mid], H[v])) {
          l = mid + 1;
        } else if (mid > 0 && eval(hull[mid - 1], H[v]) < eval(hull[mid], H[v])) {
          r = mid - 1;
        } else {
          ans = std::min(ans, eval(hull[mid], H[v]) + 2 * distT[v] + 1LL * H[v] * H[v]);
          break;
        }
      }
    }
  }

  printf("%lld.%06d\n", ans / 2, ans % 2 == 0 ? 0 : 500000);
  return 0;
}
```
