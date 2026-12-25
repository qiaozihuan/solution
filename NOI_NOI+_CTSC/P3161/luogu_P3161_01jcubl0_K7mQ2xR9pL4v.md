upd：2024-2-17 更改了代码。

## 思路

这么一道爆搜能评紫也是真离谱。

首先我们对于范围 $n \leq 15$ 下手，再联想起每一个单子接还是不接的问题，可以想到，依次枚举每一个单子接还是不接，此处你可以是二进制枚举 $0 \sim 2^n - 1$，也可以直接 `dfs` 暴力，当然这对答案没有影响。

接下来是对于每一个种类选取的方式。

我们枚举了该种方式，那么我们就可以对于该种方式，计算得到的价值。

具体地，我们对于每两个订单，期间的间隙会有一些选择，那么这么多的时间可以选择，提升生产力一段时间，然后再生产一段时间，然后就是一个一元二次方程（此处设 $a$ 为原来的生产力，$b$ 为间隙时间，$c$ 为需要的量，$x$ 为提高生产力的时间）：

$$(a + x) \times (b - x) = c$$

可得：

$$x \times x + (a - b) \times x + c - a \times b = 0$$

然后算一下判别式是否 $\geq 0$，如果不是的话就说明这个方案是不合法的，是的话就可算出：

$$x = \lfloor \dfrac{b - a + \sqrt{(b+a)^2} - 4 \times c}{2} \rfloor$$

最后对于每种情况取 $\max$ 便可。

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;
int n;
struct node {
    int x, y, z;
} a[101001], choose[101001];
ll ans = 0;
ll find_(ll x, ll y, ll z) {
    ll a = 1;
    ll b = x - y;
    ll c = z - x * y;
    ll d = b * b - 4 * a * c;// 根
    if (d < 0) return -1;
    return floor((-b + sqrt(d)) / 2 / a);
}
void check(int len) {
    ll l_l = 0;
    for (int i = 1; i <= len; ++i) {
        l_l += choose[i].z;
    }
    if (l_l <= ans) return ;
    ll res = 1;
    ll b = 0;
    bool flag = 1;
    for (int i = 1; i <= len; i++) {
        ll t = choose[i].x - choose[i - 1].x;
        ll sum = 0;
        for (int j = i; j <= len; j++) {
            sum += choose[j].y;
            if (sum > b)
                t = min(t, find_(res, choose[j].x - choose[i - 1].x, sum - b));
        }
        if (t < 0) return ;
        res += t;
        b += res * (choose[i].x - choose[i - 1].x - t) - choose[i].y;
    }
    if (flag) ans = max(ans, l_l);
}
void dfs(int last, int len) {
    check(len);
    if (last == n + 1) return ;
    for (int i = last + 1; i <= n; ++i) {
        choose[len + 1] = a[i];
        dfs(i, len + 1);
        choose[len + 1] = {0, 0, 0};
    }
}
int main() {
    scanf("%d", &n);
    for (int i = 1; i <= n; ++i) scanf("%d%d%d", &a[i].x, &a[i].y, &a[i].z);
    sort(a + 1, a + 1 + n, [&](node x, node y) {
        return x.x < y.x;
    });
//  for (int i = 0; i < (1 << n); ++i) {
//      int len = 0;
//      for (int j = 1; j <= n; ++j)
//          if (i & (1 << (j - 1))) choose[++len] = a[j];
//      check(len);
//  }
    dfs(0, 0);
    printf("%lld\n", ans);
    return 0;
}
```
