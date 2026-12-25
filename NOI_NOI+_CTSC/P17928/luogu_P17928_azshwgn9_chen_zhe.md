该题解使用 ChatGPT 生成，已经通过测试数据评测验证

# 题意简述

有若干块整数边长的矩形巧克力，每条边长至多为 $6$。一刀沿网格线把一块拆成两块。求最少切几刀，能给两个人各分到至少 $t$ 个单位方块，且两份巧克力的形状多重集相同。旋转后的形状相同，余下的巧克力可以不分。

# 思路

把一块巧克力的短边写在前面，就能用 $K=21$ 种形状描述所有巧克力。给定某一时刻的形状数量，分法也随之确定了上限。每种形状尽量两两配对，每对分给两个人各一块。如果数量为奇数，就剩下一块。设当前保留的面积为 $S$，这些未配对余块的面积和为 $W$，那么两人合计最多能拿到 $S-W$ 的面积。达到 $2t$ 时，当前切割次数已经可行。

决定下一刀时，可以先处理大块。每次切割只会产生严格更小的矩形，因此把所有切割按父块面积从大到小排列，切到某块时它一定已经产生。同一形状的几刀都从同一库存取块，产生的小块也不会用于该形状的切割，所以这几刀可以交换顺序。给切法编号后，只须枚举编号不下降的序列，就覆盖了任意形状上可能出现的各种切法及其重复次数。

搜索中可以继续切一块当前形状，也可以结束该形状的处理。切割时，父块减少一块、两个子块各增加一块。每次改变一块都会翻转相应数量的奇偶性，代码据此更新 $W$。结束该形状的处理后，再切更小的块已经无法改变它的数量。这时保留所有配对，若有最后一块无法配对，就把它的面积从 $S$、$W$ 同时扣除。这样既保留了已确定能分出去的巧克力，也能在 $S<2t$ 时立即放弃这条分支。

初始上界可以取 $K-1$ 刀。考虑从大到小处理所有非单位形状，每遇到奇数块就任意切开一块。每种形状至多切一次，切完后只有 $1\times1$ 的单位块可能有一个余块。总面积至少为偶数 $2t$，因此至多舍去一个单位方块仍能分够。搜索时，若当前形状的面积是 $a$，余下每刀涉及的父块与两个子块面积之和至多为 $2a$，本刀也就至多把可分面积增加 $2a$。用这个上限估算至少还需要几刀，若连这个估计都无法改进当前答案，就可以剪枝。

# 复杂度分析

设最大边长为 $D=6$，形状数为 $K$，一种形状去重后的最多切法数为 $L$。搜索树的每个节点至多有 $L+1$ 个分支，沿一条分支最多切 $K-1$ 刀、切换 $K-1$ 次形状，故搜索时间上界为 $O((L+1)^{2K-2})$。本题 $K=21$、$L\le5$，实际搜索还受到当前答案、配对面积和库存数量限制。预处理切法以及读入的时间为 $O(KD\log D+n)$，空间复杂度为 $O(KD)$，包含切法表与递归栈。

# 参考代码

按形状分层搜索参考了官方题包中的 `ab.c`。[NCPC 2021 官方归档](https://nordic.icpc.io/ncpc2021/)

```cpp
#include <algorithm>
#include <iostream>
#include <string>
#include <tuple>
#include <utility>
#include <vector>
using namespace std;

constexpr int D = 6;
constexpr int K = D * (D + 1) / 2;
int id[D + 1][D + 1], area[K], cnt[K];
vector<pair<int, int>> splits[K];
int target, ans;

// delta 为 +1 时加入一块，-1 时取走一块，返回奇数余块面积的改变量。
int change(int x, int delta) {
    int diff = (cnt[x] & 1) ? -area[x] : area[x];
    cnt[x] += delta;
    return diff;
}

// lo 保证同类切法的编号不下降。sum 扣掉已经确认不能配对的余块。
void dfs(int x, int lo, int used, int sum, int waste) {
    if (sum < target || used >= ans) {
        return;
    }
    if (sum - waste >= target) {
        ans = used;
        return;
    }
    if (x == 0 || used + 1 >= ans) {
        return;
    }
    // 一刀至多令奇数余块面积减少父块面积的两倍。
    int need = target - (sum - waste);
    int gain = 2 * area[x];
    if (used + (need + gain - 1) / gain >= ans) {
        return;
    }

    if (cnt[x] > 0) {
        for (int i = lo; i < static_cast<int>(splits[x].size()); ++i) {
            auto [a, b] = splits[x][i];
            int nextWaste = waste + change(x, -1);
            nextWaste += change(a, 1);
            nextWaste += change(b, 1);
            dfs(x, i, used + 1, sum, nextWaste);
            change(b, -1);
            change(a, -1);
            change(x, 1);
        }
    }
    int lost = (cnt[x] & 1) ? area[x] : 0;
    dfs(x - 1, 0, used, sum - lost, waste - lost);
}

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    vector<tuple<int, int, int>> shape;
    for (int a = 1; a <= D; ++a) {
        for (int b = a; b <= D; ++b) {
            shape.emplace_back(a * b, a, b);
        }
    }
    sort(shape.begin(), shape.end());
    for (int i = 0; i < K; ++i) {
        auto [s, a, b] = shape[i];
        id[a][b] = id[b][a] = i;
        area[i] = s;
    }
    for (int i = 0; i < K; ++i) {
        auto [s, a, b] = shape[i];
        auto add = [&](int x, int y) {
            splits[i].emplace_back(min(x, y), max(x, y));
        };
        for (int k = 1; 2 * k <= a; ++k) {
            add(id[k][b], id[a - k][b]);
        }
        for (int k = 1; 2 * k <= b; ++k) {
            add(id[a][k], id[a][b - k]);
        }
        auto &v = splits[i];
        sort(v.begin(), v.end());
        v.erase(unique(v.begin(), v.end()), v.end());
    }

    int n, t, sum = 0, waste = 0;
    cin >> n >> t;
    target = 2 * t;
    for (int i = 0; i < n; ++i) {
        string bar;
        cin >> bar;
        int x = id[bar[0] - '0'][bar[2] - '0'];
        sum += area[x];
        waste += change(x, 1);
    }
    // 由大到小各切一块奇数余块，可在 K-1 刀以内得到足够的配对面积。
    ans = K - 1;
    dfs(K - 1, 0, 0, sum, waste);
    cout << ans << '\n';
}
```
