## Analysis

题解也能[双倍经验](https://www.luogu.com.cn/problem/P16702)吗？

题目要求计算在去除了范围外的仙人掌后，保留下来的第 $S$ 到第 $E$ 棵仙人掌能够储存的积水面积。这本质上是一个**多次区间查询的“接雨水”问题**。

对于区间 $[S, E]$ 的储水计算，传统方法需要先找到区间内最高的仙人掌，再向两边爬坡计算。如果是面对海量且独立的区间查询，这种不断寻找最高点并向两侧爬坡的逻辑处理起来极其复杂且常数巨大。我们可以利用一个巧妙的数学恒等式进行转化：$\min(A, B) = A + B - \max(A, B)$。

根据积水的原理，第 $i$ 棵仙人掌上方能积水的最大高度，取决于其左侧仙人掌最高点与右侧仙人掌最高点的较小值。

设位置 $i$ 及其左侧的最高值为 $P_i$，右侧最高值为 $S_i$，区间内最高的仙人掌高度为 $M$。显然在一个区间内，必定有 $\max(P_i, S_i) = M$。

因此，该区间的总积水面积可以直接用公式表示为：

$$
\sum \text{Ans} = \sum_{i=S}^E P_i + \sum_{i=S}^E S_i - \sum_{i=S}^E H_i - M \times (E - S + 1)
$$

通过这个公式，我们成功将原本交织在一起的左半边和右半边计算独立开来。

面对 $Q$ 次查询，我们只需要使用分块：

1. **块内正向遍历**：预处理块内前缀最大值之和（用于加速求 $\sum P_i$）。
2. **块内反向遍历**：预处理块内后缀最大值之和，并将后缀逆序存入数组中以保证单调递增（用于加速求 $\sum S_i$）。
3. **查询时**：正向和反向各扫一遍。对于散块直接暴力；对于整块，利用块内最值的单调性，通过二分查找快速计算整块的贡献。最终套用公式合并答案即可。

这道题不带修，体现不出分块的优势。双倍经验那道带修，分块就很好用。

顺便说一下，分块是我爹。

## Code

```cpp
#include <vector>
#include <algorithm>

using ll = long long;
constexpr int MAXN = 5e5 + 10;
constexpr int SZ = 1000;
constexpr int MAXB = 5e2 + 10;
constexpr ll INF = 0x3f3f3f3f3f3f3f3f;

struct Block {
    int n, cntblo;
    ll tag[MAXB], sum[MAXB];
    ll val[MAXN], pref[MAXN], suff[MAXN], premax[MAXN], sufmax[MAXN];

    inline int bid(int idx) { return (idx - 1) / SZ + 1; }
    inline int st(int idx) { return (idx - 1) * SZ + 1; }
    inline int ed(int idx) { return std::min(n, idx * SZ); }
    
    inline void build(int l, ll* a) {
        n = l; cntblo = (n - 1) / SZ + 1;
        for (int i = 1; i <= n; i++) val[i] = a[i];
        for (int i = 1; i <= cntblo; i++) { tag[i] = 0; rebuild(i); }
    }

    inline void rebuild(int idx) {
        ll cur_sum = 0;

        for (int i = st(idx); i <= ed(idx); i++) {
            val[i] += tag[idx];
            cur_sum += val[i];
        }
        tag[idx] = 0;
        sum[idx] = cur_sum;

        ll mx = -INF;
        for (int i = st(idx); i <= ed(idx); i++) {
            mx = std::max(mx, val[i]);
            premax[i] = mx;
            pref[i] = (i == st(idx) ? 0 : pref[i - 1]) + mx;
        }

        mx = -INF;
        ll cur_suff = 0;
        for (int i = ed(idx), rev = st(idx); i >= st(idx); i--, rev++) {
            mx = std::max(mx, val[i]);
            cur_suff += mx;
            sufmax[rev] = mx;
            suff[rev] = cur_suff;
        }
    }

    inline void update(int l, int r, ll x) {
        int bl = bid(l), br = bid(r);
        if (bl == br) {
            for (int i = l; i <= r; i++) val[i] += x;
            rebuild(bl);
            return;
        }
        for (int i = l; i <= ed(bl); i++) val[i] += x;
        rebuild(bl);
        for (int i = st(br); i <= r; i++) val[i] += x;
        rebuild(br);
        for (int idx = bl + 1; idx < br; idx++) tag[idx] += x;
    }

    inline ll calc_forward(int idx, ll &nowmax) {
        ll res = 0;
        
        if (premax[ed(idx)] + tag[idx] <= nowmax) {
            res = nowmax * (ed(idx) - st(idx) + 1);
        } else if (premax[st(idx)] + tag[idx] >= nowmax) {
            res = pref[ed(idx)] + tag[idx] * (ed(idx) - st(idx) + 1);
            nowmax = premax[ed(idx)] + tag[idx];
        } else {
            int pos = std::upper_bound(premax + st(idx), premax + ed(idx) + 1, nowmax - tag[idx]) - premax;
            res = nowmax * (pos - st(idx)) + (pref[ed(idx)] - pref[pos - 1]) + tag[idx] * (ed(idx) - pos + 1);
            nowmax = premax[ed(idx)] + tag[idx];
        }
        return res;
    }

    inline ll calc_backward(int idx, ll &nowmax) {
        ll res = 0;

        if (sufmax[ed(idx)] + tag[idx] <= nowmax) { 
            res = nowmax * (ed(idx) - st(idx) + 1);
        } else if (sufmax[st(idx)] + tag[idx] >= nowmax) { 
            res = suff[ed(idx)] + tag[idx] * (ed(idx) - st(idx) + 1);
            nowmax = sufmax[ed(idx)] + tag[idx];
        } else {
            int pos = std::upper_bound(sufmax + st(idx), sufmax + ed(idx) + 1, nowmax - tag[idx]) - sufmax;
            res = nowmax * (pos - st(idx)) + (suff[ed(idx)] - suff[pos - 1]) + tag[idx] * (ed(idx) - pos + 1);
            nowmax = sufmax[ed(idx)] + tag[idx];
        }
        return res;
    }

    inline ll query(int l, int r) {
        if (l == r) return 0;
        int bl = bid(l), br = bid(r);
        ll res1 = 0, res2 = -INF, res3 = 0, res4 = 0, nowmax = -INF;

        if (bl == br) {
            for (int i = l; i <= r; i++) {
                ll v = val[i] + tag[bl];
                res1 += v; res2 = std::max(res2, v); nowmax = std::max(nowmax, v); res3 += nowmax;
            }
        } else {
            for (int i = l; i <= ed(bl); i++) {
                ll v = val[i] + tag[bl];
                res1 += v; res2 = std::max(res2, v); nowmax = std::max(nowmax, v); res3 += nowmax;
            }
            for (int idx = bl + 1; idx < br; idx++) {
                res1 += sum[idx] + tag[idx] * (ed(idx) - st(idx) + 1);
                res2 = std::max(res2, premax[ed(idx)] + tag[idx]);
                res3 += calc_forward(idx, nowmax);
            }
            for (int i = st(br); i <= r; i++) {
                ll v = val[i] + tag[br];
                res1 += v; res2 = std::max(res2, v); nowmax = std::max(nowmax, v); res3 += nowmax;
            }
        }

        nowmax = -INF;
        if (bl == br) {
            for (int i = r; i >= l; i--) {
                nowmax = std::max(nowmax, val[i] + tag[bl]);
                res4 += nowmax;
            }
        } else {
            for (int i = r; i >= st(br); i--) {
                nowmax = std::max(nowmax, val[i] + tag[br]);
                res4 += nowmax;
            }
            for (int idx = br - 1; idx > bl; idx--)
                res4 += calc_backward(idx, nowmax);
            for (int i = ed(bl); i >= l; i--) {
                nowmax = std::max(nowmax, val[i] + tag[bl]);
                res4 += nowmax;
            }
        }

        return res3 + res4 - res1 - res2 * (r - l + 1);
    }
} block;

ll h[MAXN];

void init(std::vector <int> H) {
    int n = H.size();
    for (int i = 0; i < n; i++) { h[i + 1] = H[i]; }
    block.build(n, h);
}

long long query(int S, int E) {
    return block.query(S, E);
}
```
