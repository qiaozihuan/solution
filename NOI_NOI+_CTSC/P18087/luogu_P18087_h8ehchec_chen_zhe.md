该题解使用 ChatGPT 生成，已经通过测试数据评测验证。

# 题意简述

把 $n$ 位游泳者分到 $l$ 条泳道，每人的实际速度取该泳道的最低速度。最大化实际速度的平均值，并给出一种最优分配。

# 思路

把人的速度从小到大排成 $a_1,\ldots,a_n$。先证明只需考虑把这个有序序列切成连续的段。给定任意分配方案，取出所有非空泳道的最低速度并去重。每人改用自己能跟上的最高一个最低速度，他原来泳道的最低速度一定在可选范围内，所以实际速度不会变低。每个保留下来的最低速度都有至少一人与它相等，这些人仍会选到该速度。因此每条新泳道的最低速度确实就是分配时所用的值。排序后，选到同一个最低速度的人构成连续段。若此时段数小于 $l$，继续拆分长度至少为 $2$ 的段即可，拆出来的两个子段的最低速度都至少等于原段。因为 $l\le n$，可以一直拆到恰好 $l$ 段。

平均值的分母固定，先求速度总和。设 $f_t(i)$ 为前 $i$ 个人恰分成 $t$ 段时的最大总和，只有 $f_0(0)=0$ 是可达的第零层状态。要计算 $f_t(i)$，只需找到最后一段从哪位游泳者开始。若上一段在 $j$ 结束，末段 $[j+1,i]$ 有 $i-j$ 个人，都以速度 $a_{j+1}$ 游。枚举所有可达的 $j$，就覆盖了最后一段的所有合法位置：

$$
f_t(i)=\max_{t-1\le j<i}\bigl(f_{t-1}(j)+(i-j)a_{j+1}\bigr).
$$

固定层数 $t$，同一个分界点 $j$ 对后续各个 $i$ 的贡献是关于 $i$ 的一次函数。对应的直线是 $y=a_{j+1}x+f_{t-1}(j)-ja_{j+1}$，在 $x=i$ 处求最高值，就得到了本次转移的答案。按 $i$ 递增的顺序计算，每次先加入刚刚可以使用的分界点 $j=i-1$。斜率随插入顺序不降，查询位置也递增，因此可以用双端队列维护这些直线的上凸壳。

插入时，相同斜率只保留截距最大的直线。对于队尾斜率严格递增的三条直线 $A,B,C$，设 $A,B$ 和 $B,C$ 的交点横坐标分别是 $x_{AB}$、$x_{BC}$。若 $x_{AB}\ge x_{BC}$，在 $x<x_{AB}$ 时 $A$ 高过 $B$，在其余位置 $C$ 至少与 $B$ 一样高，所以可以删掉 $B$。反复处理到相邻交点严格递增，就维护好了上凸壳。实现用交叉相乘比较交点。在一次查询中，如果第二条直线已经达到第一条的高度，之后较大的斜率保证它一直至少同样高，可以从队首删去第一条。一直删到队首胜过下一条时，后面的交点都更靠右，后面的直线也不会更高。

记录每次取得最优值的直线所对应的 $j$。从 $(l,n)$ 开始倒推，每次把 $[j+1,i]$ 分给当前泳道，再回到上一层的第 $j$ 个位置。把泳道编号按原输入顺序输出，并将 $f_l(n)$ 除以 $n$ 得到平均速度。转移全过程用整数，绝对值最大的交点比较乘积也至多是 $O(n(\max_i a_i)^2)$ 量级，本题可用 64 位整数保存，最后做除法时才转为浮点数。

# 复杂度分析

排序用时 $O(n\log n)$。每层有 $O(n)$ 条直线，每条只入队一次，至多被删除一次，所以总时间复杂度为 $O(n\log n+ln)$。DP 数值只需保存相邻两层，重建方案需要记录所有选择，空间复杂度为 $O(ln)$。

# 参考代码

```cpp
#include <bits/stdc++.h>
using namespace std;

struct Line {
    long long m, b;
    int j;

    long long value(int x) const {
        return m * x + b;
    }
};

// 三条线的斜率严格递增。若相邻交点次序颠倒，中间线可以删除。
bool redundant(const Line &a, const Line &b, const Line &c) {
    return (a.b - b.b) * (c.m - b.m) >= (b.b - c.b) * (b.m - a.m);
}

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n, l;
    cin >> n >> l;
    vector<pair<int, int>> swimmer(n + 1);
    for (int i = 1; i <= n; ++i) {
        cin >> swimmer[i].first;
        swimmer[i].second = i;
    }
    sort(swimmer.begin() + 1, swimmer.end());

    vector<long long> prev(n + 1, -1), cur(n + 1, -1);
    vector<vector<int>> from(l + 1, vector<int>(n + 1));
    prev[0] = 0;
    for (int t = 1; t <= l; ++t) {
        fill(cur.begin(), cur.end(), -1);
        deque<Line> hull;
        for (int i = t; i <= n; ++i) {
            int j = i - 1;
            if (prev[j] >= 0) {
                long long m = swimmer[i].first;
                Line line{m, prev[j] - m * j, j};
                if (!hull.empty() && hull.back().m == m && hull.back().b < line.b) {
                    hull.pop_back();
                }
                if (hull.empty() || hull.back().m != m) {
                    while (hull.size() >= 2 &&
                           redundant(hull[hull.size() - 2], hull.back(), line)) {
                        hull.pop_back();
                    }
                    hull.push_back(line);
                }
            }
            while (hull.size() >= 2 && hull[0].value(i) <= hull[1].value(i)) {
                hull.pop_front();
            }
            cur[i] = hull.front().value(i);
            from[t][i] = hull.front().j;
        }
        prev.swap(cur);
    }

    vector<int> ans(n + 1);
    int i = n;
    for (int t = l; t > 0; --t) {
        int j = from[t][i];
        while (i > j) {
            ans[swimmer[i].second] = t;
            --i;
        }
    }

    cout << fixed << setprecision(12) << static_cast<long double>(prev[n]) / n << '\n';
    for (int p = 1; p <= n; ++p) {
        cout << ans[p] << (p == n ? '\n' : ' ');
    }
    return 0;
}
```
