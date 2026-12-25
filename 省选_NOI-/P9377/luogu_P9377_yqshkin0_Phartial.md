很难直接建出原图，“从 $x$ 中取出 $k$ 位并取反”这件事也很难直接描述，考虑每次只决策一位，设计辅助状态 $(x,i,j)$ 表示已经决策了前 $i$ 位，取反了其中 $j$ 位后得到的值是 $x$，描述建边是不难的：

- 对给定的每条边 $(x,y,c)$，建边 $(x,0,0)\stackrel{c}{\longleftrightarrow}(y,0,0)$；
- 对状态 $(x,i,j)$（$i<k$），建边 $(x,i,j)\stackrel{0}{\longrightarrow}(x,i+1,j)$；
- 对状态 $(x,i,j)$（$i<k$），建边 $(x,i,j)\stackrel{0}{\longrightarrow}(x\oplus2^i,i+1,j+1)$，其中 $\oplus$ 是按位异或；
- 对状态 $(x,k,j)$，建边 $(x,k,j)\stackrel{a_j}{\longrightarrow}(x,0,0)$。

这张图的点数是 $N=2^kk^2$，边数是 $M=\mathcal{O}(m+2^kk^2)$，于是直接在上面跑 Dijkstra 的时间复杂度是 $\mathcal{O}((M+N)\log N)=\mathcal{O}(mk+2^kk^3)$ 的，不太能过。

注意到这张图里其实有很多 $0$ 权边。假设我们正在松弛状态 $u$ 的出边，则对其 $0$ 权出边与到达的未确定最短路的点 $v$，$v$ 的最短路一定会被更新成 $u$ 的最短路，并在下一轮松弛中被立即处理。

于是我们可以把这个过程单独提出来：松弛一个状态 $u$ 时立即更新并松弛其所有 $0$ 权出点 $v$，这是一个类似 BFS 的过程（当然写成 DFS 也行），可以线性地完成。

于是只有在松弛非 $0$ 权边时我们需要对维护的数据结构（比如优先队列）进行操作，而非 $0$ 权边只有 $M'=m+2^kk$ 条，于是总时间复杂度是 $\mathcal{O}((M'+N)\log N)=\mathcal{O}(mk+2^kk^2)$ 的，可以通过。

最后就是这个东西空间有点紧，但是事实上我们只要维护形如 $(x,0,0)$ 的状态的最短路，精细实现一下就开得下了。

```cpp
#include <iostream>
#include <queue>
#include <vector>

using namespace std;
using LL = long long;
using Pli = pair<LL, int>;

const int kK = 18, kN = (1 << kK - 1);

struct S {
  int x, i, j;
} q[kN * 2];
int k, n, m, s, qh, qt, a[kK];
LL d[kN];
bool v[kN][kK][kK];
vector<pair<int, int>> e[kN];
priority_queue<Pli, vector<Pli>, greater<Pli>> pq;

void R(int x, LL _d) {
  if (_d < d[x]) {
    d[x] = _d, pq.emplace(_d, x);
  }
}
void R(int x, int i, int j) {
  if (!v[x][i][j]) {
    v[x][i][j] = 1, q[++qt] = {x, i, j};
  }
}

int main() {
  ios::sync_with_stdio(0), cin.tie(0);
  cin >> k >> m >> s, n = (1 << k);
  for (int i = 1; i <= k; ++i) {
    cin >> a[i];
  }
  for (int i = 1, x, y, w; i <= m; ++i) {
    cin >> x >> y >> w;
    e[x].emplace_back(y, w);
    e[y].emplace_back(x, w);
  }
  fill_n(d, n, 1e18);
  for (R(s, 0); !pq.empty();) {
    int x = pq.top().second;
    pq.pop();
    for (auto i : e[x]) {
      R(i.first, d[x] + i.second);
    }
    qh = 1, qt = 0;
    for (R(x, 0, 0); qh <= qt; ++qh) {
      S y = q[qh];
      if (y.i < k) {
        R(y.x, y.i + 1, y.j);
        R(y.x ^ (1 << y.i), y.i + 1, y.j + 1);
      } else {
        R(y.x, d[x] + a[y.j]);
      }
    }
  }
  for (int i = 0; i < n; ++i) {
    cout << d[i] << ' ';
  }
  return 0;
}
```
