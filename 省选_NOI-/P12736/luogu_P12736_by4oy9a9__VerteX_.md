根据 Bajtazar 的要求，灯泡序列中有一些灯泡需要相同，很明显，这种要求具有传递性，我们很容易想到用并查集快速处理灯泡之间的关系，也就是将每个要求的区间的灯泡看作图上的点，将它们一一对应连边，最后求图中连通块的个数即可。

但是暴力连边会使最坏复杂度变为 $O(mn\alpha(n))$，面对 $n,m\le5\times10^5$ 的数据完全不可行，这时候我们就要开始优化复杂度了。

这里我们可以采用倍增的思想记录每次区间修改的信息。

我们先将并查集分成 $\lceil\log_2n\rceil$ 层，其中第 $k$ 层的第 $i$ 个点代表着区间 $[i,i+2^k-1]$ 的连边信息，如果该层中两个点 $i$ 和 $j$ 存在连边，就代表着它们背后的区间也一一存在连边。

对于每个要求，我们可以先对 $l$ 做二进制拆分，拆成若干个 $2$ 的整数幂的和，将该要求刻在对应层的对应点上。
```cpp
while (m--) {
  int a, b, l;
  cin >> a >> b >> l;
  while (l) {
    int k = 31 - __builtin_clz(l);
    merge(k, a, b);
    a += (1 << k);
    b += (1 << k);
    l -= (1 << k);
  }
}
```
这样下来处理所有要求的时间复杂度就变成了 $O(m\log n\alpha(n))$。

当所有要求被记录在了对应层后，接下来就要下推每一层的信息到第 $0$ 层了。

可以参考线段树 pushdown 的方法，将第 $k$ 层的第 $i$ 个点所对应的区间分成两份，然后把 $(k,i)$ 的信息推给 $(k-1,i)$ 和 $(k-1,i+2^{k-1})$
```cpp
for (int k = K - 1; k; k--)
  for (int i = 1; i <= n; i++) {
    int l = 1 << (k - 1);
    int r = find(k, i);
    if (i == r)
      continue;
    merge(k - 1, i, r);
    merge(k - 1, i + l, r + l);
  }
```
这样做的时间复杂度为 $O(n\log n\alpha(n))$，那么总的时间复杂度即为 $O((n+m)\log n\alpha(n))$，可以稳过。
## AC Code
```cpp
#include <iostream>
using namespace std;
const int N = 5e5 + 5;
const int K = 20;
int n, m;
int fa[K][N], dep[K][N];
void init(int n) {
  for (int k = 0; k < K; k++)
    for (int i = 1; i <= n; i++) {
      fa[k][i] = i;
      dep[k][i] = 1;
    }
}
int find(int k, int x) {
  if (x == fa[k][x])
    return x;
  return fa[k][x] = find(k, fa[k][x]);
}
void merge(int k, int u, int v) {
  u = find(k, u), v = find(k, v);
  if (u == v)
    return;
  if (dep[k][u] < dep[k][v])
    swap(u, v);
  fa[k][v] = u;
  if (dep[k][u] == dep[k][v])
    dep[k][u]++;
  dep[k][v] = 0;
}
void update(int n) {
  for (int k = K - 1; k; k--)
    for (int i = 1; i <= n; i++) {
      int l = 1 << (k - 1);
      int r = find(k, i);
      if (i == r)
        continue;
      merge(k - 1, i, r);
      merge(k - 1, i + l, r + l);
    }
}
int ans = 0;
int main() {
  ios::sync_with_stdio(0);
  cin.tie(0), cout.tie(0);
  cin >> n >> m;
  init(n);
  while (m--) {
    int a, b, l;
    cin >> a >> b >> l;
    while (l) {
      int k = 31 - __builtin_clz(l);
      merge(k, a, b);
      a += (1 << k);
      b += (1 << k);
      l -= (1 << k);
    }
  }
  update(n);
  for (int i = 1; i <= n; i++)
    if (i == fa[0][i])
      ans++;
  cout << ans;
  return 0;
}
```
