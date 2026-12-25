要是所有 $a$ 在 $b$ 后面，可以将 $a$ 和 $b$ 交换，这样 $T$ 也就没用了，转化为了一个三维偏序模板，$\mathcal{O}(n \log^2 n)$ 卡一卡就过了。

:::success[代码]
```cpp
#include <bits/stdc++.h>
using namespace std;
using LL = long long;
const int N = 5e5 + 5;
LL n, ans;
struct V {
  LL a, b, c;
} a[N];
struct BIT {
  LL t[N];
  void U(int x, LL v) {
    for (; x <= n; x += x & -x) t[x] += v;
  }
  LL Q(int x) {
    LL s = 0;
    for (; x; x -= x & -x) s += t[x];
    return s;
  }
} tr;
void cdq(int l, int r) {
  if (l == r) return;
  int o = l + r >> 1;
  cdq(l, o), cdq(o + 1, r);
  int i = l;
  for (int j = o + 1; j <= r; j++) {
    for (; i <= o && a[i].b <= a[j].b; i++) tr.U(a[i].c, 1);
    ans += tr.Q(a[j].c);
  }
  for (int j = l; j < i; j++) tr.U(a[j].c, -1);
  sort(a + l, a + r + 1, [](V x, V y) { return x.b < y.b; });
}
int main() {
  cin.tie(0)->sync_with_stdio(0);
  cin >> n;
  for (int i = 1, x; i <= n; i++) cin >> x;
  for (int i = 1, x; i <= n; i++) cin >> x, a[x].a = i;
  for (int i = 1, x; i <= n; i++) cin >> x, a[x].b = i;
  for (int i = 1, x; i <= n; i++) cin >> x, a[x].c = i;
  sort(a + 1, a + n + 1, [](V x, V y) { return x.a < y.a; });
  cdq(1, n), cout << ans;
  return 0;
}
```
:::

我们显然不会止步于此，考虑二项式反演。设 $f(k)$ 表示恰好有 $k$ 个维度满足偏序关系的数量，$g(k)$ 表示固定 $k$ 个维度满足，其他随意的数量。有

$$f(k) = \sum_{i = k}^3 (-1) ^ {i - k} \binom i k g(i)$$

答案就是 $f(3)$。当你带入原式后就会发现一个神奇的结论：$f(3) = g(3)$。

稍微观察一下可以发现 $f(3) = f(0)$，所以有

$$\begin{align*}
f(0) &= \sum_{i = 0}^3 (-1) ^ i g(i) \\
&= g(0) - g(1) + g(2) - g(3) \\
&= n(n - 1) - \frac{3n(n - 1)}{2} + g(2) - f(3) \\
&= -\frac{n(n - 1)}{2} + g(2) - f(0)
\end{align*}$$

解得 $f(0) = \dfrac{g(2) - \frac{n(n - 1)}{2}}{2}$，$g(2)$ 用三遍二维偏序求出即可。

:::success[代码]
```cpp
#include <bits/stdc++.h>
using namespace std;
using LL = long long;
const int N = 5e5 + 5;
LL n, ans;
array<int, 3> a[N];
struct BIT {
  LL t[N];
  void U(int x, LL v) {
    for (; x <= n; x += x & -x) t[x] += v;
  }
  LL Q(int x) {
    LL s = 0;
    for (; x; x -= x & -x) s += t[x];
    return s;
  }
} tr;
LL Solve(int p, int q) {
  fill(tr.t + 1, tr.t + n + 1, 0);
  LL ans = 0;
  sort(a + 1, a + n + 1, [&](auto x, auto y) { return x[p] < y[p]; });
  for (int i = 1; i <= n; i++) {
    ans += tr.Q(a[i][q]), tr.U(a[i][q], 1);
  }
  return ans;
}
int main() {
  cin.tie(0)->sync_with_stdio(0);
  cin >> n;
  for (int i = 1, x; i <= n; i++) cin >> x;
  for (int j = 0; j < 3; j++) {
    for (int i = 1, x; i <= n; i++) cin >> x, a[x][j] = i;
  }
  cout << (Solve(0, 1) + Solve(0, 2) + Solve(1, 2) - n * (n - 1) / 2) / 2;
  return 0;
}
```
:::
