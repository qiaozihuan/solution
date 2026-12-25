# P17190 [ICPC 2017 Hong Kong R] Triangle 题解

## 题目大意
平面上有 $N$ 个白点和 $N$ 个黑点。任意两点之间有一条有向边，方向规则如下：
- 同色点之间的有向边方向可以自由选择（每条边独立选择）；
- 异色点之间，若白点到黑点的曼哈顿距离大于 $D$，则边从白点指向黑点，否则从黑点指向白点。

一个“美丽三角形”定义为由三个点组成的点组，满足：
- 其中至少有一个黑点和一个白点；
- 三条有向边构成一个环（$p \to q \to r \to p$）。

求在所有同色边方向选择下，美丽三角形数量的最小值和最大值。

## 问题转化
对于任意三点组，若由两个黑点和一个白点组成（或两个白点和一个黑点），两条异色边的方向是固定的。  
设两个黑点为 $i, j$，白点为 $w$。若两条异色边方向相同（例如都指向 $w$，或都从 $w$ 指出），则无论黑边 $i \to j$ 或 $j \to i$ 如何选择，都无法形成环。  
只有当两条异色边方向相反时，黑边唯一的方向才能补成环，即要求黑边从其中一个点指向另一个点。  
因此，每个这样的三点组对最终答案的“要求”只与一条同色边的方向有关。

## 核心观察
对于固定的一对黑点 $(i, j)$，考虑所有白点 $w$：
- 若 $\operatorname{dist}(w,i) > D$ 且 $\operatorname{dist}(w,j) \le D$，则要形成环，黑边必须为 $i \to j$，贡献 $1$；
- 若 $\operatorname{dist}(w,j) > D$ 且 $\operatorname{dist}(w,i) \le D$，则黑边必须为 $j \to i$，贡献 $1$；
- 否则对黑边方向无要求。

所以，对于黑点对 $(i, j)$，设：
- $A(i, j) = \#\{ w \in W \mid \operatorname{dist}(w,i)>D \text{ 且 } \operatorname{dist}(w,j)\le D \}$；
- $B(i, j) = \#\{ w \in W \mid \operatorname{dist}(w,j)>D \text{ 且 } \operatorname{dist}(w,i)\le D \}$。

若选择黑边方向 $i \to j$，则该点对产生的三角形数为 $A(i,j)$；选择 $j \to i$ 则为 $B(i,j)$。  
因为黑边方向可以独立选择，所以该点对的最小贡献为 $\min(A,B)$，最大贡献为 $\max(A,B)$。  
类似地，对每一对白点也可以定义 $A', B'$（由黑点决定），贡献同理。

总答案 $=$ 所有黑点对贡献之和 $+$ 所有白点对贡献之和。

## 高效计算
直接枚举点对并遍历异色点统计，复杂度 $O(N^3)$，不可接受。  
我们需要利用几何性质和排序优化。

设 $S(p)$ 为距离点 $p$（曼哈顿距离）不超过 $D$ 的异色点集合。  
对于黑点对 $(i, j)$：
- $A = |S(i) \setminus S(j)|$，即白点在 $S(i)$ 中但不在 $S(j)$ 中；
- $B = |S(j) \setminus S(i)|$。

设 $a = |S(i)|$，$b = |S(j)|$，$\text{inter} = |S(i) \cap S(j)|$，则：
- $A = a - \text{inter}$；
- $B = b - \text{inter}$。

于是：
- $\min(A, B) = \min(a, b) - \text{inter}$；
- $\max(A, B) = \max(a, b) - \text{inter}$。

因此，对于所有黑点对，需要计算：
- $\sum \min(a, b) - \sum \text{inter}$；
- $\sum \max(a, b) - \sum \text{inter}$。

其中 $\sum \text{inter}$ 是所有黑点对共同覆盖的白点数之和，等价于对每个白点 $w$，若它周围有 $cnt$ 个黑点（曼哈顿距离 $\le D$），则它对 $\text{inter}$ 的贡献为 $\binom{cnt}{2}$。  
同理，对于所有白点对，也需要类似计算，其中涉及的 $\text{inter}'$ 由每个黑点周围的白点数决定。

所以只需：
1. 统计每个白点周围的黑点数（距离 $\le D$），记为 $cW[i]$；
2. 统计每个黑点周围的白点数，记为 $cB[i]$；
3. 对 $cW$ 和 $cB$ 分别排序，计算所有点对的 $\min/\max$ 之和，再减去重叠项。

## 二维数点
曼哈顿距离 $\le D$ 的查询可以通过切比雪夫变换转为矩形查询：
令 $u = x + y$，$v = x - y$，则 $|x_1-x_2| + |y_1-y_2| \le D \iff |u_1-u_2| \le D \text{ 且 } |v_1-v_2| \le D$。  
于是问题变成：给定点集 $S$（异色点），对每个查询点 $Q$，统计 $S$ 中满足 $u \in [u_Q-D, u_Q+D]$ 且 $v \in [v_Q-D, v_Q+D]$ 的点数。  
这是一个经典的二维偏序问题，可以用离线树状数组（按 $u$ 排序，对 $v$ 离散化）在 $O(N \log N)$ 时间内完成。

## 公式汇总
设 $cW$ 为每个白点周围的黑点数，$cB$ 为每个黑点周围的白点数。

对白点对（涉及黑点作为第三点）：
- $\sum \min = \sum_{i<j} \min(cW[i], cW[j])$；
- $\sum \max = \sum_{i<j} \max(cW[i], cW[j])$；
- 重叠项 $= \sum_{\text{黑点 } b} \binom{cnt_b}{2} = \sum_i \binom{cB[i]}{2}$。

对黑点对（涉及白点作为第三点）：
- $\sum \min = \sum_{i<j} \min(cB[i], cB[j])$；
- $\sum \max = \sum_{i<j} \max(cB[i], cB[j])$；
- 重叠项 $= \sum_{\text{白点 } w} \binom{cnt_w}{2} = \sum_i \binom{cW[i]}{2}$。

所以总答案：
- 最小值 $= \left[\sum_{i<j} \min(cW[i], cW[j]) + \sum_{i<j} \min(cB[i], cB[j])\right] - \left[\sum_i \binom{cW[i]}{2} + \sum_i \binom{cB[i]}{2}\right]$；
- 最大值 $= \left[\sum_{i<j} \max(cW[i], cW[j]) + \sum_{i<j} \max(cB[i], cB[j])\right] - \left[\sum_i \binom{cW[i]}{2} + \sum_i \binom{cB[i]}{2}\right]$。

排序后，$\sum_{i<j} \min(a[i], a[j])$ 可对升序排列的数组计算：对每个 $i$，贡献为 $a[i] \cdot (n-1-i)$。  
$\sum_{i<j} \max(a[i], a[j])$ 则为 $a[i] \cdot i$。

## 复杂度
每组数据时间复杂度 $O(N \log N)$，空间 $O(N)$，完美通过 $N \le 10^5$。

## 参考代码（C++）
```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;

struct Point {
    int x, y;
};

// 对 Q 中每个点，统计 S 中曼哈顿距离 <= D 的点数
vector<int> countCover(const vector<Point>& Q, const vector<Point>& S, int D) {
    int n = Q.size(), m = S.size();
    vector<int> ans(n, 0);
    if (m == 0) return ans;

    // 切比雪夫变换
    vector<long long> su(m), sv(m);
    for (int i = 0; i < m; ++i) {
        su[i] = (long long)S[i].x + S[i].y;
        sv[i] = (long long)S[i].x - S[i].y;
    }

    // 离散化 v
    vector<long long> vals = sv;
    sort(vals.begin(), vals.end());
    vals.erase(unique(vals.begin(), vals.end()), vals.end());

    vector<pair<long long, long long>> sp(m);
    for (int i = 0; i < m; ++i) sp[i] = {su[i], sv[i]};
    sort(sp.begin(), sp.end());

    // 事件：查询矩形
    struct Event {
        long long u_lim, v_l, v_r;
        int id, sign;
    };
    vector<Event> events;
    events.reserve(2 * n);
    for (int i = 0; i < n; ++i) {
        long long u = (long long)Q[i].x + Q[i].y;
        long long v = (long long)Q[i].x - Q[i].y;
        long long u1 = u - D, u2 = u + D;
        long long v1 = v - D, v2 = v + D;
        events.push_back({u2, v1, v2, i, 1});
        events.push_back({u1 - 1, v1, v2, i, -1});
    }
    sort(events.begin(), events.end(), [](const Event& a, const Event& b) {
        return a.u_lim < b.u_lim;
    });

    // 树状数组
    int M = vals.size();
    vector<int> bit(M + 1, 0);
    auto add = [&](int idx, int val) {
        for (++idx; idx <= M; idx += idx & -idx) bit[idx] += val;
    };
    auto sumPrefix = [&](int idx) {
        int res = 0;
        for (++idx; idx > 0; idx -= idx & -idx) res += bit[idx];
        return res;
    };
    auto rangeSum = [&](int l, int r) {
        if (l > r) return 0;
        return sumPrefix(r) - (l == 0 ? 0 : sumPrefix(l - 1));
    };

    int p = 0;
    for (const auto& ev : events) {
        while (p < m && sp[p].first <= ev.u_lim) {
            long long v = sp[p].second;
            int idx = lower_bound(vals.begin(), vals.end(), v) - vals.begin();
            add(idx, 1);
            ++p;
        }
        int l = lower_bound(vals.begin(), vals.end(), ev.v_l) - vals.begin();
        int r = upper_bound(vals.begin(), vals.end(), ev.v_r) - vals.begin() - 1;
        ans[ev.id] += ev.sign * rangeSum(l, r);
    }
    return ans;
}

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int N, D;
    while (cin >> N >> D) {
        vector<Point> W(N), B(N);
        for (int i = 0; i < N; ++i) cin >> W[i].x >> W[i].y;
        for (int i = 0; i < N; ++i) cin >> B[i].x >> B[i].y;

        // cW[i] = 白点 i 周围的黑点数，cB[i] = 黑点 i 周围的白点数
        vector<int> cW = countCover(W, B, D);
        vector<int> cB = countCover(B, W, D);

        sort(cW.begin(), cW.end());
        sort(cB.begin(), cB.end());

        // 计算所有点对的 min 和 max 之和
        ll minW = 0, maxW = 0;
        for (int i = 0; i < N; ++i) {
            minW += 1LL * cW[i] * (N - 1 - i); // 作为较小值
            maxW += 1LL * cW[i] * i;           // 作为较大值
        }
        ll minB = 0, maxB = 0;
        for (int i = 0; i < N; ++i) {
            minB += 1LL * cB[i] * (N - 1 - i);
            maxB += 1LL * cB[i] * i;
        }

        // 重叠项：Σ C(cnt,2)
        ll overlap = 0;
        for (int i = 0; i < N; ++i) {
            overlap += 1LL * cW[i] * (cW[i] - 1) / 2;
            overlap += 1LL * cB[i] * (cB[i] - 1) / 2;
        }

        ll ansMin = (minW + minB) - overlap;
        ll ansMax = (maxW + maxB) - overlap;

        cout << ansMin << " " << ansMax << "\n";
    }
    return 0;
}
```
## 声明：此题解使用AI进行排版润色
