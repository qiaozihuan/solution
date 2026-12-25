以下使用题目中的 $v$ 代表一个物品的原价。

### 题目大意

有 $n$ 个纪念品，第 $i$ 个价格为 $a_i$，和 $m$ 张优惠券，第 $i$ 个价格为 $b_i$，参数（即降价金额）为 $c_i$。优惠券只能用于下一个购买的物品（无论是纪念品还是优惠券），使其价格变为 $\max(0, v - c_i)$。求出买下所有纪念品的最小价格。

### 题目思路

显然，如果一张优惠券不能省钱，我们一定不会买它；因此，我们只应该购买满足 $\max(0, v - c_i) + b_i < v$ 的优惠券。

同时，为了省更多的钱，$c_i$ 较大的优惠券应当匹配给原价较高的物品使用，因此将优惠券按照 $c_i$ 从大到小排序，优先使用 $c_i$ 较大的优惠券。

对于需要购买的物品（纪念品及要用的优惠券），我们考虑使用**优先队列**存储（价格更高的物品优先级更高），初始时将所有纪念品加入队列。之后，我们按顺序依次取出每一张优惠券。此时有两种情况：

- $\max(0, v - c_i) + b_i < v$，优惠券可以省钱，则使用该优惠券并将该物品弹出，把该优惠券的价格 $b_i$ 加入优先队列，答案加上 $\max(0, v - c_i)$；
- $\max(0, v - c_i) + b_i \ge v$，优惠券不能够省钱，则不使用该优惠券，物品继续放在优先队列中，等待下一张优惠券。

注意，最后有可能会剩余一些物品无法优惠购买，答案还需要加上这些物品的金额。

:::success[AC 代码：]
```cpp
#include <iostream>
#include <algorithm>
#include <queue>
using namespace std;

int m, n, t, x, a[500010];
long long ans;
priority_queue<int> q;

struct Coupon
{
    int b, c;
}cp[500010];

bool cmp(Coupon x, Coupon y)
{
    return x.c > y.c;
}

int main()
{
    ios::sync_with_stdio(false);
    cin.tie(0);
    cin >> t;
    while (t--)
    {
        ans = 0;
        cin >> n >> m;
        for (int i = 1; i <= n; i++)
        {
            cin >> a[i];
            q.push(a[i]);
        }
        for (int i = 1; i <= m; i++)
        {
            cin >> cp[i].b;
        }
        for (int i = 1; i <= m; i++)
        {
            cin >> cp[i].c;
        }
        sort(cp + 1, cp + m + 1, cmp);
        for (int i = 1; i <= m; i++)
        {
            x = q.top();
            q.pop();
            if (max(0, x - cp[i].c) + cp[i].b < x) //使用优惠券
            {
                ans += max(0, x - cp[i].c);
                q.push(cp[i].b);
            }
            else //不用优惠券
            {
                q.push(x);
            }
        }
        while (!q.empty())
        {
            ans += q.top();
            q.pop(); //记录剩余物品，同时清空队列
        }
        cout << ans << '\n';
    }
    return 0;
}
```
:::
