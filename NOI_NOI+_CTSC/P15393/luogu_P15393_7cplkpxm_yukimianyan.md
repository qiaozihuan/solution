评价是试图出交互不卡常的简单题但是也没那么简单。

我们要干的事情就是对输入的序列进行 FWT，求出 $\leq p$ 的位置中最靠右的非零数。对序列建线段树，做线段树二分。每次访问到一个节点的时候，假设这个节点代表的区间为 $[l,r)$，在这一位上做 FWT（令 $k=(r-l)/2$，枚举 $i\in [l, (l+r)/2)$，将 $(a_i,a_{i+k})$ 改成 $(a_i+a_{i+k},a_i-a_{i+k})$）。

如果这时发现 $[(l+r)/2,r)$ 是全零的，那么对它继续做完剩下的 FWT 操作是没有意义的，最后还是全零，因此我们可以跳过 $[(l+r)/2,r)$ 这个区间。

否则，我们继续对这个区间做完剩下的 FWT 操作，一定会有一个非零的数。可以用反证法发现，一个全零的序列做 FWT 仍然是全零的，既然现在这个区间不是全零的，那么它做 FWT 之前一定不是全零的。

有了这些发现，我们就能确定我们往哪个节点走能得到答案。由于还有一个 $\leq p$ 的限制，我们每一层需要对最多两个线段树节点做 FWT，故总加法次数不超过 $4\times 2^n$，正常情况下应当可以通过。

```cpp
#include "powerbreak.h"
#include <bits/stdc++.h>
using namespace std;
#ifdef LOCAL
#define debug(...) fprintf(stderr, ##__VA_ARGS__)
#else
#define endl "\n"
#define debug(...) void(0)
#endif
using LL = long long;
int n, p;
S *f;
S work(int l, int r) {
  bool flag = false;
  for (int i = l; i < r; i++) flag |= !isempty(f[i]);
  if (!flag) return emptyinfo;
  if (l + 1 == r) return f[l];
  int mid = (l + r) >> 1;
  for (int i = l, j = mid; i < mid; i++, j++) {
    tie(f[i], f[j]) = make_pair(f[i] + f[j], f[i] + (-f[j]));
  }
  if (mid < p) {
    auto res = work(mid, r);
    if (!isempty(res)) return res;
  }
  if (0 < mid) {
    auto res = work(l, mid);
    if (!isempty(res)) return res;
  }
  return emptyinfo;
}
S solve(int _n, S *_f, int _p) {
  n = _n, f = _f, p = _p + 1;
  return work(0, 1 << n);
}
