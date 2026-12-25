该题解使用 ChatGPT 生成，已经通过测试数据评测验证。

# 题意简述

第 $i$ 张卡的真实年份与猜测年份分别为 $a_i,b_i$。按均匀随机排列依次看卡。如果一张卡的真实年份与猜测年份之间没有已经留下的卡的真实年份，就留下这张卡。只有严格介于两者之间的年份才算在内。求最终留下的卡数的期望，对 $998244353$ 取模。

# 思路

第一张抽到的卡一定能留下。它使一部分卡永久失去机会：只要一张卡的真实年份在它的一边、猜测年份在另一边，就一直会被它挡住。剩下的卡的两个年份都落在同一边，之后的判断只会受这一边的卡影响。于是可以按真实年份排序，留下某张卡后就以它为界，递归处理两侧。

考虑一个由已留下的卡 $l,r$ 夹出的区间。下标 $i$ 满足 $l<i<r$ 且 $a_l<b_i<a_r$ 的卡仍可选。不同卡的真实年份与猜测年份不会相等，所以猜测若落在外面，就一定会被边界卡挡住。将下标 $0$、$n+1$ 分别设为真实年份为 $0$、$10^9+1$ 的虚拟边界。这样，最初所有卡都在区间 $(0,n+1)$ 中可选。

设 $S_{l,r}$ 是当前的可选卡集合，$c_{l,r}=|S_{l,r}|$，$f_{l,r}$ 是区间内最终还能留下的卡数的期望。删去无法留下的卡后，可选卡的相对顺序依然是均匀随机的，首张可选卡 $i$ 必然会留下。固定首张卡 $i$ 后，其余可选卡的相对顺序仍是均匀的。分到两个子区间的卡只需要看各自的相对顺序，所以两边的期望分别为 $f_{l,i}$ 和 $f_{i,r}$。若 $c_{l,r}=0$，答案就是 $0$。否则枚举首张卡并取平均，得到

$$
f_{l,r}=1+\frac{\sum_{i\in S_{l,r}} f_{l,i}+\sum_{i\in S_{l,r}} f_{i,r}}{c_{l,r}}.
$$

对每个状态枚举首张卡会用到 $O(n^3)$ 时间。要加速，先看移动边界时一张卡何时变成可选。令 $L_i$ 为同时满足 $l<i$、$a_l<b_i$ 的最大左端点，令 $R_i$ 为同时满足 $r>i$、$a_r>b_i$ 的最小右端点，二分即可求出。这样，卡 $i$ 恰好在 $l\leq L_i$ 且 $r\geq R_i$ 时可选。将左边界从大到小枚举，右边界从小到大枚举，就可以沿两个方向分别累加两项转移和。

先维护和式中形如 $f_{i,r}$ 的一项。左端点第一次降到 $L_i$ 时，表中下标大于 $L_i$ 的各行均已算完，所需的 $f_{i,r}$ 已知。于是对每个 $r\geq R_i$，把 $f_{i,r}$ 加入这一列的和，同时把该列的可选卡数量加一。之后左端点继续减小，卡 $i$ 一直可选，这两处贡献都保留。每张卡只需要扫描一次可能的右端点。

再看固定 $l$ 的一行。扫到第 $i$ 列并算出 $f_{l,i}$ 时，若 $l\leq L_i$，这一项应当从第 $R_i$ 列开始计入和式。由于 $R_i>i$，可以先把增量登记到第 $R_i$ 列，扫到那里再加入累计和。每个状态都能由两个累计和及可选卡数量求出。分母在 $1$ 到 $n$ 之间，可以预处理逆元。最终输出 $f_{0,n+1}$。

# 复杂度分析

排序和二分查找需要 $O(n\log(n+1))$ 时间。每个区间只计算一次，每张卡仅在开始贡献右侧转移和时做一次 $O(n)$ 的扫描。总时间复杂度为 $O(n^2)$，区间 DP 的空间复杂度为 $O(n^2)$。

# 参考代码

```cpp
#include <algorithm>
#include <iostream>
#include <utility>
#include <vector>
using namespace std;

const int mod = 998244353;

void add(int &a, int b) {
    a += b;
    if (a >= mod) a -= mod;
}

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<pair<int, int>> cards(n);
    for (auto &[a, b] : cards) cin >> a >> b;
    sort(cards.begin(), cards.end());
    vector<int> a(n + 2);
    for (int i = 1; i <= n; ++i) a[i] = cards[i - 1].first;
    a[n + 1] = 1000000001;

    vector<int> L(n + 2), R(n + 2), inv(n + 1);
    vector<vector<int>> start(n + 1);
    for (int i = 1; i <= n; ++i) {
        int b = cards[i - 1].second;
        int lo = lower_bound(a.begin(), a.end(), b) - a.begin();
        int hi = upper_bound(a.begin(), a.end(), b) - a.begin();
        L[i] = min(i, lo) - 1;
        R[i] = max(i + 1, hi);
        start[L[i]].push_back(i);
    }
    inv[1] = 1;
    for (int i = 2; i <= n; ++i) {
        inv[i] = mod - 1LL * (mod / i) * inv[mod % i] % mod;
    }

    vector<vector<int>> f(n + 2, vector<int>(n + 2));
    vector<int> right(n + 2), cnt(n + 2), delta(n + 2);
    for (int l = n; l >= 0; --l) {
        // 左端点下降到 L[i] 后，卡 i 永久加入各个适用的右端点。
        for (int i : start[l]) {
            for (int r = R[i]; r <= n + 1; ++r) {
                add(right[r], f[i][r]);
                ++cnt[r];
            }
        }
        fill(delta.begin(), delta.end(), 0);
        int left = 0;
        for (int r = l + 1; r <= n + 1; ++r) {
            add(left, delta[r]);
            if (cnt[r] > 0) {
                f[l][r] = (1 + 1LL * (left + right[r]) * inv[cnt[r]]) % mod;
            }
            if (r <= n && l <= L[r]) {
                // 此时 r 是将来被枚举到的首张卡下标。
                add(delta[R[r]], f[l][r]);
            }
        }
    }
    cout << f[0][n + 1] << '\n';
}
```
