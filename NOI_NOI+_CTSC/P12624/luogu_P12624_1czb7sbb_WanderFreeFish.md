## Analysis

题解区清一色的全是分治。

这里提供一种不同的 $O(N \log^2 N)$ 在线做法。

首先我们将题意进行转化。令 $d_i = h_i - a_i$。单次比赛原本对“人类领先 AI 的分数”的贡献为：
$$
w_i = \begin{cases}
d_i, & d_i \ge 0 \\
k d_i, & d_i < 0
\end{cases}
$$
于是，一个子数组 $[l, r]$ 在不进行任何交换时，合法的条件就是 $\sum_{i=l}^r w_i \ge 0$。

题目允许 AI 最多交换一次结果。显然 AI 会贪心地选择对人类最不利的交换：

- 如果 $d_i > 0$，交换后人类得分减少 $d_i$，AI 得分增加 $d_i$（相当于加权 $k d_i$），使得总差值减少 $(k+1)d_i$。
- 如果 $d_i \le 0$，交换反而对人类有利，因此最坏情况下 AI 不会去交换它，此时差值减少量为 $0$。

我们定义一次交换带来的最大损失为：
$$
c_i = \begin{cases}
(k+1)d_i, & d_i > 0 \\
0, & d_i \le 0
\end{cases}
$$
那么子数组 $[l, r]$ 在最坏情况（必定被交换一次产生最大损失）下依然合法的条件等价于：
$$
\sum_{i=l}^r w_i \ge \max_{l \le i \le r} c_i
$$

令前缀和 $P_i = \sum_{t=1}^i w_t$，并令 $j = l - 1$。上式可以变形为：
$$
P_r - P_j \ge \max_{j < i \le r} c_i \implies P_j + \max_{j < i \le r} c_i \le P_r
$$
于是问题转化为：对于每个右端点 $r$，统计有多少个 $j \in [0, r-1]$ 满足 $P_j + \max_{j < i \le r} c_i \le P_r$。

**在线维护**

定义 $V_j = P_j + \max_{j < i \le r} c_i$。随着 $r$ 的向右移动，$\max_{j < i \le r} c_i$ 是分段阶梯状的，我们可以用一个**单调递减栈**来维护这些极值段。
当扩展到 $r$ 时，新的 $c_r$ 会弹出栈中所有 $\le c_r$ 的元素，这意味着在这个范围内，$c$ 的最大值被统一平推成了 $c_r$。这对应于对 $j$ 的一个区间赋值操作。

我们可以使用一棵**线段树**来维护所有的 $j$。由于线段树中每个节点的 $P_j$ 是静态的，我们可以在 `build` 时将每个节点区间内的 $P_j$ 排序（保存在 `op` 数组中）。

- **区间赋值**：当某段区间的 $\max c_i$ 统一变为 $c_r$ 时，我们在这段区间的线段树节点上打上懒标记。
- **查询**：如果一个节点拥有统一的 `tag`，其内部所有元素的 $V_j = P_j + tag$。因为 $P_j$ 已经排好序，我们可以直接在 `op` 数组上利用 `std::upper_bound` 二分查找 $\le P_r - tag$ 的个数，单次二分 $O(\log N)$。

**最值剪枝**

如果只依赖 `tag != -1` 才二分，在区间被不断覆盖、切碎时，时间复杂度会在最坏情况下退化为 $O(N^2 \log^2 N)$ 从而 TLE。
我们可以引入最值剪枝：在每个节点额外维护 $V_j$ 的最大值 `mx` 和最小值 `mn`：

- 如果 `mx <= P_r`，整个区间都合法，直接返回区间长度，**$O(1)$ 结束**。
- 如果 `mn > P_r`，整个区间都不合法，直接返回 $0$，**$O(1)$ 剪枝**。
  利用这层剪枝，绝大部分查询都会在树的极高层被瞬间截断，只有部分满足条件的边界节点才会深入递归，实际均摊时间复杂度被完美优化至 $O(N \log^2 N)$，**轻松**通过。

## Code

```cpp
#include <iostream>
#include <algorithm>
#include <stack>
#include <vector>

using ll = long long;
constexpr int MAXN = 2e5 + 10;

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
    inline int read() {
        int x = 0; bool f = false; char ch = gc();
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

struct SegmentTree {
#define mid ((l + r) >> 1)
#define ls (root << 1)
#define rs (root << 1 | 1)
#define lson ls, l, mid
#define rson rs, mid + 1, r

    int n; ll *p;
    struct Node {
        std::vector<ll> op;
        ll tag;
        ll mx, mn;
    } tr[MAXN << 2];

    SegmentTree(int siz = 0, ll *p = nullptr) : n(siz), p(p) { if (n > 0) build(1, 1, n); }

    inline void merge(int root) { tr[root].op.clear(); std::merge(tr[ls].op.begin(), tr[ls].op.end(), tr[rs].op.begin(), tr[rs].op.end(), std::back_inserter(tr[root].op)); }
    inline void push_up(int root) { tr[root].mx = std::max(tr[ls].mx, tr[rs].mx); tr[root].mn = std::min(tr[ls].mn, tr[rs].mn); }
    inline void apply(int root, ll val) { tr[root].tag = val; tr[root].mx = tr[root].op.back() + val; tr[root].mn = tr[root].op.front() + val; }
    inline void push_down(int root) { if (tr[root].tag == -1) return; apply(ls, tr[root].tag); apply(rs, tr[root].tag); tr[root].tag = -1; }

    void build(int root, int l, int r) {
        tr[root].op.clear(); tr[root].tag = -1;
        if (l == r) {
            tr[root].op.push_back(p[l - 1]);
            tr[root].mx = tr[root].mn = p[l - 1];
            return;
        }
        build(lson);
        build(rson);
        merge(root);
        tr[root].mx = tr[root].op.back();
        tr[root].mn = tr[root].op.front();
    }

    void update(int root, int l, int r, int ql, int qr, ll val) {
        if (ql <= l && r <= qr) {
            apply(root, val);
            return;
        }
        push_down(root);
        if (ql <= mid) update(lson, ql, qr, val);
        if (qr > mid) update(rson, ql, qr, val);
        push_up(root);
    }

    int query(int root, int l, int r, int ql, int qr, ll target) {
        if (ql <= l && r <= qr) {
            if (tr[root].mx <= target) return r - l + 1;
            if (tr[root].mn > target) return 0;
            if (tr[root].tag != -1)
                return std::upper_bound(tr[root].op.begin(), tr[root].op.end(), target - tr[root].tag) - tr[root].op.begin();
        }
        if (l == r) return 0;
        push_down(root);
        if (qr <= mid) return query(lson, ql, qr, target);
        else if (ql > mid) return query(rson, ql, qr, target);
        else return query(lson, ql, qr, target) + query(rson, ql, qr, target);
    }

    inline void update(int l, int r, ll val) { if (l <= r) update(1, 1, n, l, r, val); }
    inline int query(int l, int r, ll target) { if (l <= r) return query(1, 1, n, l, r, target); return 0; }

#undef mid
};

int a[MAXN], h[MAXN];
int w[MAXN]; ll pref[MAXN];
int c[MAXN], lft[MAXN];

std::stack<int> stk;

int main() {
    int n = read();
    int k = read();

    for (int i = 1; i <= n; i++) { h[i] = read(); }
    for (int i = 1; i <= n; i++) { a[i] = read(); }

    for (int i = 1; i <= n; i++) {
        if (h[i] - a[i] > 0) w[i] = h[i] - a[i];
        else w[i] = (h[i] - a[i]) * k;
    }

    for (int i = 1; i <= n; i++) { 
        if (h[i] - a[i] > 0) c[i] = (k + 1) * (h[i] - a[i]); 
        else c[i] = 0; 
    }
    
    pref[0] = 0;
    for (int i = 1; i <= n; i++) { pref[i] = pref[i - 1] + w[i]; }

    for (int i = 1; i <= n; i++) {
        while (!stk.empty() && c[stk.top()] <= c[i]) stk.pop();
        if (stk.empty()) lft[i] = 0;
        else lft[i] = stk.top();
        stk.push(i);
    }

    SegmentTree V(n, pref);

    ll ans = 0;
    for (int r = 1; r <= n; r++) {
        V.update(lft[r] + 1, r, c[r]);
        ans += V.query(1, r, pref[r]);
    }

    print(ans);

    FastIO::flush();

    return 0;
}
```
