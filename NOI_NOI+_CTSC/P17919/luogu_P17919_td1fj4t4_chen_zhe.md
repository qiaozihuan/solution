该题解使用 ChatGPT 生成，已经通过测试数据评测验证

# 题意简述

给 $n$ 位影评人安排出场顺序。第一人给 $m$ 分，其余人只在此前平均分不超过自己的期望 $a_i$ 时给 $m$ 分，否则给 $0$ 分。构造使总分等于 $k$ 的出场顺序。

# 思路

总分取决于有多少人给了满分。第一人一定给满分，所以 $k=0$ 或 $k$ 不是 $m$ 的倍数时直接无解。对于其余情况，目标满分人数为 $k/m$。模拟评分时，若已出场 $i$ 人，其中 $c$ 人给满分，则下一位期望为 $a$ 的人是否给满分，只需判断 $cm\le ia$。当 $i=0$ 时该式也成立，正好统一了第一人的规则。

为了看清排列怎样影响满分人数，固定前面的安排，只比较相邻的两个人。设两人的期望分别为 $a\le b$。如果这两人先出场时都会打同样的分，那么无论先选谁，第二人面对的平均分都相同。让期望更高的 $b$ 排在第二位，给满分的条件更容易满足。如果只有 $b$ 先出场时会给满分，那么先让 $a$ 出场，零分会压低平均分，$b$ 仍会给满分；先让 $b$ 出场，满分不会降低平均分，$a$ 仍给零分。这样，按 $(a,b)$ 排列时，这两人处理完后的满分人数至少和按 $(b,a)$ 排列时一样多，且至多多一人。

这个差值经过后续评分后仍然是 $0$ 或 $1$。两个情况的满分人数相同时，下一步会得到同一个结果。相差一人时，人数更多的情况平均分也更高，下一人只可能同时给满分、同时给零分，或者仅对人数较少的情况给满分。最后一种情况会把差值缩为 $0$。所以把任意相邻的升序对换成降序，最终满分人数只会保持不变或减少 $1$。

从任意排列出发，逐个消除逆序对直到升序，每次交换都不会减少最终满分人数。反过来，可以逐步变成降序且满分人数不增加。因此升序达到最大值，降序达到最小值。我们固定一串把升序变为降序的相邻交换。只要要求的人数在这两个极值之间，由于每步降幅最多为 $1$，沿途一定能遇到它，而且可以按交换次数二分。

具体地，将升序排列中的人从 $0$ 开始编号。第一轮把 $0$ 号一路向右换到末尾，第二轮把 $1$ 号换到倒数第二位，依此类推。前 $r$ 轮结束后，逆序排在末尾的是 $r-1,\ldots,0$ 号，其余人仍是升序。这一轮共要交换 $n-r-1$ 次。要得到做完某个指定次数后的排列，可以逐轮扣去完整轮次的交换次数。若剩下 $s$ 次，就让 $r$ 号排在 $r+1,\ldots,r+s$ 号之后，保留其余人的相对顺序。这样无需模拟每次相邻交换，直接生成排列并评分即可。

# 复杂度分析

排序耗时 $O(n\log n)$。二分的区间长度为 $O(n^2)$，每次构造并评分需要 $O(n)$ 时间，因此总时间复杂度为 $O(n\log n)$，空间复杂度为 $O(n)$。

# 参考代码

相邻交换构造参考官方题包的 `ng.cpp`。[NCPC 2020 官方题包](https://nordic.icpc.io/ncpc2020/)

```cpp
#include <algorithm>
#include <iostream>
#include <numeric>
#include <vector>
using namespace std;

// 构造从升序变到降序的固定相邻交换序列中，第 steps 步的排列。
vector<int> getOrder(const vector<int> &id, long long steps) {
    int n = static_cast<int>(id.size());
    int r = 0;
    while (r + 1 < n && steps >= n - r - 1) {
        steps -= n - r - 1;
        ++r;
    }
    int s = static_cast<int>(steps);
    vector<int> order;
    order.reserve(n);
    for (int i = r + 1; i <= r + s; ++i) order.push_back(id[i]);
    order.push_back(id[r]);
    for (int i = r + s + 1; i < n; ++i) order.push_back(id[i]);
    for (int i = r - 1; i >= 0; --i) order.push_back(id[i]);
    return order;
}

int countFull(const vector<int> &order, const vector<int> &a, int m) {
    int full = 0;
    for (int i = 0; i < static_cast<int>(order.size()); ++i) {
        // 交叉相乘比较，i = 0 时也会判为给满分。
        if (1LL * full * m <= 1LL * i * a[order[i]]) ++full;
    }
    return full;
}

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n, m;
    long long k;
    cin >> n >> m >> k;
    vector<int> a(n), id(n);
    for (int &x : a) cin >> x;
    if (k % m != 0 || k == 0) {
        cout << "impossible\n";
        return 0;
    }
    const long long target = k / m;
    iota(id.begin(), id.end(), 0);
    sort(id.begin(), id.end(), [&](int x, int y) { return a[x] < a[y]; });

    long long lo = 0, hi = 1LL * n * (n - 1) / 2;
    if (countFull(id, a, m) < target ||
        countFull(getOrder(id, hi), a, m) > target) {
        cout << "impossible\n";
        return 0;
    }
    // 找满分人数第一次不超过目标值的时刻。
    while (lo < hi) {
        long long mid = (lo + hi) / 2;
        if (countFull(getOrder(id, mid), a, m) <= target) hi = mid;
        else lo = mid + 1;
    }
    const auto ans = getOrder(id, lo);
    for (int i = 0; i < n; ++i) {
        cout << ans[i] + 1 << (i + 1 == n ? '\n' : ' ');
    }
    return 0;
}
```
