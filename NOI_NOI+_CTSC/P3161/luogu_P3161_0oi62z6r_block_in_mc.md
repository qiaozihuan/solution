## 题意简述

有 $n$ 个订单，其中的第 $i$ 个 $(t_i,\ g_i,\ m_i)$ 代表在时刻 $t_i$ 要提供 $g_i$ 个商品并获得 $m_i$ 的报酬。你可以选择其中若干个完成。在时刻 $0$，你的生产力为 $1$。每一时刻，设生产力为 $p$，你可以进行以下两种操作之一：

* 生产 $p$ 个商品；
* 把自己的生产力设为 $p+1$。

求出你最多能获得多少报酬。
 
## 思路

这是一道简单紫题。

先看题面，感觉像背包，看到数据范围：$n\le15$，这不乱搞都能过？

考虑枚举每一个订单接受或者不接受，一共 $2^n\le32768$ 种情况，可以接受。然后对于每一种情况，如果所有订单都能被完成并且订单总价值大于当前答案，就把答案设为订单总价值。

现在看看怎么算出订单能否被完成。假设在 $t$ 的时间内，我们要制作 $c$ 件物品。我们肯定要优先加生产力，用剩下的时间生产商品。加生产力越多，对以后越有好处。设现在的生产力为 $p$，最多有 $x$ 的时间增加生产力，可以得到：

$$(p+x)(t-x)=c$$

化简得到：

$$x^2+(p-t)x-pt+c=0$$

于是有了求根公式：

$$x=\dfrac{(t-p)\pm\sqrt{(p-t)^2-4(c-pt)}}{2}$$

根越大越好，因此 $\pm$ 只需要取 $+$。

这个时候，$x$ 可能是一个小数，而我们处理的是整数时间，如果向上取整可能生产时间会不够，因此我们要向下取整。即：

$$x=\lfloor\dfrac{(t-p)+\sqrt{(p-t)^2-4(c-pt)}}{2}\rfloor$$

如果方程没有根或根小于 $0$，代表这种情况没法完成所有订单。代码如下：

```cpp
ll get_ans(ll cnt, ll power, ll time) {
    ll b = power - time, c = cnt - power * time;
    if (b * b - 4 * c < 0) return -1;
    return floor((-1 * b + sqrt(b * b - 4 * c)) / 2);
}
```

要注意的是，在计算第 $i-1$ 到第 $i$ 个订单所最多能增加多少生产力时，不能只计算第 $i$ 个订单，要枚举到 $n$ 并求最小值，否则可能满足了当前的订单，但以后的订单无法满足。

由于 $t_i\le10^5,\ g_i\le10^9$，在计算 $(p-t)^2$ 时可能会爆出 `int` 范围，需要开 `long long`。

还有要注意的是，订单不一定按时间顺序给出，因此在计算前需要先排序；为了订单生产的商品数量可能会超过目标，因此要开一个变量存储当前的商品数量。

时间复杂度 $O(2^n\times n^2)$。

## 代码

```cpp
#include <bits/stdc++.h>
typedef long long ll;
using namespace std;
const ll N = 20;
struct plan { ll time, count, price; } ps[N];
ll n, ans, flag[N];
bool cmp(plan a, plan b) { return a.time < b.time; }
ll get_ans(ll cnt, ll power, ll time) {
    // 求解二元一次方程
    ll b = power - time, c = cnt - power * time;
    if (b * b - 4 * c < 0) return -1;
    return floor((-1 * b + sqrt(b * b - 4 * c)) / 2);
}
void check(vector<plan> plans) {
    // 对每一个情况进行处理
    ll cnt = 0, power = 1, res = 0; // 当前数量, 生产力, 处理完这种情况所能获得的价值
    ll l = plans.size(); // 当前情况的订单数量
    for (int i = 0; i < l; i++) {
        plan now = plans[i], last; // 现在处理的订单, 上一个订单
        if (i > 0) last = plans[i-1];
        else last = {};
        ll sum = 0, time = now.time - last.time; // 计算剩余时间
        for (int j = i; j < l; j++) {
            // 枚举每一个订单，找到最多能增加多少生产力
            sum += plans[j].count;
            if (sum > cnt)
                time = min(time, get_ans(sum - cnt, power, plans[j].time - last.time));
        }
        if (time < 0) return; // 无法满足订单
        power += time;
        cnt += power * (now.time - last.time - time) - now.count; // 加上剩下的零件
        res += now.price;
    }
    ans = max(ans, res);
}
vector<plan> deal() {
    // 把 dfs 的结果转化为 vector<plan>
    vector<plan> res;
    for (ll i = 1; i <= n; i++)
        if (flag[i])
            res.push_back(ps[i]);
    return res;
}
void dfs(ll idx) {
    // dfs 枚举每一种情况
    if (idx == n+1) { check(deal()); return; }
    flag[idx] = 1; dfs(idx+1);
    flag[idx] = 0; dfs(idx+1);
}
int main() {
    scanf("%lld", &n);
    for (ll i = 1; i <= n; i++) scanf("%lld%lld%lld", &ps[i].time, &ps[i].count, &ps[i].price);
    sort(ps+1, ps+n+1, cmp); // 按照时间排序
    dfs(1);
    printf("%lld", ans);
    return 0;
}
```
