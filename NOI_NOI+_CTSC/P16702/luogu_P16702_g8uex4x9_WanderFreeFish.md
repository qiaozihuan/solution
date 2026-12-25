## Analysis

怎么没有分块题解啊，我在复杂度错误做法卡了好久，交了不下三十发才改出来。

对于区间 $[l, r]$ 的接雨水问题，传统方法需要先找到区间最高峰，再向两边爬坡计算，这在带修的分块区间查询中极其复杂且常数巨大。我们可以利用一个数学恒等式进行转化：$\min(A, B) = A + B - \max(A, B)$。

设位置 $i$ 及其左侧的最高值为 $P_i$，右侧最高值为 $S_i$，区间全局最高值为 $M$。显然在一个区间内，必定有 $\max(P_i, S_i) = M$。
因此，该区间的总积水量可以直接表示为：

$$
\sum \text{Ans} = \sum_{i=l}^r P_i + \sum_{i=l}^r S_i - \sum_{i=l}^r H_i - M \times (r - l + 1)
$$

通过这个公式，我们成功完成左半边和右半边的计算。

我们只需要维护值域分块（块长取 $B \approx 6000$）：

1. 块内正向遍历计算前缀最大值之和（用于加速求 $\sum P_i$）。
2. 块内反向遍历计算后缀最大值之和，并将后缀逆序存入数组中以保证单调递增（用于加速求 $\sum S_i$）。
3. 查询时，正向和反向各扫一遍。对于散块直接暴力，对于整块利用单调性通过二分查找（配合全淹没/零淹没的 $O(1)$ 剪枝）快速计算。最终套用公式合并答案即可。

## Code

```cpp
#include <iostream>
#include <algorithm>

using ll = long long;
constexpr int MAXN = 5e6 + 10;
constexpr int SZ = 8000;
constexpr int MAXB = 635;
constexpr ll INF = 0x3f3f3f3f3f3f3f3f;

namespace FastIO {
    const int BUF_SIZE = 1 << 22;
    char in_buf[BUF_SIZE], *in_p1 = in_buf, *in_p2 = in_buf;
    char out_buf[BUF_SIZE]; int out_pos = 0;
    
    inline char gc() {
        if (in_p1 == in_p2) {
            in_p2 = (in_p1 = in_buf) + fread(in_buf, 1, BUF_SIZE, stdin);
            if (in_p1 == in_p2) return EOF;
        }
        return *in_p1++;
    }
    inline ll read() {
        ll x = 0; bool f = false; char ch = gc();
        while (ch < '0' || ch > '9') { if (ch == '-') f = true; ch = gc(); }
        while (ch >= '0' && ch <= '9') { x = (x << 1) + (x << 3) + (ch ^ 48); ch = gc(); }
        return f ? -x : x;
    }
    inline void flush() { fwrite(out_buf, 1, out_pos, stdout); out_pos = 0; }
    inline void print(ll x, char end_ch = '\n') {
        if (out_pos > BUF_SIZE - 32) flush();
        if (x < 0) { out_buf[out_pos++] = '-'; x = -x; }
        if (x == 0) { out_buf[out_pos++] = '0'; }
        else {
            char tmp[20]; int top = 0;
            while (x) { tmp[top++] = (x % 10) + '0'; x /= 10; }
            while (top) out_buf[out_pos++] = tmp[--top];
        }
        out_buf[out_pos++] = end_ch;
    }
}
using FastIO::read;
using FastIO::print;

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

int main() {
    int n = read(), q = read();
    for (int i = 1; i <= n; i++) h[i] = read();

    block.build(n, h);

    for (int i = 1; i <= q; i++) {
        int opt = read();
        if (opt == 0) {
            int l = read(), r = read(); ll x = read();
            block.update(l + 1, r + 1, x);
        } else {
            int l = read(), r = read();
            print(block.query(l + 1, r + 1));
        }
    }

    FastIO::flush();
    return 0;
}

```
