居然爆掉了，送一个 $O(H)$ 的做法。

## 题意

给定 $H$ 个英雄和 $M$ 个怪兽围成一圈，他们依次进行攻击，都可以攻击任意一个敌人。怪兽被打 $K$ 下就会死，英雄不会。求英雄最少总共被打几次。满足 $H \le 3000, M \le 10^9$。

当然，看到上面时间复杂度的都知道 $H$ 可以开到更大。

## 题解

最优调度下，每轮 $H$ 次英雄攻击都不会浪费，且会集火攻击一只怪兽。因此第 $j$ 只被消灭的怪兽（按消灭顺序编号）的死亡轮次为：

$$
t_j = \left\lceil \frac{jK}{H} \right\rceil
$$

而杀死它的英雄的编号是：

$$
h_j = ((jK - 1) \bmod H) + 1
$$

显然一只怪兽至少攻击 $t_j - 1$ 次。

若一只怪兽在死亡轮中**先于**杀死它的英雄行动，则它多攻击一次。于是：

$$
\text{ans} = \text{base} + S
$$

其中：

$$
\text{base} = \sum_{j = 1}^{M} \left( \left\lceil \frac{jK}{H} \right\rceil - 1 \right)
$$

而 $S$ 是“在死亡轮中先行动”的怪兽数。

### 计算 base

容易发现 $t_j$ 有一定规律。因为：

$$
t_{j + H} = \left\lceil \frac{(j + H)K}{H} \right\rceil
= \left\lceil \frac{jK}{H} \right\rceil + K
= t_{j} + K
$$

所以可以用等差数列的和算出 $t_j$ 的前缀和的 $H$ 倍数项。

对于首项和剩下的部分暴力算即可。

### 计算修正项 S

需要说明，$\text{base}$ 是我们用集火攻击怪兽的策略就确定了的，而具体选择什么怪兽只会影响 $S$。

首先计算出每个英雄斩杀的怪兽数量 $\text{cntH}_{1 \cdots H}$。这个类似上面，因为有 $H$ 的周期。

设怪兽原始所属英雄编号为 $t$。若配对满足 $t \ge h$，则怪兽在死亡轮中**后于**英雄行动，不产生额外攻击。

这是个经典的贪心问题（用 Q 指导的话来说，是“阈值二分图最大匹配”）。

我们只需从大到小贪心：依次把怪兽填入英雄后面。维护 $\text{avail}$ 为编号 $\ge v$ 的可用空位数，把 $\text{cntH}_{v}$ 个怪兽尽量配给这些空位。

而没有配上的怪兽就是会产生攻击的。这样可以保证攻击次数最少。

## Code

```cpp
#include <bits/stdc++.h>
using ll = long long;

const int N = 3005;
ll H, K, M, cntT[N], cntH[N];

int main() {
#ifdef PANGUN
    freopen(".in", "r", stdin);
    freopen(".out", "w", stdout);
#endif

    scanf("%lld%lld", &H, &K);
    for (ll i = 1; i <= H; ++i) {
        scanf("%lld", &cntT[i]); M += cntT[i];
    }

    ll res = 0; for (ll i = 1; i <= H; ++i) res += (i * K - 1) / H;
    ll ans = (res * 2 + H * K * ((M - 1) / H - 1)) * ((M - 1) / H) / 2;
    for (ll i = ((M - 1) / H) * H + 1; i <= M; ++i) ans += (i * K - 1) / H;

    for (ll i = 1; i <= H; ++i) ++cntH[(i * K - 1) % H + 1];
    for (ll i = 1; i <= H; ++i) cntH[i] *= (M - 1) / H;
    for (ll i = ((M - 1) / H) * H + 1; i <= M; ++i) ++cntH[(i * K - 1) % H + 1];
    ll avail = 0, safe = 0;
    for (ll i = H; i >= 1; --i) {
        avail += cntT[i];
        ll tmp = std::min(cntH[i], avail);
        safe += tmp; avail -= tmp;
    }
    ans += M - safe;
    printf("%lld\n", ans);
    return 0;
}
```
