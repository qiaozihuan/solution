该题解使用 ChatGPT 生成，已经通过测试数据评测验证。

# 题意简述

将 $2n$ 名新兵分成 $n$ 对，每对一人持盾、一人持矛。新兵 $i$ 持盾时提供防御 $d_i$，持矛时提供攻击 $a_i$。若一对来自同一座城市 $c$，额外获得 $c$ 点收益。求所有配对的最大总收益。

# 思路

只要先定下谁持盾、谁持矛，技能收益就已经固定，搭档只影响同城加成。一个有 $s$ 人的城市中，若 $j$ 人持盾，就能先在本城配出 $\min(j,s-j)$ 对，达到该城能得到的配对数上限。本城配完后只会余下一种角色。全局剩余的持盾者和持矛者一样多，直接两两配对即可，同城上限也就能同时达到。接下来只需决定每城的持盾人数和对应人选。

先把全员攻击值 $\sum_i a_i$ 计为基础收益。让新兵 $i$ 改持盾，技能收益会改变 $d_i-a_i$。同城加成只看这一城有多少人持盾，所以把城内新兵的技能差从大到小排序为 $w_1,\ldots,w_s$ 后，只考虑让一个前缀持盾。第 $j$ 项带来的增量可以拆成技能差 $w_j$，以及因多一名持盾者而变化的同城配对加成，总计为 $w_j+c\bigl(\min(j,s-j)-\min(j-1,s-j+1)\bigr)$。

同一座城越往后选，技能差越小或不变。同城配对数的增量也单调不增：一开始每多一名持盾者会多一对，持盾人数超过一半后，每多一名反而少一对。如果城市人数为奇数，中间有一步配对数不变。因此各城市的总收益增量分别构成单调不增的序列。

把所有增量汇总，取最大的 $n$ 项。任意合法分配都选择了某 $n$ 项，因而至多达到这个和。选取时若相同的增量跨过了分界线，可以在每个城市内优先选更靠前的相同项。这样每个城市选到的恰好是一个前缀，收益也没有变化，上界确实可达。即使部分增量为负，总人数的要求仍是选足 $n$ 项。代码先按城市分组、组内按差值排序，算出增量再整体排序，每对收益最多为 $3\cdot 10^6$，总收益用 `long long` 保存。

# 复杂度分析

两次排序各处理 $2n$ 项，时间复杂度为 $O(n\log n)$，空间复杂度为 $O(n)$。

# 参考代码

```cpp
#include <bits/stdc++.h>
using namespace std;

struct Recruit {
    int city, diff;
};

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<Recruit> a(2 * n);
    long long ans = 0;
    for (auto& recruit : a) {
        int d, attack;
        cin >> d >> attack >> recruit.city;
        recruit.diff = d - attack;
        ans += attack;
    }
    sort(a.begin(), a.end(), [](const Recruit& x, const Recruit& y) {
        if (x.city != y.city) {
            return x.city < y.city;
        }
        return x.diff > y.diff;
    });

    vector<int> gain;
    gain.reserve(2 * n);
    for (int l = 0, r; l < 2 * n; l = r) {
        r = l + 1;
        while (r < 2 * n && a[r].city == a[l].city) {
            ++r;
        }
        int s = r - l, c = a[l].city;
        for (int j = 1; j <= s; ++j) {
            int extra = min(j, s - j) - min(j - 1, s - j + 1);
            gain.push_back(a[l + j - 1].diff + c * extra);
        }
    }

    sort(gain.begin(), gain.end(), greater<int>());
    for (int i = 0; i < n; ++i) {
        ans += gain[i];
    }
    cout << ans << '\n';
    return 0;
}
```
