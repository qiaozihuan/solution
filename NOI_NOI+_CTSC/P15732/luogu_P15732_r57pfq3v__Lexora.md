令序列 $B$ 满足 $B_i=B_{2i}+B_{2i+1}$，则
$$
f(A)=\min_{B}\sum_{i=1}^{2^N-1} |A_i-B_i|
$$
考虑在二叉树上 dp，令 $dp_{i,v}$ 表示 $B_i=v$ 时，以 $i$ 为根的子树内所求和的最小值，则
$$
dp_{i,x+y}=\min \lbrace dp_{2i,x}+dp_{2i+1,y}+|A_i-x-y| \rbrace
$$
特别地，当 $i$ 是叶子节点时，$dp_{i,x}=|A_i-x|$。

注意到值域为 $10^9$，无法直接 dp，故思考该 dp 数组的性质。

有经验的选手可以看出来，这是个凸函数。证明也很显然，叶子节点的 dp 数组很显然是凸函数，向上 $(\min,+)$ 卷积合并若干个凸函数，得到的仍然是凸函数。

细节上，我们将树**从底向上**求出高度（即叶子的高度为 $0$），则点 $u$ 的斜率区间在 $[-h_u-1,h_u+1]$，共有 $2(h_u+1)$ 个拐点。

由于拐点数较少，直接维护即可。合并时，取拐点的并集（不包含新增的 $A_i$），根据归纳可知，最小值平坦部分一定在拐点集合中点处取到，又由于一个断点代表斜率变化 $1$，所以直接通过累加法计算出增量即可。随后将两个 $A_i$ 放入拐点集合即可。

::::success[Code]
```cpp
#include <bits/stdc++.h>

using namespace std;
using i64 = long long;
const int N = (1 << 18) + 10, M = (1 << 20) + 10;

int n, m, q, a[N], h[N], tp[N], c;
i64 bp[M], z[40], f[N];

void build(int u) {
  i64 *cur = &bp[tp[u]];
  if (h[u] == 0) return cur[0] = cur[1] = a[u], f[u] = 0, void();
  i64 *lc = &bp[tp[u << 1]], *rc = &bp[tp[u << 1 | 1]];
  for (int i = 0; i < 2 * h[u]; i++) z[i] = lc[i] + rc[i];
  int p = lower_bound(z, z + 2 * h[u], a[u]) - z;
  for (int i = 0; i < p; i++) cur[i] = z[i];
  cur[p] = cur[p + 1] = a[u];
  for (int i = p; i < 2 * h[u]; i++) cur[i + 2] = z[i];
  i64 d = 0;
  for (int i = 0; i < h[u]; i++) d += max(0LL, z[i] - cur[h[u]]);
  for (int i = h[u]; i < 2 * h[u]; i++) d += max(0LL, cur[h[u]] - z[i]);
  f[u] = f[u << 1] + f[u << 1 | 1] + d + llabs(a[u] - cur[h[u]]);
}

int main() {
  ios::sync_with_stdio(false);
  cin.tie(nullptr);
  cin >> n, m = (1 << n) - 1;
  for (int i = 1; i <= m; i++)
    cin >> a[i], h[i] = n - 1 - (31 - __builtin_clz(i));
  for (int i = m; i >= 1; i--)
    tp[i] = c, c += h[i] + 1 << 1;
  for (int i = m; i >= 1; i--) build(i);
  cin >> q;
  while (q--) {
    int x, v; cin >> x >> v, a[x] = v;
    for (; x; x >>= 1) build(x);
    cout << f[1] << "\n";
  }
  return 0;
}
```
::::
