## 题意简述
给定一个序列 $a$，求将该序列划分成若干个子段后，所有子段贡献和的最小值。
## 前置知识
李超线段树优化动态规划
## 解题思路
我个人认为这道题还是有一定思维难度的。

首先我们可以设 $dp_i$ 表示考虑序列前 $i$ 个数的最小贡献和。转移时可分为两种情况讨论：对于第 $i$ 个元素属于其中一个已划分的子段，$dp_i\gets min_{j=0}^{i-1}(dp_j+(min_{k=j+1}^{i}a_k)\times (max_{k=j+1}^{i}a_k))$；对于 $i$ 不属于当前任何一个已划分的子段，$dp_{i}\gets  dp_{i - 1}$。

但是这个 DP 的时间复杂度显然是 $O(N^2)$ 的，无法通过本题。于是我们可以想到，对于第一种情况的转移，我们可以钦定 $a_i$ 为当前子段中的一个最大值或最小值，状态转移方程就改为了 $dp_i\gets min_{j=0}^{i-1}(dp_{j}+a_{i}\cdot a_{j+1})$。然后这个状态转移方程看上去就比较友好了。我们可以考虑设 $x=a_i$，$k=a_{j+1}$，$dp_j=b$，状态转移方程就转为了 $dp_i\gets min_{j=0}^{i-1}(k\cdot x+b)$ 的形式。这显然就可以斜率优化了，但我还是选择用李超线段树优化。在每次转移时查询当前最优决策点，再更新李超线段树信息即可。

但是这么做真的是对的吗？对于序列中有正数也有负数的情况，我们每次按照这个转移，$a_i$ 和 $a_{j+1}$ 一定是子段 $j+1$ 到 $i$ 的元素中的两个极值，并且一个是正数一个是负数，否则的话这个子段一定会在后面转移时继续扩大到包含至少一个正数和一个负数，这样转移出来的答案显然是最优的；但对于序列中没有正数或没有负数的情况，这样求出的答案可能永远为 $0$，因为我们这样转移时只考虑了答案不大于零的情况，这就导致我们可能没有划分出任何子段，但是题目要求至少是要将序列 $a$ 划分为一个子段的。本蒟蒻一开始一直没注意这个细节，导致一直答案错误。那么我们该怎么处理这种情况呢？对于这种情况，我们显然可以想到一个贪心策略：直接将整个序列划分为唯一的一个子段，答案便为整个序列的最大值与最小值相乘。证明：无论怎么划分子段，该序列的最大值一定要乘上序列中的另外一个值，而又由于序列中的数正负性相同或者还有零，所以最大值只有乘上最小值才能使贡献和最小，所以应将最大的元素与最小的元素划分在同一子段内，并且为了不让其他元素产生贡献，应直接将所有元素划分在同一子段中。
## 代码实现
```cpp
#include <bits/stdc++.h>
using namespace std;
constexpr int N = 1e6 + 5, M = 1e6;
int n, idx;
long long a[N], dp[N];
struct line {
    long long k, b;
    long long calc(int x) {
        return k * x + b;
    }
} p[N];
void add_line(long long k, long long b) { // 添加直线
    p[++idx] = {k, b};
}
struct Segment_Tree { // 李超线段树
    int tag[M << 3 | 3]; // 由于 a[i] 取值范围是 -M ~ M，所以应开八倍空间
    void update(int u, int l, int r, int k) {
        if (!tag[u]) {
            tag[u] = k;
            return;
        }
        int mid = l + r >> 1;
        if (p[k].calc(mid) < p[tag[u]].calc(mid))
            swap(k, tag[u]);
        if (p[k].calc(l) < p[tag[u]].calc(l))
            update(u << 1, l, mid, k);
        else if (p[k].calc(r) < p[tag[u]].calc(r))
            update(u << 1 | 1, mid + 1, r, k);
    }
    long long query(int u, int l, int r, int x) {
        if (!tag[u]) return 1e18;
        long long val = p[tag[u]].calc(x);
        if (l == r) return val;
        int mid = l + r >> 1;
        if (x <= mid) return min(val, query(u << 1, l, mid, x));
        return min(val, query(u << 1 | 1, mid + 1, r, x));
    }
} tr;
int main() { // 李超线段树优化 DP
    ios::sync_with_stdio(false);
    cin.tie(nullptr), cout.tie(nullptr);
    cin >> n;
    long long ma = -M, mi = M;
    for (int i = 1; i <= n; ++i)
        cin >> a[i], ma = max(ma, a[i]), mi = min(mi, a[i]);
    if (ma <= 0 || mi >= 0) // 对于序列 a 正负性相同时的特判
        return cout << ma * mi, 0;
    add_line(a[1], dp[0] = 0), tr.update(1, -M, M, idx);
    for (int i = 1; i <= n; ++i) {
        dp[i] = min(dp[i - 1], tr.query(1, -M, M, a[i]));
        add_line(a[i + 1], dp[i]), tr.update(1, -M, M, idx);
    }
    cout << dp[n];
    return 0;
}
/*
设 dp[i] 表示考虑序列 a 中前 i 个数的最小贡献和
1. i 属于当前其中一个划分后的子段 dp[i] <- min(dp[j] + a[j + 1] · a[i])（0 <= j < i）
2. i 不属于当前任何一个划分后的子段 dp[i] <- dp[i - 1]
*/
```
