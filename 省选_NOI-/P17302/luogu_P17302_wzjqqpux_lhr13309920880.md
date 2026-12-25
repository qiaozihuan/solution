一道很明显的贪心。

思路分析：

题目要求购买所有纪念品，可以任意购买优惠券，求最小花费。

优惠券的效果是：购买后，下一次购买的物品价格变为 $\max(x-c,0)$（$x$ 为该物品原价），且优惠券本身价格 $b$。优惠券不能叠加，每个物品只能购买一次。

我们可以将问题转化为：初始有 $n$ 个待支付的金额（纪念品价格），每次可以使用一张优惠券，将当前最大的一个金额 $x$ 变为 $\max(x - c, 0)$，同时我们需要额外支付优惠券的价格 $b$。若使用优惠券能使得总花费减少（即折扣收益大于券成本），则使用它。

贪心策略：

将所有待支付金额放入一个大根堆（优先队列）。

将优惠券按参数 $c$ 从大到小排序。因为 $c$ 越大，能带来的折扣上限越高，优先匹配当前最大的价格，这样即使不能完全抵消，也能最大化折扣收益。

依次考虑每张优惠券，取出当前堆顶最大金额 $x$：

实际折扣 $\text{discount} = \min(x, c)$。

净收益 $\text{profit} = \text{discount} - b$。

若 $\text{profit} < 0$，说明使用该券会导致总花费增加，跳过（继续尝试下一张券，因为后面 $c$ 更小，但 $b$ 也可能更小，仍可能出现正收益）。

若 $\text{profit} \ge 0$，则使用该券：

将 $x$ 从堆中移除。

支付优惠券本身的价格 $b$，并将 $b$ 作为新的待支付金额放入堆中（因为它也可能被后续优惠券折扣）。

累计总收益 $\text{gain} \mathrel{+}= \text{profit}$。

最终，总花费 $=$ 初始纪念品总价 $-$ 总收益 $\text{gain}$ $+$ 堆中剩余的所有金额（这些必须原价支付）。

总复杂度：$\mathcal{O}((n + m) \log (n + m))$，满足数据范围要求。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
const int N = 5e5 + 5;

struct Coupon {
    int b, c;   // 优惠券价格 b，参数 c
} cp[N];

// 按 c 从大到小排序
bool cmpC(Coupon x, Coupon y) {
    return x.c > y.c;
}

int n, m;

signed main() {
    ios::sync_with_stdio(0);
    cin.tie(0);
    int T;
    cin >> T;
    while (T--) {
        cin >> n >> m;
        priority_queue<int> pq;   // 大根堆：存放所有待支付金额
        int sum = 0;              // 所有纪念品原价总和
        for (int i = 1; i <= n; ++i) {
            int x;
            cin >> x;
            sum += x;
            pq.push(x);
        }

        for (int i = 1; i <= m; ++i) cin >> cp[i].b;
        for (int i = 1; i <= m; ++i) cin >> cp[i].c;

        // 将所有优惠券按参数 c 降序排序
        sort(cp + 1, cp + 1 + m, cmpC);

        int gain = 0;   // 累计总收益（折扣总额 - 优惠券价格）
        for (int i = 1; i <= m; ++i) {
            if (pq.empty()) break;      // 没有可折扣的物品
            int x = pq.top();           // 当前最大待支付金额
            int discount = min(x, cp[i].c);
            int profit = discount - cp[i].b;

            if (profit < 0) continue;   // 该券当前无正收益，跳过

            pq.pop();                    // 移除被折扣的最大金额
            pq.push(cp[i].b);            // 优惠券本身价格入堆，可被后续券折扣

            gain += profit;              // 累加收益
        }

        // 最终答案 = 原价总和 - 收益
        // （堆中剩余金额已在 sum 中未被 gain 抵扣，故直接相减即可）
        cout << sum - gain << '\n';
    }
    return 0;
}
```
