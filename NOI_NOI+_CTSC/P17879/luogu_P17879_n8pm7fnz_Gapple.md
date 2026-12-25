显然要考虑序列 $a$ 是好序列的充要条件。

我们先考虑一些显然的结论，比如：如果存在 $i$ 使得 $\max \limits_{j < i} (a_j) \le a_i \le \min \limits_{j > i} (a_j)$，那么任意极长不降子序列都要经过 $i$，那 $a$ 一定不是好序列。

反过来，那是不是只要不存在这样的 $i$，$a$ 就一定是好序列呢？发现这是对的，只需要选择前缀最大值和后缀最小值即可。

所以充要条件就是对于任意的 $i$，$\max \limits_{j < i} (a_j) > a_i$ 或 $a_i > \min \limits_{j > i} (a_j)$。

---

现在考虑哪些下标必选。

发现把 $b_i \ge 0$ 且 $\max \limits_{j < i, b_j \ge 0} (a_j) > a_i$ 或 $a_i > \min \limits_{j > i, b_j \ge 0} (a_j)$ 的所有 $i$ 都选上，一定是不劣的。

接着考虑 $b_i < 0$ 的下标。发现如果你新增一个 $i$，那么它左边 $> a_i$ 的下标与右边 $< a_i$ 的下标都可以选中。而又注意到，这些元素都选完后，剩下的 $b_i \ge 0$ 的 $a_i$ 组成一个不降子序列。也就是说，新增一个 $i$ 带来的可选元素是一个区间。

现在的问题就转化成：有多个区间，每个区间有代价，现在要选一些区间，使得这些区间的并的 $b_i$ 之和减去总代价最大。这个 DP 一下就好了。

$O(n \log n)$。

:::info[Code]
```cpp
#include <algorithm>
#include <iostream>
#include <tuple>
#include <utility>
#include <vector>

using namespace std;
using i64 = long long;

constexpr int INF32 = 0x3f3f3f3f;
constexpr i64 INF64 = 0x3f3f3f3f3f3f3f3f;

struct PrefBIT {
    int len;
    vector<i64> tree;

    PrefBIT(int n)
        : len(n)
        , tree(n + 1, -INF64)
    {
    }

    void update(int idx, i64 val)
    {
        for (++idx; idx <= len; idx += idx & -idx)
            tree[idx] = max(tree[idx], val);
    }

    i64 query(int hi)
    {
        i64 res = -INF64;
        for (++hi; hi > 0; hi -= hi & -hi)
            res = max(res, tree[hi]);
        return res;
    }
};

struct SuffBIT {
    int len;
    vector<i64> tree;

    SuffBIT(int n)
        : len(n)
        , tree(n + 1, -INF64)
    {
    }

    void update(int idx, i64 val)
    {
        for (++idx; idx > 0; idx -= idx & -idx)
            tree[idx] = max(tree[idx], val);
    }

    i64 query(int hi)
    {
        i64 res = -INF64;
        for (++hi; hi <= len; hi += hi & -hi)
            res = max(res, tree[hi]);
        return res;
    }
};

struct Solution {
    void main()
    {
        int n;
        cin >> n;

        vector<int> a(n);
        for (int& x : a)
            cin >> x;

        vector<int> b(n);
        for (int& x : b)
            cin >> x;

        vector pre_mx(n, -INF32);
        for (int i = 0; i < n; ++i)
            pre_mx[i] = max(i > 0 ? pre_mx[i - 1] : -INF32, b[i] >= 0 ? a[i] : -INF32);

        vector suf_mn(n, INF32);
        for (int i = n - 1; i >= 0; --i)
            suf_mn[i] = min(i + 1 < n ? suf_mn[i + 1] : INF32, b[i] >= 0 ? a[i] : INF32);

        i64 ans1 = 0;
        vector<i64> sum(n);
        vector<pair<int, int>> rem;
        for (int i = 0; i < n; ++i) {
            if (b[i] < 0)
                continue;

            if (pre_mx[i] > a[i] || suf_mn[i] < a[i])
                ans1 += b[i];
            else {
                rem.emplace_back(a[i], i);
                sum[i] = b[i];
            }
        }

        for (int i = 1; i < n; ++i)
            sum[i] += sum[i - 1];

        auto get_sum = [&](int l, int r) { return sum[r] - (l > 0 ? sum[l - 1] : 0); };

        vector<tuple<int, int, int>> segs;
        for (int i = 0; i < n; ++i) {
            if (b[i] >= 0)
                continue;

            int l = i, r = i;

            auto itr = ranges::lower_bound(rem, make_pair(a[i], -1));
            if (itr != rem.begin() && (--itr)->second >= i)
                r = itr->second;

            itr = lower_bound(itr, rem.end(), make_pair(a[i] + 1, -1));
            if (itr != rem.end() && itr->second <= i)
                l = itr->second;

            segs.emplace_back(l, r, -b[i]);
        }
        ranges::sort(segs, { }, [](const auto& seg) { return make_pair(get<1>(seg), get<0>(seg)); });

        i64 ans2 = 0;
        PrefBIT f(n);
        SuffBIT g(n);
        for (auto [lo, hi, cost] : segs) {
            i64 val = max({ get_sum(lo, hi), lo > 0 ? f.query(lo - 1) + sum[hi] - sum[lo - 1] : -INF64, g.query(lo) + sum[hi] }) - cost;
            ans2 = max(ans2, val);
            f.update(hi, val);
            g.update(hi, val - sum[hi]);
        }

        cout << ans1 + ans2 << '\n';
    }
};

int main()
{
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    cout.tie(nullptr);

    int c, t;
    cin >> c >> t;

    while (t-- > 0)
        Solution().main();

    return 0;
}
```
:::
