感觉很好的一个题，VP 的时候写了个复杂度劣但是比较好想好写（也许）的做法，过来说一说。

### 题意简述

有一个初始为 $0$ 的数组 $\{A\}_{i=1}^n$，可以执行两种操作：

- A 操作：单点加 $d$（$d$ 是题目全局给定的数）。

- B 操作：后缀加 $1$。

另外有数组 $\{C\}_{i=1}^n$，现区间询问，是否可以让区间内两数组相等（即 $A_{l..r}$ 等于 $C_{l..r}$），若可以至少需要几次操作 A。

### 题解

#### subtask 1, $O(nq)$

首先打暴力分，可以发现因为操作 B 是免费的，我们的策略是一个简单的贪心。

具体地，从右往左贪心，我们希望被尽可能多的 B 操作影响，同时还要保证和目标的差能被 $d$ 整除，以让剩下的值能被操作 A 补上。

因此，若记一个位置被 B 操作增加的次数为 $b_{i}$，我们知道，$b_i$ 是 $\le \min(b_{i + 1}, c_i)$ 的最大的与 $c_i$ 对 $D$ 同余的数（若小于 $0$ 则无解）；需要补上的 A 操作的次数是 $\lfloor \dfrac {c_i} d \rfloor - \lfloor \dfrac {b_i} d \rfloor$。

容易写出 $O(qn)$ 的代码：

``` cpp
// rem[i] = c[i] % d, cnt[i] = c[i] / d;
i64 last = INF, ans = 0;
for (int i = r; i >= l; i--) {
    if (rem[i] > last) {
        ans = -1;
        break;
    }
    i64 fcnt = min((last - rem[i]) / d, cnt[i]);
    ans += cnt[i] - fcnt;
    last = fcnt * d + rem[i];
}
cout << ans << "\n";
```


#### subtask 4, $C_i \ge C_{i + 1}$

前面说过需要补上的 A 操作的次数是 $\lfloor \dfrac {c_i} d \rfloor - \lfloor \dfrac {b_i} d \rfloor$，那么预处理 $\lfloor \dfrac {c_i} d \rfloor$ 前缀和后，只需要求出 $\lfloor \dfrac {b_i} d \rfloor$ 的区间和。

让我们向正解进发。我们发现“求 $\le \min(b_{i + 1}, c_i)$ 的最大的与 $c_i$ 对 $d$ 同余的数”这件事在 $C$ 非递减的时候是好做的，因为 $b_{i + 1} \le c_{i + 1} \le {c_i}$，我们并不需要考虑 $c_i$ 的限制，即只要求 $\le b_{i + 1}$ 的最大的与 $c_i$ 对 $d$ 同余的数。

那么可以得到递推式 $\lfloor \dfrac {b_i} d \rfloor = \lfloor \dfrac {b_{i + 1}} d \rfloor - [(c_i \bmod d) > (c_{i+1} \bmod d)]$（画图容易理解）。

预处理后面这个值（记作 $\text{diff}_i$），我们要求的就是区间“后缀和的后缀和”。预处理整个序列的后缀和，以及整个序列后缀和的后缀和，即可通过容斥进行区间查询。

写这个部分分的时候我还没有特别弄明白，代码写得比较乱，所以就不贴了。

#### 正解

当没有了 $C$ 单调性的限制时，唯一的影响是式子变为：

$$
\lfloor \dfrac {b_i} d \rfloor = \min(
  \lfloor \dfrac {b_{i + 1}} d \rfloor - \text{diff}_i,
  \lfloor \dfrac {c_i} d \rfloor
)
$$

做过这种题的同学容易意识到，这个操作链可以拆成点依赖（可以尝试使用归纳等方法证明一下）：

$$
\lfloor \dfrac {b_i} d \rfloor = \min\limits_{i \le j \le r}(
  \lfloor \dfrac {c_{j}} d \rfloor - \sum_{i \le p < j}\text{diff}_p
)
$$

预处理 $\text{diff}$ 的后缀和 $\text{suf}$，即

$$
\begin{aligned}
\lfloor \dfrac {b_i} d \rfloor
&= \min\limits_{i \le j \le r}(
  \lfloor \dfrac {c_{j}} d \rfloor - \text{suf}_i + \text{suf}_j
) \\
&= \min\limits_{i \le j \le r}(
  \lfloor \dfrac {c_{j}} d \rfloor + \text{suf}_j
) - \text{suf}_i
\end{aligned}
$$

$\min$ 之中的值已经可以预处理，现在要求的答案就变为 $\sum\limits_{l \le i \le r}(\min\limits_{i \le j \le r} g_j) - \text{suf}_i$。这是“区间后缀 $\min$ 之和”的形式，我选择不动脑子的用兔队树（单侧递归线段树，楼房重建线段树）在 $O((n + q) \log^2 n)$ 解决它，尽管这只是一个静态问题（用扫描线加线段树就可以单 $\log$ 了）。这也告诉我们，这一题可以加强带修的（太毒瘤了 2333）……

代码（符号有点区别）：

```cpp
#include <bits/stdc++.h>
using namespace std;
using i64 = int64_t;
using i128 = __int128_t;

constexpr int N = 3e5 + 7;
struct Node {
    i64 min;
    i128 left_sum;
} tr[N << 2];
vector<i64> g;

i128 calc(int id, int l, int r, i64 suf_min) {
    if (l == r) return min(suf_min, tr[id].min);
    int mid = (l + r) >> 1;
    if (suf_min > tr[2 * id + 1].min) {
        return tr[id].left_sum + calc(2 * id + 1, mid + 1, r, suf_min);
    } else {
        return i128(r - mid) * suf_min + calc(2 * id, l, mid, suf_min);
    }
}

void build(int id, int l, int r) {
    if (l == r) {
        tr[id].min = g[l];
        return;
    }
    int mid = (l + r) >> 1;
    build(2 * id, l, mid);
    build(2 * id + 1, mid + 1, r);
    tr[id].min = min(tr[2 * id].min, tr[2 * id + 1].min);
    tr[id].left_sum = calc(2 * id, l, mid, tr[2 * id + 1].min);
}

pair<i128, i64> query(int id, int ql, int qr, int l, int r, i64 suf_min) {
    if (ql <= l && r <= qr) return {calc(id, l, r, suf_min), min(suf_min, tr[id].min)};
    int mid = (l + r) >> 1;
    i128 ans = 0;
    if (qr > mid) {
        auto [ans_right, min_right] = query(2 * id + 1, ql, qr, mid + 1, r, suf_min);
        ans += ans_right, suf_min = min(suf_min, min_right);
    }
    if (ql <= mid) {
        auto [ans_left, min_left] = query(2 * id, ql, qr, l, mid, suf_min);
        ans += ans_left, suf_min = min(suf_min, min_left);
    }
    return {ans, suf_min};
}

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    int n; cin >> n; i64 d; cin >> d;
    vector<i64> c(n + 1), rem(n + 1), tcnt(n + 1);
    vector<i64> diff(n + 1), sum(n + 1), diff_suf(n + 2), suf_sum(n + 2);
    for (int i = 1; i <= n; i++) cin >> c[i];
    for (int i = 1; i <= n; i++) {
        rem[i] = c[i] % d, tcnt[i] = (c[i] - rem[i]) / d, sum[i] = sum[i - 1] + tcnt[i];
    }
    for (int i = n; i >=1; i--) {
        if (i < n) diff[i] = -(rem[i] > rem[i + 1]);
        diff_suf[i] = diff_suf[i + 1] + diff[i];
        suf_sum[i] = suf_sum[i + 1] + diff_suf[i];
    }
    g.resize(n + 1);
    for (int i = 1; i <= n; i++) {
        g[i] = tcnt[i] - diff_suf[i];
    }
    build(1, 1, n);
    int q; cin >> q;
    // acnt[i] = min(cnt[i], acnt[i + 1] + diff[i])
    // -> 每次操作是不变或 -1 ，后与另一个数取 min，求每次操作结束后数之和？
    // -> acnt[i] = min_{j>=i}(tcnt[j] + suf[i] - suf[j])
    //            = min_{r>=j>=i}(g[j]) + suf[i]
    while (q--) {
        int l, r; cin >> l >> r;
        auto [tsum, rmin] = query(1, l, r, 1, n, INT64_MAX >> 2);
        if (rmin + diff_suf[l] < 0) {
            cout << -1 << "\n";
        } else {
            cout << (sum[r] - sum[l - 1]) - i64(tsum + (suf_sum[l] - suf_sum[r + 1])) << "\n";
        }
    }
}
```
