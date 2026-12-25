我抑郁症了，考场 1log 做法写假了退化成 2log 了，大样例太水了看不出来，感觉要 88 分了。可观测宇宙内唯一一个使用了并查集的做法。

设 $x_{i-1} < y < x_i$，考虑每一次“可能”发生转向的位置 $j$，（不妨设 $i \le j$，反过来同理），一个显然的必要条件是：$\sum_{k=i}^{j-1} a_k < a_j$ 即 $pre_{j-1} - a_j < pre_{i-1}$，这个条件只用到了 $i$ 相关的变量，但已经足够强使得合法的 $j$ 只有 $O(\log V)$ 个。

预处理阶段，对于每个 $i$ 求出所有合法 $j$，即“一个后缀中所有 $< v$ 的数”。考虑倒着扫描值域并删除比当前大的数，设 $f_i$ 表示 $[i,n]$ 中第一个还没被删掉的位置，删数相当于区间覆盖，查询需要跳若干次 $f$，使用路径压缩的并查集维护即可。

这部分需要进行 $O(n \log V)$ 次 `x = find(x + 1)` 和 $O(n)$ 次 `f[x] = find(x + 1)`，复杂度是均摊 $O(n (\log V + \log n))$ 的，考场上直接声称是对的就不管了，没分析明白贴一个 GPT 大哥的解释：

:::info[复杂度分析]
![80d1b3334b4a84eab5bfb2e417eacabe.png](https://cdn.luogu.com.cn/upload/image_hosting/etz4b9kj.webp)
:::

处理询问直接模拟即可，对于 $r$ 的限制还需要判断够不够用，最后一段需要一个二分。但我写的时候弱智了在每一段都进行了二分，导致这部分的复杂度从 $O(q(\log V + \log n))$ 退化成了 $O(q\log V \log n)$，复现代码在洛谷没过还以为是没分析明白的并查集部分复杂度大了，感谢 @[chennie](https://www.luogu.com.cn/user/1032348) 大哥使用 GPT 阅读我的代码发现了问题。

:::info[代码]
```cpp
#include <bits/stdc++.h>
#define F(i, a, b) for (int i = (a); i <= (b); ++i)
#define dF(i, a, b) for (int i = (a); i >= (b); --i)
using namespace std;
using i64 = long long;
const int N = 5e5 + 5;

int n, q, x[N]; i64 a[N], p[N], s[N];
int id[N], fa[N], ar[N], cur;
int find(int x) { return fa[x] == x ? x : fa[x] = find(fa[x]); }
vector<int> f[N], g[N];

void mian(int cid, int tid) {
  cin >> n >> q;
  F(i, 1, n) cin >> a[i];
  F(i, 1, n) cin >> x[i];

  p[0] = s[n + 1] = 0;
  F(i, 1, n) p[i] = p[i - 1] + a[i];
  dF(i, n, 1) s[i] = s[i + 1] + a[i];

  F(i, 1, n) id[i] = i;
  F(i, 1, n + 1) fa[i] = i;
  sort(id + 1, id + n + 1, [&](int x, int y) -> bool { return p[x - 1] - a[x] < p[y - 1] - a[y]; });
  for (int i = n, j = id[i], k = n; i >= 1; --i, j = id[i]) {
    while (k >= 1 && p[j - 1] - a[j] < p[k - 1]) {
      int u = find(k); cur = 0;
      while (u < n + 1) ar[cur++] = u, u = find(u + 1);
      ar[cur++] = n + 1, f[k].resize(cur);
      F(v, 0, cur - 1) f[k][v] = ar[v];
      --k;
    }
    fa[j] = find(j + 1);
  }
  f[n + 1] = {n + 1};

  F(i, 1, n) id[i] = i;
  F(i, 0, n) fa[i] = i;
  sort(id + 1, id + n + 1, [&](int x, int y) -> bool { return s[x + 1] - a[x] < s[y + 1] - a[y]; });
  for (int i = n, j = id[i], k = 1; i >= 1; --i, j = id[i]) {
    while (k <= n && s[j + 1] - a[j] < s[k + 1]) {
      int u = find(k); cur = 0;
      while (u > 0) ar[cur++] = u, u = find(u - 1);
      ar[cur++] = 0, g[k].resize(cur);
      F(v, 0, cur - 1) g[k][v] = ar[v];
      ++k;
    }
    fa[j] = find(j - 1);
  }
  g[0] = {0};

  while (q--) {
    int y; i64 b, tot; cin >> b >> y >> tot;
    int i = lower_bound(x + 1, x + n + 1, y) - x;
    int l = 0, r = 0; bool d = 1;
    while (1) {
      if (f[i][r] <= n && g[i - 1][l] >= 1)
        if (b < a[f[i][r]] && b < a[g[i - 1][l]]) break;
      if (d) {
        if (f[i][r] == n + 1) break;
        if (x[f[i][r]] - y > tot) break;
        if (b < a[f[i][r]]) { tot -= x[f[i][r]] - y, y = x[f[i][r]], d ^= 1; continue; }
        int j = f[i][r + 1] - 1;
        if (x[j] - y > tot)
          j = upper_bound(x + 1, x + n + 1, y + tot) - x - 1,
          j = min(j, f[i][r + 1] - 1);
        tot -= x[j] - y, y = x[j], b += p[j] - p[f[i][r] - 1], ++r;
      }
      else {
        if (g[i - 1][l] == 0) break;
        if (y - x[g[i - 1][l]] > tot) break;
        if (b < a[g[i - 1][l]]) { tot -= y - x[g[i - 1][l]], y = x[g[i - 1][l]], d ^= 1; continue; }
        int j = g[i - 1][l + 1] + 1;
        if (y - x[j] > tot)
          j = lower_bound(x + 1, x + n + 1, y - tot) - x;
          j = max(j, g[i - 1][l + 1] + 1),
        tot -= y - x[j], y = x[j], b += s[j] - s[g[i - 1][l] + 1], ++l;
      }
    }
    cout << b << " ";
  }
  cout << "\n";

  F(i, 1, n + 1) { vector<int> fi; f[i].swap(fi); }
  F(i, 0, n) { vector<int> gi; g[i].swap(gi); }
}

int main() {
  ios::sync_with_stdio(0);
  cin.tie(0), cout.tie(0);
  int c, t; cin >> c >> t;
  F(i, 1, t) mian(c, i);
  return 0;
}
```
:::
