> 官方题解，这道题整体更像工程调参题而非典型算法竞赛题，在此命题组对此带来的困扰表示歉意。

在这里提供一个简单的交互思路。

1. 我们不妨先假设这个图形是圆形。

2. 二分寻找在 $x$ 上且在形内最右的格点 $(m, 0)$，此时半径落在 $[m, m + 1)$。

3. 随后选定若干条原点发出的射线，在这些射线上选两个点，一个是落在 $r = m$ 的圆内距离原点最远的点，另一个是落在 $r = m + 1$ 的圆外距离原点最近的点。

4. 依次检验这两个点，必须是一内一外才能说明这个图形肯定是圆，否则这个图形就是正方形。

不幸的是，这只是一个简要的思路，我们如果这样实现的话会遇到如下的问题：

### 我们需要选择哪些射线？

通过暴力调参，我们发现在半径较小的情况下可能会产生较多的反例，反而在半径较大（$R > 10$）的情况下这个“射线两点法”在选择 6 条射线的前提下是必过的，这个通过简单的误差分析就可以证明。

为了保证 $R \le 10$ 也能通过，通过暴力，我们至少要选择如下方向的射线，半径较大选前 6 条就能过：

```text
{1, 1}，{2, 1}，{1, 2}，{3, 1}，{1, 3}，{3, 2}，{2, 3}，{1, 4}，{4, 1}，{1, 5}，{5, 1}，{2, 5}，{5, 2}，{3, 5}，{5, 3}，{3, 8}，{8, 3}
````

### 这样的次数会是多少？

二分大约需要 17 次，这些点全验一遍需要 34 次，这个是不能通过的。

幸运的是我们有如下的两个优化策略：

* 第一步二分首先选择 $m = 10$，这样对于 $m \le 10$ 能省出很多次数，大约只需要 5 次，而 $m > 10$ 只需要 $18 + 2 \times 6 = 30$ 次也可以得到必过的结果。
* $m < 10$ 时会漏过的正方形在后半的特判我们仅仅考虑取那个在圆外的点，因为这些射线都是针对特定的正方形，圆外点一定会被取到正方形内，否则 $m$ 本身就会过大，这样 $m \le 10$ 只需要 $5 + 6 \times 2 + 11 = 28$ 次左右即可。

### NotConfirm 的情况多吗？有哪些？

满足 NotConfirm 有且仅有覆盖的格点集合完全相等，这样的图形首先得要满足关于坐标轴对称，其次还不能太大，因此有且仅有顶点在

$$
(0, 1), (0, 2), (1, 0), (1, 1), (2, 0), (2, 2)
$$

上的圆或正方形能满足。

因此特判是简单的，我们考虑下列特判：

* 这时候 $m \le 2$，对应上述检验全通过的很少，唯一会漏过来满足能区分且符合 $m \le 2$ 的圆仅有 $(2, 1)$ 这个圆。
* 区分这个只需要查询 $(2, 1)$ 在内、$(2, 2)$ 不在内就行了。
* 剩下情况都是完全不可能区分的，NotConfirm 就可以了。

通过上述三个问题的讨论这道题就结束了，需要大量的调参和分析，对拍几乎必不可少。

当然这道题大概率存在一些非预期解，期望能有比题解更加优美的做法。

::::success[STD Code]
```cpp
#include <bits/stdc++.h>
typedef int64_t LL;
using std::cin, std::cout, std::endl, std::vector, std::pair;

void solve()
{
    auto Query = [](int a, int b) {
        cout << "? " << a << " " << b << endl;
        cout.flush();
        std::string res;
        cin >> res;
        return res == "IN" ? 1 : 0;
    };

    auto Answer = [](int t) {
        if (t == 0)
            cout << "! Bumper" << endl;
        else if (t == 1)
            cout << "! Kevin" << endl;
        else
            cout << "! NotConfirm" << endl;
        cout.flush();
        std::string res;
        cin >> res;
    };
    
    int l = 1, r = 200000;

    int ans1 = Query(10, 0);
    if (ans1 == 0)
        r = 10;

    int mid = (l + r) / 2;
    while (l < r)
    {
        mid = (l + r) / 2;
        int ans = Query(mid, 0);
        if (ans == 1)
            l = mid + 1;
        else
            r = mid;
    }
    mid = l - 1;
    vector<pair<int, int>> dir = {{1, 1}, {2, 1}, {1, 2}, {3, 1}, {1, 3}, {3, 2}, {2, 3}, {1, 4}, {4, 1}, {1, 5}, {5, 1}, {2, 5}, {5, 2}, {3, 5}, {5, 3}, {3, 8}, {8, 3}};
    bool stop = 0;
    for (auto [dx, dy] : dir)
    {
        long double step = sqrt(1.0 * (dx * dx + dy * dy));
        int lowerbound = floor(mid / step);
        int upperbound = ceil((mid + 1) / step);
        pair<int, int> in = {lowerbound * dx, lowerbound * dy};
        pair<int, int> out = {upperbound * dx, upperbound * dy};
        if (dx == 2 && dy == 3)
            stop = 1;
        if (mid >= 10 && stop)
            break;
        if (!stop)
        {
            int ans1 = Query(in.first, in.second);
            if (ans1 == 0)
            {
                Answer(1);
                return;
            }
        }
        int ans2 = Query(out.first, out.second);
        if (ans2 == 1)
        {
            Answer(1);
            return;
        }
    }
    if (mid > 2)
        Answer(0);
    else
    {
        int cnt = Query(1, 2);
        cnt += Query(2, 1);
        cnt += Query(2, 2);
        if (cnt == 2)
            Answer(0);
        else
            Answer(2);
    }
    return;
}

int main()
{
    std::ios::sync_with_stdio(false);
    cin.tie(nullptr);
    cout.tie(nullptr);

    int testcases = 1;
    cin >> testcases;
    for (int i = 1; i <= testcases; i++)
        solve();
}


```

::::
