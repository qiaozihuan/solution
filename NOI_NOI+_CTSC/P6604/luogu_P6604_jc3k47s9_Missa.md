找到区间最小值的位置 $p$，跨越 $p$ 的贡献一定是 $a_p$，则需考虑 $[l, p)$ 与 $(p, r]$ 的内部贡献。

不妨看后者，假设我们把 $[p, r]$ 依次放进递增单调栈并求其所有子区间最小值和，有 $a_p$ 永远不会被弹出，于是将 $[1, p)$ 预先放入单调栈并不影响，以 $p$ 为分界点，前面为 $[1, p]$ 的子问题，全栈为 $[1, r]$ 的子问题。于是设 $f_i$ 表示以 $i$ 结尾的所有区间的最小值和，则 $f_i-f_p$ 即为所有 $l \in (p, i], r=i$ 的区间的最小值和，对 $f$ 做一个前缀和就行了。$[l, p)$ 是对称的。

想起了 P8251，那题的结论是去掉单调栈下面的部分元素，弹出每个元素的元素不变，其中元素关系没有传递性。

```cpp
#include <bits/stdc++.h>

namespace gen {
typedef unsigned long long ull;
ull s, a, b, c, lastans = 0;
ull rand() { return s ^= (a + b * lastans) % c; }
};  // namespace gen

using LL = long long;
using uLL = unsigned long long;

int main() {
  int n, q, type; scanf("%d %d %d", &n, &q, &type);
  std::vector<int> a(n);
  for (int &x : a) scanf("%d", &x);
  if (type == 1) scanf("%d %d %d %d", &gen::s, &gen::a, &gen::b, &gen::c);

  std::vector<LL> f(n), g(n), sf(n), sg(n);
  int m = std::log2(n);
  std::vector<std::vector<int>> mn(m + 1, std::vector<int>(n));

  auto cmp = [&](int x, int y) {
    return a[x] < a[y] ? x : y;
  };
  for (int i = 0; i < n; i++) mn[0][i] = i;
  for (int i = 1; i <= m; i++) 
    for (int j = 0; j + (1 << i) - 1 < n; j++) 
      mn[i][j] = cmp(mn[i-1][j], mn[i-1][j + (1 << i-1)]);
  auto qry = [&](int l, int r) {
    int t = std::log2(r - l + 1);
    return cmp(mn[t][l], mn[t][r - (1 << t) + 1]);
  };
  
  std::vector<int> s, pre(n, -1), suf(n, n);
  for (int i = 0; i < n; i++) {
    while (s.size() && a[s.back()] >= a[i]) suf[s.back()] = i, s.pop_back();
    if (s.size()) pre[i] = s.back();
    s.push_back(i);
  }
  for (int i = 0; i < n; i++) {
    f[i] = 1ll * a[i] * (i - pre[i]);
    if (pre[i] != -1) f[i] += f[pre[i]];
    sf[i] = f[i];
    if (i) sf[i] += sf[i - 1];
  }
  for (int i = n - 1; i >= 0; i--) {
    g[i] = 1ll * a[i] * (suf[i] - i);
    if (suf[i] != n) g[i] += g[suf[i]];
    sg[i] = g[i];
    if (i + 1 < n) sg[i] += sg[i + 1];
  }

  uLL res(0);
  while (q--) {
    int l(0), r(0); 
    if (type == 0) scanf("%d %d", &l, &r), --l, --r;
    else {
      l = gen::rand() % n;
      r = gen::rand() % n;
      if (l > r) std::swap(l, r);
    }
    int p = qry(l, r);
    LL ans = 1ll * (p - l + 1) * (r - p + 1) * a[p];
    ans += sf[r] - sf[p] - f[p] * (r - p);
    ans += sg[l] - sg[p] - g[p] * (p - l);
    res ^= gen::lastans = ans;
    // printf("%lld\n", ans);
  }
  printf("%llu\n", res);
}
```
