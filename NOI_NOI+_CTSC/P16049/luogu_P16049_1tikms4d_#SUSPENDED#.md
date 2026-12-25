# T4 题解

## 题目分析

设复活次数为 $$ R $$，那么最后一条命之前有 $$ R $$ 条命只能用来思考，最后一条命可以思考也可以做任务。对于一个任务 $$ (t, d) $$，如果在最后一条命前已经思考了若干次，那么最后一条命需要的时间会减少。因为 $$ d \geq 1 $$，所以在最后一条命中，只要任务还没完成，“先思考一次再做”一定不比直接做差。所以若没有提前思考，第 $$ i $$ 个任务在最后一条命中的耗时均为：

$$
t_i - d_i + 1
$$

记：

$$
base = \sum (t_i - d_i + 1)
$$

问题变成：提前思考若干次，最多能让最后一条命减少多少时间。

## 暴力思路

小数据下，可以枚举每一条命、每一天选择思考哪个任务，然后检查最后一条命是否能完成所有任务。但状态需要记录每个任务已经被思考了多少次，复杂度很高，不能通过大数据。我们需要把“思考某个任务一次”转化成一个收益。

## 单个任务的收益

设：

$$
q = \left\lceil \frac{t}{d} \right\rceil
$$

表示把该任务思考到耗时为 $$ 0 $$ 至少需要多少次。

再设：

$$
r = t - (q - 1)d
$$

其中 $$ 1 \leq r \leq d $$。

对于这个任务，提前思考带来的收益序列为：

- 若 $$ q = 1 $$，收益为：$$ 1 $$；
- 若 $$ q \geq 2 $$，收益为：

$$
\underbrace{d, d, \ldots, d}_{q-2 \text{个}}, r, 1
$$

例如 $$ t = 17, d = 5 $$：

$$
q = 4, r = 2
$$

收益序列为：

$$
5, 5, 2, 1
$$

## 二分答案

固定复活次数 $$ R_0 $$：

- 前面 $$ R $$ 条命中，每个任务最多被提前思考 $$ R $$ 次；
- 总共最多思考 $$ Rc $$ 次。

所以我们只需要从所有任务的前 $$ R $$ 个收益里，选最多 $$ Rc $$ 个最大的收益。

如果最大收益和为 $$ gain $$，并且：

$$
base - gain \leq c
$$

则 $$ R $$ 次复活可行。

可行性显然单调，所以二分最小的 $$ R_0 $$。

## 实现技巧

每个任务最多拆成三类收益：

1. $$ d $$，出现 $$ q - 2 $$ 次；
2. $$ r $$，出现 $$ 1 $$ 次，需要 $$ R \geq q - 1 $$ 才能取到；
3. $$ 1 $$，出现 $$ 1 $$ 次，需要 $$ R \geq q $$ 才能取到。

把所有收益段按收益值从大到小排序一次。

每次 $$ check(R) $$ 时，从大到小扫描，能取多少就取多少，直到取满 $$ Rc $$ 个或者收益不够。

## 复杂度

每个任务产生不超过 $$ 3 $$ 个收益段。

排序复杂度：

$$
O(n \log n)
$$

每次二分判断复杂度：

$$
O(n)
$$

总复杂度：

$$
O(n \log n + n \log A)
$$

其中 $$ A = \sum q_i $$。

::::success[AC代码]

```cpp line-numbers
#include <bits/stdc++.h>
using namespace std;

typedef long long ll;
typedef __int128 i128;

struct Item {
    ll val;      // 收益值
    ll cnt;      // type = 0 时，表示这个收益最多出现多少次
    ll need;     // type = 1 时，表示 R 至少是多少才能取到
    int type;    // 0：一段重复收益；1：单个条件收益
};

vector<Item> a;
ll c;
i128 base_time;

bool cmp(Item x, Item y) {
    return x.val > y.val;
}

bool check(ll R) {
    i128 need = base_time - c;
    if (need <= 0) return true;

    i128 rest = (i128)R * c;
    i128 gain = 0;

    for (int i = 0; i < (int)a.size(); i++) {
        if (rest == 0) break;

        i128 num = 0;
        if (a[i].type == 0) {
            // 这种收益最多出现 cnt 次，但每个任务最多提前思考 R 次
            num = min((i128)R, (i128)a[i].cnt);
        } else {
            // 单个收益，只有 R 足够大时才能取到
            if (R >= a[i].need) num = 1;
        }

        if (num == 0) continue;

        i128 take = min(rest, num);
        gain += take * a[i].val;
        rest -= take;

        if (gain >= need) return true;
    }

    return gain >= need;
}

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int T;
    cin >> T;

    while (T--) {
        int n;
        cin >> n >> c;

        a.clear();
        base_time = 0;
        ll high = 0;

        for (int i = 1; i <= n; i++) {
            ll t, d;
            cin >> t >> d;

            ll q = (t + d - 1) / d;
            ll r = t - (q - 1) * d;

            base_time += (i128)t - d + 1;
            high += q;

            // 前 q-2 次收益都是 d
            if (q >= 3) {
                Item now;
                now.val = d;
                now.cnt = q - 2;
                now.need = 0;
                now.type = 0;
                a.push_back(now);
            }

            // 第 q-1 次收益是 r
            if (q >= 2) {
                Item now;
                now.val = r;
                now.cnt = 1;
                now.need = q - 1;
                now.type = 1;
                a.push_back(now);
            }

            // 第 q 次收益是 1
            Item now;
            now.val = 1;
            now.cnt = 1;
            now.need = q;
            now.type = 1;
            a.push_back(now);
        }

        sort(a.begin(), a.end(), cmp);

        ll l = 0, r = high;
        while (l < r) {
            ll mid = (l + r) / 2;
            if (check(mid)) r = mid;
            else l = mid + 1;
        }

        cout << l << '\n';
    }

    return 0;
}
