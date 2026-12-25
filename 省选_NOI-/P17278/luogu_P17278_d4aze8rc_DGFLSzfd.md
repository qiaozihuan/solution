考场上由于我先想到的是 $V$ 序列的性质，这让我 $s(x)$ 的转化卡了很久，但不得不说这是一个思维链路环环相扣的好题。

## 思路

我们的计算目标是 $s(x) = \vert{}\sum_{i = 0}^n x_i\vert{}$，但是 $n \le 10^9$，显然不可能真的把整个序列构造出来再求和，肯定要想办法把这个求和式转化成一个可以直接计算的形式。

题目给出好序列的核心性质是：

$$\vert{}x_i\vert{} = \vert{}x_{i - 1} + 1\vert{}$$

为了去掉绝对值，可以将等式两边同时平方：

$$x_i^2 = (x_{i - 1} + 1)^2$$

$$x_i^2 = x_{i - 1}^2 + 2x_{i - 1} + 1$$

通过简单的移项，我们得到了相邻两项平方的**差分关系**：

$$x_i^2 - x_{i - 1}^2 = 2x_{i - 1} + 1$$

注意到等式右边出现了 $x_{i - 1}$ 的一次项，而这正是我们要求和的东西。

题目要求的是前 $n + 1$ 项（$x_0$ 到 $x_n$）的和。所以我们将上面的差分公式从 $i = 1$ 累加到 $i = n + 1$：

$$\sum_{i = 1}^{n + 1} (x_i^2 - x_{i - 1}^2) = \sum_{i = 1}^{n + 1} (2x_{i - 1} + 1)$$

* **左边**中间项全部抵消，只剩下 $x_{n + 1}^2 - x_0^2$。又因为题目规定 $x_0 = 0$，左边化简为 **$x_{n + 1}^2$**。
* **右边**可以拆分成两部分：$2\sum_{i = 1}^{n + 1}x_{i - 1} + \sum_{i = 1}^{n + 1}1$。前者等价于 $2 \sum_{i = 0}^n x_i$，后者是 $n + 1$。

把左右两边重新组合：

$$x_{n + 1}^2 = 2 \sum_{i = 0}^n x_i + (n + 1)$$

稍微移项整理：

$$\sum_{i = 0}^n x_i = \frac{x_{n + 1}^2 - (n + 1)}{2}$$

因此，题目的不和谐值 $s(x)$ 被转化为：

$$s(x) = \left\vert{} \frac{x_{n + 1}^2 - (n + 1)}{2} \right\vert{}$$

**因此，最小化 $s(x)$，就等价于让终点绝对值 $\vert{}x_{n + 1}\vert{}$ 的平方尽可能接近 $n + 1$。**

---

既然公式只与 $x_{n + 1}^2$ 有关，而 $x_{n + 1}^2 = \vert{}x_{n + 1}\vert{}^2$，我们不妨定义一个非负整数序列 $V_i = \vert{}x_i\vert{}$。

观察 $V_i$ 的转移规律。已知 $x_0 = 0$，所以 $V_0 = 0, V_1 = 1$。
对于后续的项，由于 $V_i = \vert{}x_i\vert{} = \vert{}x_{i - 1} + 1\vert{}$：

* 如果 $x_{i - 1} \ge 0$，则 $V_i = x_{i - 1} + 1 = V_{i - 1} + 1$。
* 如果 $x_{i - 1} < 0$，则 $V_i = -x_{i - 1} - 1 = V_{i - 1} - 1$。

这说明，$V$ 序列相邻两项之差的绝对值恒为 $1$（即 $\vert{}V_i - V_{i - 1}\vert{} = 1$）。
因此，$V$ 序列可以视为一条起点为 $0$，每一步只能 $+1$ 或 $-1$，并且始终不能走到负数的路径。
经过任意 $k$ 步后，所在位置 $V_k$ 的奇偶性必定与步数 $k$ 的奇偶性完全一致。

题目给了 $m$ 个限制，形如 $x_{w_i} = c_i$。这对 $V$ 序列的构造产生了两个限制。

1. $V_{w_i} = \vert{}c_i\vert{}$。
2. 由公式 $V_i = \vert{}x_i\vert{} = \vert{}x_{i - 1} + 1\vert{}$，如果 $x_{w_i} = c_i$，那么 $V_{w_i + 1} = \vert{}x_{w_i} + 1\vert{} = \vert{}c_i + 1\vert{}$。

如果把下标 $i$ 看作横坐标，把 $V_i$ 看作纵坐标，那么这些限制就相当于规定了 $V$ 序列必须经过的一些点。

将所有限制点按照横坐标排序。考虑相邻两个限制点 $(x_1, y_1)$、$(x_2, y_2)$，记

$$
\Delta x = x_2 - x_1,\qquad
\Delta y = \vert{}y_2 - y_1\vert{}.
$$

两点之间能够通过每步 $\pm 1$ 的方式连接，当且仅当：

1. $\Delta y \le \Delta x$，即纵向需要移动的距离不能超过总步数；
2. $\Delta x \equiv \Delta y \pmod 2$，因为多出来的步数只能通过来回走两步消耗。

---

在通过了所有的限制条件验证后，设排序后的最后一个限制点为 $(W, V)$。此后再没有任何约束，可以自由游走剩下的 $D = n + 1 - W$ 步。

此时 $V_{n + 1}$ 的可达取值恰好是区间 $[\max(0, V - D), V + D]$ 中所有与 $n + 1$ 奇偶性相同的整数。

回忆我们化简的目标：

$$s(x) = \left\vert{} \frac{V_{n + 1}^2 - (n + 1)}{2} \right\vert{}$$

要使 $s(x)$ 最小，也就是让 $V_{n + 1}^2$ 尽可能接近 $n + 1$。
换句话说，我们希望 $V_{n + 1}$ 尽可能接近 $\sqrt{n + 1}$。同时，由于每走一步都会改变位置的奇偶性，$V_{n + 1}$ 还必须与 $n + 1$ 奇偶性相同。

## 代码

找出最理想的取值 $\text{tar} = \lfloor\sqrt{n + 1}\rfloor$ 后，在 $[L, R]$ 区间内靠近 $\text{tar}$ 及其附近几个候选值中，寻找满足奇偶性的最优解。如果最理想的取值落在 $[L, R]$ 之外，则根据二次函数的单调性，直接取靠近靶点的边界 $L$ 或 $R$ 即可。

时间复杂度为 $O(m \log m)$，排序是主要瓶颈。

```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;

void solve()
{
   ll n;
   int m;
   cin >> n >> m;

   vector<pair<ll, ll>> p;
   p.push_back({0, 0});
   p.push_back({1, 1});

   for (int i = 0; i < m; i++)
   {
      ll w, c;
      cin >> w >> c;
      p.push_back({w, abs(c)});
      p.push_back({w + 1, abs(c + 1)});
   }

   sort(p.begin(), p.end());

   ll W = 0, V = 0;
   bool ok = true;
   for (auto &pt : p)
   {
      ll x = pt.first, y = pt.second;
      if (x == W)
      {
         if (y != V)
            ok = false;
      }
      else
      {
         ll dx = x - W, dy = abs(y - V);
         if (dy > dx || (dy % 2) != (dx % 2))
            ok = false;
      }
      if (!ok)
         break;
      W = x; V = y;
   }

   if (!ok)
   {
      cout << "-1\n";
      return;
   }

   ll D = n + 1 - W;
   ll L = max(0LL, V - D), R = V + D;

   ll tar = n + 1;
   ll sq = sqrt(tar);
   ll ans = 2e18;

   if (L % 2 != tar % 2) L++;
   if (R % 2 != tar % 2) R--;

   for (ll i = max(L, sq - 5); i <= min(R, sq + 5); i++)
   {
      if (i % 2 == tar % 2)
         ans = min(ans, abs(i * i - tar) / 2);
   }

   if (L <= R)
   {
      ans = min(ans, abs(L * L - tar) / 2);
      ans = min(ans, abs(R * R - tar) / 2);
   }

   cout << ans << "\n";
}

int main()
{
   cin.tie(0)->sync_with_stdio(0);
   int t;cin >> t;
   while (t--)
      solve();
   return 0;
}
```
