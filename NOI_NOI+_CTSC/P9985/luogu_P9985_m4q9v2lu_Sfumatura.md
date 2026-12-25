**注意：本篇题解的做法非人哉。**

这题怎么这么超标，感觉可以升黑了，虽然没有用到什么比较难的算法，但是想法就很难啊。

::::info[观察]{open}
考虑暴力怎么写。应该能发现如果直接 $15!$ 做是会 TLE 的。考虑一个 $2^{15}$ 做法。不难发现可以先把两个车站内的车进行排序，对于同一个车站的车，先让 $t_i$ 较小的车出发显然比较有道理。

可以暴力搜索每次是在 $A$ 站还是在 $B$ 站发车，然后 $\mathcal{O}(n)$ 的计算贡献。
::::

::::info[$n^4$]

自然的优化想到 dp，首先肯定要记录 $i$ 和 $j$ 表示现在已经考虑了 $A$ 站 $i$ 辆和 $B$ 站 $j$ 辆车，接下来怎么办呢？

不难发现算贡献的话需要记录时间，在之前的暴力中可以发现时间一定是一个车的发车时间加上若干倍 $T$。

所以可以设 $f_{i, j, x, y, 0/1}$ 表示当前时间是 $t_x + yT$，上一次放的是哪一个站的车。
::::

::::success[$n^2$]

- 令 $a_{d, i}$ 表示方向为 $d$ 的从小到大第 $i$ 辆车的标准发车时刻（即题目中的 $t$）。

- 鉴于从两车站出发的方向固定，下用方向代替车站。

观察到之前的 dp 一定要记录时间，这才使得状态爆了，导致不可做。考虑不记录时间。

由于时间一定是 $t_x + yT$ 的形式，考虑找到最开始的 $t_x$ 并把所有的 $yT$ 都考虑一次直到下一个 $t_{x'}$。

思考为什么时间会出现这样的情况，一定是从 $x$ 开始之后暂时不发**同向的车**，而**反方向的车**标准出发时刻都在 $[t_x, t_x + T]$ 内，导致必须挤在 $t_x + T$ 再一起发出去。如此循环往复。

鉴于要这样考虑时间，没有办法只能倒过来进行 dp。设 $f_{d, i, j}$ 表示对于方向 $d$ 的第 $i$ 辆车是准点发出，处理完正方向中 **$i$ 及以后**的车、反方向中 **$j$ 以后**的车所需的最小代价。显然可以有转移 $f_{d, i, j} \leftarrow f_{d, i + 1, j}$。

现在还缺少的部分是非准时出发的转移，即 $t_x + yT$ 的部分。设 $g_{d, i}$ 表示方向为 $d$ 的第 $i$ 辆车准点发完后已经把挤在 $[a_{d, i}, a_{d, i} + T]$ 的点考虑完后现在到了 $a_{d, i} + T$ 并方向完成切换，则有 $f_{d, i, j} \leftarrow \operatorname{cost}(d \oplus 1, j + 1, p, a_{d, i} + T) + g_{d, i}$。其中 $p$ 表示最后一个满足 $a_{d \oplus 1, p} \le a_{d, i} + T$ 的位置，意为把 $j + 1 \sim p$ 的所有车延后到 $a_{d, i} + T$。

考虑维护 $g$，考虑维护两个指针分别表示两个方向都考虑到哪，然后每次可以不继续换方向从该方向下一个点的 $f$ 转移，并尝试每次移动与当前方向相反的指针。

::::

::::success[code]

:::warning[注意]
注意转移顺序，需要按照时间排序，相同则按下标排。
:::

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;
const ll inf = 1e18 + 510;
const int N = 5005;
int len[2];
ll k, a[2][N], s[2][N], g[2][N], f[2][N][N];
ll w(int d, int l, int r, ll nt) { return (r - l + 1) * nt - (s[d][r] - s[d][l - 1]); }
struct M {
  int d, i;
};
int main() {
  ios::sync_with_stdio(0);
  cin.tie(0), cout.tie(0);
  int T;
  cin >> T >> k;
  while (T--) {
    char c; ll x;
    cin >> c >> x;
    a[c & 1][++len[c & 1]] = x;
  }
  for (int d = 0; d < 2; d++) {
    sort(a[d] + 1, a[d] + len[d] + 1);
    for (int i = 1; i <= len[d]; i++) s[d][i] = s[d][i - 1] + a[d][i];
  }
  for (int d = 0; d < 2; d++) {
    for (int i = 1; i <= len[d] + 1; i++){
      for (int j = 0; j <= len[d ^ 1]; j++)
        f[d][i][j] = inf;
    }
  }
  vector<M> vec;
  for (int d = 0; d < 2; d++) {
    for (int i = 1; i <= len[d]; i++)
      vec.push_back({d, i});
  }
  sort(vec.begin(), vec.end(), [](M x, M y) { return a[x.d][x.i] ^ a[y.d][y.i] ? a[x.d][x.i] > a[y.d][y.i] : x.i > y.i; });
  for (auto nw : vec) {
    int d = nw.d, i = nw.i;
    g[d][i] = inf;
    int p[2];
    p[d] = i, p[d ^ 1] = 0;
    while (p[d] < len[d] && a[d][p[d] + 1] <= a[d][i]) p[d]++;
    while (p[d ^ 1] < len[d ^ 1] && a[d ^ 1][p[d ^ 1] + 1] <= a[d][i] + k) p[d ^ 1]++;
    int tmp = p[d ^ 1];
    ll nt = a[d][i] + k, res = 0;
    int st = d ^ 1, fg = p[st];
    while (p[0] < len[0] || p[1] < len[1]) {
      if (p[st] < len[st])
        g[d][i] = min(g[d][i], res + f[st][p[st] + 1][p[st ^ 1]]);
      if (!fg) break;
      int nxt = st ^ 1, tp = p[nxt];
      while (p[nxt] < len[nxt] && a[nxt][p[nxt] + 1] <= nt + k) p[nxt]++;
      res += w(nxt, tp + 1, p[nxt], nt + k), fg = p[nxt] - tp, nt += k, st = nxt;
    }
    if (p[0] == len[0] && p[1] == len[1])
      g[d][i] = min(g[d][i], res);
    for (int j = 0; j <= tmp; j++)
      f[d][i][j] = min(f[d][i + 1][j], w(d ^ 1, j + 1, tmp, a[d][i] + k) + g[d][i]);
  }
  cout << min(f[0][1][0], f[1][1][0]) << '\n';
  return 0;
}
```
::::
