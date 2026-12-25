### [P17846 回天](https://www.luogu.com.cn/problem/P17846)

设 $A, B$ 都是不可重集，不影响 $f(A)$。

对于最优化问题，可以尝试先估计平凡的下界。考虑 $A$ 只含 $\max a$ 的情况，此时混乱值至少为 $1 + \max a$。

如果 $|A|\geq 2$，那么 $\gcd A$ 不大于 $\max A$ 的一半。因此，如果 $|A|, |B|\geq 2$，那么
$$
f(A) + f(B) \leq \frac {\max A + \max B} 2  \leq \frac {\max a + \max a} 2 \leq \max a.
$$
不妨设 $|A| = 1$。最直接的想法是放最大值。放其他值可不可以呢？次大值显然是有可能的，考虑 $[3, 5, 6]$。第三大值呢？当 $x < y$ 时 $\gcd(x, y) \leq y - x$，如果 $A$ 只含第三大值，那么 $f(B)$ 不超过最大值减去次大值，依然不优。

因此，只需考虑 $A$ 放最大值或次大值的情况，用线段树维护。

> 显然，需要维护最大值 $mx$ 以及除了最大值以外所有数的 $\gcd$（记为 $fb$），（严格）次大值 $smx$ 以及除了次大值以外所有数的 $\gcd$（记为 $sfb$）。
>
> 合并时，先算出最大值和次大值。对于 $fb$，考虑 $l$ 这一侧的区间：
>
> - 如果该子区间的最大值等于 $mx$，那么贡献即 $fb_l$。
> - 否则，该子区间没有等于 $mx$ 的数（所有数都小于 $mx$），贡献即所有数的 $\gcd$。
>
> 类似考虑 $r$ 侧区间。对于 $sfb$ 是类似的，考虑 $l$ 这一侧的区间：
>
> - 如果该子区间的最大值等于 $smx$，那么贡献即 $fb_l$。
> - 否则，如果该子区间的次大值等于 $smx$，那么贡献即 $sfb_l$。
> - 否则，该子区间没有等于 $smx$ 的数（所有数都小于 $smx$），贡献即所有数的 $\gcd$。
>
> 类似考虑 $r$ 侧区间。综上，额外维护区间所有数的 $\gcd$ 即可。

使用势能分析（修改递归到叶子后向上回溯时 $fb$ 和 $sfb$ 只会变小 $\mathcal{O}(\log V)$ 次，使得计算 $\gcd$ 的总代价均摊为 $\mathcal{O}(\log V)$）可知时间复杂度为 $\mathcal{O}((n + q)(\log n + \log V))$。

注意特判所有数都相等的情况。

```cpp
#include <bits/stdc++.h>
using namespace std;
constexpr int N = 2e5 + 5;
int n, q, a[N];
struct value {
  int mx, smx, fb, sfb, g;
  value operator + (const value &z) const {
    value res;
    res.mx = max(mx, z.mx);
    res.smx = 0;
    for(int v : {mx, smx, z.mx, z.smx}) {
      if(v != res.mx) {
        res.smx = max(res.smx, v);
      }
    }
    res.fb = __gcd(mx == res.mx ? fb : g, z.mx == res.mx ? z.fb : z.g);
    if(res.smx) {
      res.sfb = __gcd(mx == res.smx ? fb : (smx == res.smx ? sfb : g),
                     z.mx == res.smx ? z.fb : (z.smx == res.smx ? z.sfb : z.g));
    }
    else res.sfb = 0;
    res.g = __gcd(g, z.g);
    return res;
  }
} val[N << 2];
void build(int l, int r, int x) {
  if(l == r) return val[x] = {a[l], 0, 0, 0, a[l]}, void();
  int m = l + r >> 1;
  build(l, m, x << 1);
  build(m + 1, r, x << 1 | 1);
  val[x] = val[x << 1] + val[x << 1 | 1];
}
void modify(int l, int r, int p, int x) {
  if(l == r) return val[x] = {a[p], 0, 0, 0, a[p]}, void();
  int m = l + r >> 1;
  if(p <= m) modify(l, m, p, x << 1);
  else modify(m + 1, r, p, x << 1 | 1);
  val[x] = val[x << 1] + val[x << 1 | 1];
}
int main() {
  ios::sync_with_stdio(0), cin.tie(0), cout.tie(0);
  cin >> n;
  for(int i = 1; i <= n; i++) cin >> a[i];
  build(1, n, 1);
  cout << (val[1].smx ? max(val[1].mx + val[1].fb, val[1].smx + val[1].sfb) : val[1].mx * 2) << "\n";
  cin >> q;
  for(int i = 1; i <= q; i++) {
    int p, v;
    cin >> p >> v, a[p] = v;
    modify(1, n, p, 1);
  cout << (val[1].smx ? max(val[1].mx + val[1].fb, val[1].smx + val[1].sfb) : val[1].mx * 2) << "\n";
  }
  return 0;
}
```
