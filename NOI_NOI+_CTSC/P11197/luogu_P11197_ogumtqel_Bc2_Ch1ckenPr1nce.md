## Solution

这一题纯纯诈骗。

首先有一个核心观察：排列 $T$ 是没有用的。

如果在 $T$ 中 $a$ 在 $b$ 后面且 $(a, b)$ 满足条件 2 中的半句话，那么我们把 $a, b$ 交换一下，同样满足条件 2 的另外半句话。

接下来，我们就可以考虑怎么处理条件 2。

换位思考一下，在排列 $P$ 中 $a$ 在 $b$ 前面，不就等价于 $a$ 的位置小于 $b$ 吗？

所以我们可以处理每一只狗在 $P(j)$ 中的位置 $p_{j, i}$，条件 2 即可转化为：满足 $p_{1, a} \le p_{1, b}$ 且 $p_{2, a} \le p_{2, b}$ 且 $p_{3, a} \le p_{3, b}$ 的数量。

三位偏序板子题，时间复杂度 $\mathcal{O}(n \log^2 n)$。

但是，这种解法还可以优化到 $\mathcal{O}(n \log n)$！

考虑使用二项式反演，令 $f(k)$ 表示恰好有 $k$ 维偏序的数对数量，$g(k)$ 表示固定有 $k$ 维偏序，其余固定的数对数量。

由于 $f(k), g(k)$ 满足正变换，根据公式：

$$f(n) = \sum_{i = n}^3 (-1)^{i - n} \binom in g(i)$$

显然有 $f(0) = f(3)$（只不过数对顺序交换了一下），那么有：

$$f(0) = f(3) = g(0) - g(1) + g(2) - g(3)$$

$g(0), g(1)$ 都可以用公式或者手玩一下直接求出，所以我们只需要对 $g(2)$ 做二维偏序即可。

## Code

由于作者是一只慵懒的小猫，所以它只写了 $\mathcal{O}(n \log^2 n)$ 的。

注意卡常。

```cpp
#include <bits/stdc++.h>

using namespace std;

using ll = long long;
using ull = unsigned long long;

const int kMaxN = 5e5 + 10;

int n, t[kMaxN], p[kMaxN];
ll ans;

inline int R() {
  int x = 0, f = 1;
  char ch = getchar();
  while (ch < '0' || ch > '9') {
    if (ch == '-') {
      f = -1;
    }
    ch = getchar();
  }
  while (ch >= '0' && ch <= '9') {
    x = x * 10 + ch - '0';
    ch = getchar();
  }
  return x * f;
}

inline int lowbit(int x) {
  return x & (-x);
}

struct Tree {
  int t[kMaxN];
  void Modify(int x, int k) {
    for (int i = x; i <= 5e5; i += lowbit(i)) {
      t[i] += k;
    }
  }
  int Query(int x) {
    int ans = 0;
    for (int i = x; i; i -= lowbit(i)) {
      ans += t[i];
    }
    return ans;
  }
} tr;

struct Node {
  int a, b, c, cnt;
} a[kMaxN];

inline bool cmp1(Node a, Node b) {
  if (a.a == b.a) {
    if (a.b == b.b) {
      return a.c < b.c;
    }
    return a.b < b.b;
  }
  return a.a < b.a;
}

inline bool cmp2(Node a, Node b) {
  if (a.b == b.b) {
    return a.c < b.c;
  }
  return a.b < b.b;
}

inline void CDQ(int l, int r) {
  if (l == r) {
    return;
  }
  int mid = (l + r) >> 1;
  CDQ(l, mid);
  CDQ(mid + 1, r);
  sort(a + l, a + mid + 1, cmp2);
  sort(a + mid + 1, a + r + 1, cmp2);
  int i = l, j = mid + 1;
  for (; j <= r; ++ j) {
    for (; i <= mid && a[i].b <= a[j].b; ++ i) {
      tr.Modify(a[i].c, 1);
    }
    ans += tr.Query(a[j].c);
  }
  i = l, j = mid + 1;
  for (; j <= r; ++ j) {
    for (; i <= mid && a[i].b <= a[j].b; ++ i) {
      tr.Modify(a[i].c, -1);
    }
  }
}

int main() {
  // ios::sync_with_stdio(0), cin.tie(0), cout.tie(0);
  n = R();
  for (int i = 1; i <= n; ++ i) {
    t[i] = R();
  }
  for (int i = 1; i <= n; ++ i) {
    p[i] = R();
    a[p[i]].a = i;
  }
  for (int i = 1; i <= n; ++ i) {
    p[i] = R();
    a[p[i]].b = i;
  }
  for (int i = 1; i <= n; ++ i) {
    p[i] = R();
    a[p[i]].c = i;
  }
  sort(a + 1, a + n + 1, cmp1);
  CDQ(1, n);
  cout << ans << '\n';
  return 0;
}
```
