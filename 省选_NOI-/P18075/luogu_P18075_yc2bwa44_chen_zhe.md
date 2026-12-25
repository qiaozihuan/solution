该题解使用 ChatGPT 生成，已经通过测试数据评测验证。

# 题意简述

三棵树的树干在同一竖直平面内，横坐标分别为 $0,d,2d$。对树 $t$，每个候选位置给出一块三角板的底边高度 $y$。底边全长为 $2s_t$，中点在树干上，板高为 $s_t$。选出一组内部两两不相交的板，求最大总面积。

# 思路

按底边从低到高把板装上去。遇到一块新板时，之前选过的板都在它的底边以下起步。对同一棵树而言，旧板尺寸相同，底边最高的一块也有最高的顶点。在新板内部所处的任意高度，若某块旧板仍有内部，那么这块最高的旧板也有内部，且水平截面包含前者。于是，新板和这棵树上的任何旧板发生重叠，当且仅当它和最高的旧板重叠。

判断重叠时，考察高度为 $z$ 的水平截面。底边在 $y$、尺寸为 $s$ 的板，在 $y<z<y+s$ 时截出的区间半长为 $y+s-z$，区间中心在树干上。若两块板在同一棵树，新板的底边达到旧板的顶点，两块板就能同时选。若分属不同树，设旧板底边为 $u$、尺寸为 $s$，新板底边为 $v\ge u$、尺寸为 $h$，两根树干相距 $g$。在高度 $v$ 处，将旧板半长表达式与新板的半长相加，得到 $u+s-v+h$。若这个量大于 $g$，由 $h\le d\le g$ 可知旧板顶点在 $v$ 之上，因此略高于 $v$ 时两个水平区间仍有内部交集。若这个量不超过 $g$，两个半长都随截面升高而缩短，任何公共截面都不会出现内部交集。代码用这个严格不等式判断异树冲突。

将每棵树的候选位置各自排序，用下标 $0$ 表示尚未装板。记 $f(i,j,k)$ 为三棵树当前最高的板分别为第 $i,j,k$ 块时的最大面积。约定同高时树干编号小的先装，就能从这三块中唯一确定最后装上去的板。以最后装的是第一棵树的第 $i$ 块为例，先检查它与另外两棵树当前最高的板。有冲突就无法到达这个状态。若没有冲突，上一状态只能是 $(p,j,k)$，其中 $p=0$ 或者第一棵树的第 $p$ 块板的顶端不高于第 $i$ 块的底边。删去最后一块的任意可行方案都满足这些条件，反过来满足条件的可达状态都能装上它。于是，在允许的 $p$ 中取最大的 $f(p,j,k)$，再加上第 $i$ 块板的面积 $s_1^2$。其余两棵树的转移同理。

同树的可选前驱下标构成一个前缀。对每个候选位置二分找出前缀末端，并在每个三维状态维护三个前缀最大值，分别固定两维、只沿剩下一维取最大值。按三维下标递增枚举，先查询转移所需的前缀，再用当前 $f$ 更新三个方向的前缀最大值。前驱只在最后装板的那一维取更小下标，所以总能查到已经计算的值。从空状态 $(0,0,0)$ 出发，遍历时记录所有状态的最大面积。

# 复杂度分析

设第 $t$ 棵树有 $n_t$ 个候选位置。排序和二分共用 $O(\sum_t n_t\log(n_t+1))$ 时间。状态数为 $S=(n_1+1)(n_2+1)(n_3+1)$，每个状态的转移和更新是常数次操作，动态规划的时间和空间复杂度均为 $O(S)$。每块板的面积至多为 $10^{14}$，总面积用 `long long` 存储。

# 参考代码

```cpp
#include <bits/stdc++.h>
using namespace std;

using ll = long long;

struct Tree {
    int n, s;
    vector<int> y, pre;
};

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int d;
    cin >> d;
    Tree a[3];
    for (auto& tr : a) {
        cin >> tr.n >> tr.s;
        tr.y.resize(tr.n + 1);
        tr.y[0] = -1;
        for (int i = 1; i <= tr.n; ++i) cin >> tr.y[i];
        sort(tr.y.begin() + 1, tr.y.end());
        tr.pre.resize(tr.n + 1);
        for (int i = 1; i <= tr.n; ++i) {
            auto it = upper_bound(tr.y.begin() + 1, tr.y.begin() + i,
                                  tr.y[i] - tr.s);
            tr.pre[i] = int(it - tr.y.begin()) - 1;
        }
    }

    int step[3] = {(a[1].n + 1) * (a[2].n + 1), a[2].n + 1, 1};
    vector<array<ll, 3>> pref((a[0].n + 1) * step[0]);
    ll ans = 0;
    for (int i = 0; i <= a[0].n; ++i) {
        for (int j = 0; j <= a[1].n; ++j) {
            for (int k = 0; k <= a[2].n; ++k) {
                int id = i * step[0] + j * step[1] + k;
                if (id == 0) continue;
                int pos[3] = {i, j, k};
                int last = 0;
                for (int t = 1; t < 3; ++t) {
                    if (a[t].y[pos[t]] >= a[last].y[pos[last]]) last = t;
                }

                int y = a[last].y[pos[last]];
                bool ok = true;
                for (int t = 0; t < 3; ++t) {
                    if (t == last || pos[t] == 0) continue;
                    // 在新板底边处比较两块板截线的半长之和。
                    if (a[t].y[pos[t]] + a[t].s - y + a[last].s > abs(t - last) * d) {
                        ok = false;
                        break;
                    }
                }
                ll f = -1;
                if (ok) {
                    int p = a[last].pre[pos[last]];
                    int prev = id - (pos[last] - p) * step[last];
                    ll best = pref[prev][last];
                    if (best >= 0) f = best + 1LL * a[last].s * a[last].s;
                }

                // 固定另外两维，只沿当前维累积状态的最大值。
                for (int t = 0; t < 3; ++t) {
                    pref[id][t] = f;
                    if (pos[t] != 0) pref[id][t] = max(f, pref[id - step[t]][t]);
                }
                ans = max(ans, f);
            }
        }
    }

    cout << ans << '\n';
    return 0;
}
```
