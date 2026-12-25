首先，$T$ 没有用，因为如果在 $T$ 中 $a$ 在 $b$ 后面，交换 $(a,b)$ 使其满足条件一后，条件二仍满足。因此对于后面三个序列，令 $i$ 元素第 $j$ 个属性的值为 $i$ 在第 $j$ 个排列当中的位置，那么答案等价于三维偏序对数量。

直接 CDQ 分治复杂度是 $\mathcal O(n\log^2 n)$ 的，不过可以容斥做到单 $\log$。

设 $f(k)$ 表示恰好 $k$ 维有偏序的点对数量，我们的答案就是 $f(0)$（交换二者后，等价于三维偏序对数量），$g(k)$ 表示指定 $k$ 维有偏序其余不管的点对数量。根据二项式反演：

$$
f(0)=\sum_{i=0}^3 (-1)^i g(i)
$$

$f(0)=f(3)$，代入 $f(3)$ 又有 $f(3)=g(3)$，因此

$$
f(0)=g(0)-g(1)+g(2)-f(0)
$$

令 $S_{ij}$ 表示仅考虑 $i$ 和 $j$ 两维的二维偏序对数量。

$$
2f(0)=n(n-1)-\cfrac{3}{2}\cdot n(n-1)+S_{12}+S_{13}+S_{23}
$$

因此

$$
f(0)=\cfrac{S_{12}+S_{13}+S_{23}-\cfrac{1}{2}\cdot n(n-1)}{2}
$$

```cpp
#include <iostream>
#include <algorithm>

using namespace std;

const int kMaxN = 5e5 + 5;

struct {
  int a, b, c;
} a[kMaxN];

int tr[kMaxN], n;
long long ans;

void modify(int x, int d) {
  for (; x <= n; x += x & -x) {
    tr[x] += d;
  }
}

int query(int x) {
  int res = 0;
  for (; x; x -= x & -x) {
    res += tr[x];
  }
  return res;
}

int main() {
  cin.tie(0)->sync_with_stdio(0);
  cin >> n;
  for (int i = 1, x; i <= n; i++) {
    cin >> x;
  }
  for (int i = 1, x; i <= n; i++) {
    cin >> x;
    a[x].a = i;
  }
  for (int i = 1, x; i <= n; i++) {
    cin >> x;
    a[x].b = i;
  }
  for (int i = 1, x; i <= n; i++) {
    cin >> x;
    a[x].c = i;
  }
  // 1, 2 维偏序
  sort(a + 1, a + n + 1, [](auto a, auto b) {
    return a.a < b.a;
  });
  for (int i = 1; i <= n; i++) {
    ans += query(a[i].b);
    modify(a[i].b, 1);
  }
  // 1, 3 维偏序
  fill(tr + 1, tr + n + 1, 0);
  for (int i = 1; i <= n; i++) {
    ans += query(a[i].c);
    modify(a[i].c, 1);
  }
  // 2, 3 维偏序
  sort(a + 1, a + n + 1, [](auto a, auto b) {
    return a.b < b.b;
  });
  fill(tr + 1, tr + n + 1, 0);
  for (int i = 1; i <= n; i++) {
    ans += query(a[i].c);
    modify(a[i].c, 1);
  } 
  ans -= 1LL * n * (n - 1) / 2;
  cout << ans / 2 << '\n';
  return 0;
}
```
