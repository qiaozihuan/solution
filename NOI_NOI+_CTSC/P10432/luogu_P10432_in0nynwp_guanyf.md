怎么这么牛？

显然的，连成的一定是一棵树，酒店就是根节点，因此 $h$ 最小的点只会保留一个。

那么先假设所有点的 $h$ 已经操作过后从小到大排序了，怎么连边最优。分析一下可以得到：把相同 $h$ 的看作一个段，如果当前段长不是严格的前缀最大值，则这里面的点都是免费的，且接口数不变；否则多的点需要连前面的 $c$ 最小值，接口数变成当前段长。

由上可以得出，一个点它是免费的就一定不会往后移，因为这样不仅可能会让它自己变得需要花费代价，也可能会让前缀 $c_{\min}$ 变大。

进一步分析，发现一个段不可能全部都移走，并且一个段中 $c$ 最小的点一定会保留下来。因此可以类似平推一样离散化出 $\operatorname{O}(n)$ 个关键的 $h$。

那么考虑按值域从小到大 DP 实现上述操作**加上考虑 $h$ 的变化**。发现根本 DP 不了，因为还需要记录所有往后移动的点的 $c$。

那就继续分析！我们猜测，这些往后的点的 $c$ 一定**不会产生贡献**。考虑证明，一个点往后移根本动机就是越往后 $c_{\min}$ 越小。那么一定存在如下图所示的情况：

![](https://cdn.luogu.com.cn/upload/image_hosting/mc8l1iid.png)

其中 $s$ 是免费的，那么根据前面的分析，一定有 $c_u < c_v$，那么这样跟 $u$ 不往后移，$s$ 连 $v$，$v$ 连 $u$，$t$ 连 $u$ 是等价的。

那么回到 DP，设 $f_{i, j, k}$ 表示考虑到了前 $i$ 个关键值，$pre = j$，往后移动的点个数为 $k$ 的最小代价。令 $cnt_i$ 表示原本 $h = i$ 的点的数量，$p_i$ 表示第 $i$ 个关键值。转移就枚举 $i + 1$ 放置的点的个数 $t$，则有：

$$f_{i + 1, \max(j, t), cnt_{p_{i + 1}} + k - t} \ \xleftarrow{\min}  f_{i, j, k} + k \cdot K + \max(0, t - j) \cdot c_{\min}$$

但是这么做时间复杂度是 $\operatorname{O}(n^4)$ 的。发现枚举 $t$ 是完全没有必要的。考虑类似完全背包来优化，设一个辅助数组 $g_{i, j, k}$ 有：

$$g_{i, j, cnt_{p_{i + 1}} + k - j} \xleftarrow{\min} f_{i, j, k} + k \cdot K$$
$$g_{i, j + 1, k - 1} \xleftarrow{\min} g_{i, j, k} + c_{\min}$$

然后通过 $g$ 来转移到 $f_{i + 1}$。还有一个小细节，如果 $cnt_{p_{i + 1}} + k \le j$，则直接有 $f_{i + 1, j, 0} \xleftarrow{\min} f_{i, j, k} + k \cdot K$。总时间复杂度是 $\operatorname{O}(n^3)$。

```
#include <bits/stdc++.h>
#define rep(i, x, y) for (int i = x; i <= y; i++)
#define per(i, x, y) for (int i = x; i >= y; i--)
#define chkmax(x, y) (x = max(x, y))
#define chkmin(x, y) (x = min(x, y))
#define pb push_back
#define int long long
using namespace std;

const int MAXN = 305, inf = 1e12;

int n, K, tot, p[MAXN];
map<int, int> cmn, cnt;
map<int, bool> vis;

int f[MAXN][MAXN], t[MAXN], g[MAXN][MAXN];

signed main() {
#ifndef ONLINE_JUDGE
  freopen(".in", "r", stdin);
#endif
  cin.tie(0)->ios::sync_with_stdio(0);
  cin >> n >> K;
  rep(i, 1, n) {
    int h, c, nh;
    cin >> h >> c;
    if (!cmn.count(h)) cmn[h] = inf;
    chkmin(cmn[h], c), cnt[h]++;
    for (nh = h; vis[nh]; nh++);
    p[++tot] = nh, vis[nh] = 1;
    if (!cmn.count(nh)) cmn[nh] = inf;
  }
  sort(p + 1, p + 1 + tot);
  rep(i, 0, n) rep(j, 0, n) f[i][j] = inf;
  f[1][cnt[p[1]] - 1] = 0;
  for (int i = 1, s = 0, c = inf; i < tot; i++) {
    s += cnt[p[i]], chkmin(c, cmn[p[i]]);
    rep(j, 0, n) {
      t[j] = inf;
      rep(k, 0, n) g[j][k] = inf;
    }
    rep(j, 0, n) {
      rep(k, 0, s) {
        if (cnt[p[i + 1]] + k <= j) {
          chkmin(t[j], f[j][k] + k * K);
          continue;
        }
        chkmin(g[j][cnt[p[i + 1]] + k - j], f[j][k] + k * K);
      }
      rep(k, 1, n) chkmin(g[j + 1][k - 1], g[j][k] + c);
    }
    rep(j, 0, n) {
      f[j][0] = min(t[j], g[j][0]);
      rep(k, 1, n) f[j][k] = g[j][k];
    }
  }
  int ans = inf;
  rep(i, 0, n) chkmin(ans, f[i][0]);
  cout << ans;
  return 0;
}
```
