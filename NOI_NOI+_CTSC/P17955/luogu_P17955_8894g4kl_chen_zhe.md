该题解使用 ChatGPT 生成，已经通过测试数据评测验证

# 题意简述

第 $i$ 种电子元件有 $f_i$ 个，单独安装一个需要 $t_i$ 的时间。两个不同种类的元件可以一起安装，耗时取两者的最大值。求安完全部元件所需的最少时间。

# 思路

把种类按安装时间从大到小排序。一起安装的两个元件可以看成一对，由排序靠前的元件承担这次操作的全部耗时。因此，从左到右处理种类时，可以把一些元件的耗时先计入答案，留到遇到后面的种类时配对。一次已付费的配对能省下右端元件的耗时。

设 $F=\max_i f_i$。我们只需考虑每个分界处至多有 $F$ 对尚未完成的方案。为此，在所有耗时最少的方案中，再选一个使配对的下标差之和最小的方案。若某个分界上跨过了超过 $F$ 对，由于单一种类最多只有 $F$ 个元件，这些配对在左端和右端各自都涉及至少两个种类。取两个左端种类不同的配对。如果右端相同，再找一对右端种类不同的，它的左端种类至少与先前两对中的一对不同。这样就能找到左端互异、右端也互异的两对。

将这两对换成两个左端一起安装、两个右端一起安装。原先的耗时是两种左端元件的耗时之和。替换后，左端只需付其中较大的耗时，右端的耗时又不超过左端较小的那个值，所以总耗时不会增加。若四个种类下标依次为 $a<b<c<d$，换之前两对下标差之和为 $c+d-a-b$，换之后为 $b-a+d-c$，减少了 $2(c-b)$。这与选取方案时最小化下标差之和矛盾，因而每道分界都可以把待配对的数量限制在 $F$ 以内。

用 $dp_x$ 表示处理完当前前缀，已经付费且确定要与后续种类配对的元件有 $x$ 个时的最小耗时。这些元件来自哪些种类并不影响转移，因为它们与后续种类都不同。初始 $dp_0=0$，其余状态不可达，最后取 $dp_0$。处理一个有 $f$ 个元件、耗时为 $t$ 的种类，设有 $k$ 个新元件跟旧元件配对，则新增耗时为 $(f-k)t$。留下来的元件中一定包含 $x-k$ 个旧元件，此外可以从 $f-k$ 个新元件中任取一些。因此处理后留下 $y$ 个的条件是 $x-k\le y\le x+f-2k$ 且 $0\le k\le\min(x,f)$。可行的 $k$ 从 $\max(0,x-y)$ 到 $\min\bigl(x,f,\lfloor(x+f-y)/2\rfloor\bigr)$。上下界有交集等价于 $|x-y|\le f$。由于 $t$ 为正，选最大的 $k$ 即可。

固定 $y$ 后，按 $x$ 的范围找这个最小值。若 $x+y\le f$，取 $k=x$，只需在前缀 $0\le x\le f-y$ 中取 $dp_x-xt$ 的最小值，再加上 $ft$。满足 $x+y\ge f$ 的可行 $x$ 组成区间 $[|f-y|,\min(F,f+y)]$，此时 $k=\lfloor(x+f-y)/2\rfloor$。两个范围在 $x+y=f$ 时重叠，两种计算给出的代价相同。把 $x$ 写成 $2q+p$，其中 $p$ 为其奇偶性，这一范围内每个位置的代价就能拆成两项 $\bigl(dp_x-qt\bigr)+\lceil(f+y-p)/2\rceil t$。固定 $y,p$ 后，后一项是常数，只需求区间内相同奇偶性的最小值。

对 $y$ 从小到大扫描。$0\le y<f$ 时，区间从 $[f,f]$ 向两边扩张，分别维护两个奇偶性的最小值。$f\le y\le F$ 时，区间的左右端点都不减，两个奇偶性各用一个单调队列维护。新位置加入时，从队尾弹出值不比它小的位置，因为新位置退出区间更晚。查询前，从队首删掉已经不在区间内的位置，队首即是当前最小值。前缀最小值和这两段扫描都是线性的。

# 复杂度分析

设 $F=\max_i f_i$。排序耗时 $O(N\log N)$，每个种类的转移耗时 $O(F)$，总时间复杂度为 $O(N\log N+NF)$。空间复杂度为 $O(N+F)$。即使所有元件都单独安装，总耗时也至多为 $10^{16}$，用 `long long` 存储。

# 参考代码

按耗时排序和拆分奇偶性的做法可见官方赛包收录的 `fast_dp.cpp`。下面用两段扫描维护区间最小值。[NCPC 2023 官方赛包](https://nordic.icpc.io/ncpc2023/)

```cpp
#include <bits/stdc++.h>
using namespace std;

using ll = long long;
const ll INF = 1LL << 60;

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<pair<ll, int>> types(n);
    int F = 0;
    for (auto &[t, f] : types) {
        cin >> f >> t;
        F = max(F, f);
    }
    sort(types.rbegin(), types.rend());

    vector<ll> dp(F + 1, INF), nxt(F + 1), pref(F + 1), value(F + 1);
    dp[0] = 0;
    for (auto [t, f] : types) {
        for (int x = 0; x <= F; ++x) {
            ll cur = dp[x] == INF ? INF : dp[x] - x * t;
            pref[x] = x == 0 ? cur : min(pref[x - 1], cur);
            value[x] = dp[x] == INF ? INF : dp[x] - (x / 2) * t;
        }

        auto relax = [&](int y, int p, ll best) {
            if (best != INF) {
                nxt[y] = min(nxt[y], best + ((f + y - p + 1) / 2) * t);
            }
        };

        // y < f 时，区间从 x = f 开始向两个方向扩张。
        array<ll, 2> best{INF, INF};
        int left = f, right = f - 1;
        auto add = [&](int x) {
            best[x % 2] = min(best[x % 2], value[x]);
        };
        for (int y = 0; y < f; ++y) {
            while (left > f - y) {
                add(--left);
            }
            while (right < min(F, f + y)) {
                add(++right);
            }
            nxt[y] = pref[f - y] == INF ? INF : pref[f - y] + f * t;
            for (int p = 0; p < 2; ++p) {
                relax(y, p, best[p]);
            }
        }

        // y >= f 时，两类奇偶位置各用一个单调队列维护。
        array<deque<int>, 2> q;
        right = -1;
        for (int y = f; y <= F; ++y) {
            nxt[y] = INF;
            while (right < min(F, f + y)) {
                int x = ++right;
                if (value[x] == INF) {
                    continue;
                }
                auto &deq = q[x % 2];
                while (!deq.empty() && value[deq.back()] >= value[x]) {
                    deq.pop_back();
                }
                deq.push_back(x);
            }
            for (int p = 0; p < 2; ++p) {
                auto &deq = q[p];
                while (!deq.empty() && deq.front() < y - f) {
                    deq.pop_front();
                }
                if (!deq.empty()) {
                    relax(y, p, value[deq.front()]);
                }
            }
        }
        dp.swap(nxt);
    }

    cout << dp[0] << '\n';
    return 0;
}
```
