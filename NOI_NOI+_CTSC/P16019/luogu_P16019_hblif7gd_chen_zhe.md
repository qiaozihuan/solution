### 思路

记 $F_t(x)$ 表示从单个数字 $x$ 开始，执行 $t$ 次展开后得到的序列。特别地，$F_0(x)$ 只有一个元素 $x$。

设 $p_i$ 表示排列第 $i$ 个位置上的数，那么

$$
F_t(x)=\mathop{\Vert}_{1\le i\le n,\ p_i\le x}F_{t-1}(p_i),
$$

其中 $\Vert$ 表示按照排列中的顺序依次拼接。

也就是说，$F_t(x)$ 由若干个 $F_{t-1}(y)$ 拼成，所有满足 $y\le x$ 的数字都恰好贡献一个子块，子块顺序就是它们在排列中的顺序。

先计算这些子块的长度。记 $L_t(x)=|F_t(x)|$，由于展开 $x$ 时会出现所有 $1$ 到 $x$ 的数字，所以

$$
L_t(x)=\sum_{y=1}^{x}L_{t-1}(y).
$$

初始时 $L_0(x)=1$。由组合数的上指标求和公式可得

$$
L_t(x)=\binom{x+t-1}{t}.
$$

这个公式与排列顺序无关，因为排列只会改变子块顺序，不会改变包含了哪些子块。

接下来考虑一个完整序列 $F_t(x)$ 中数字 $k$ 的出现次数。若 $k>x$，答案当然为 $0$。否则，当 $t\ge 1$ 时，记这个次数为 $C_t(x,k)$，同样有

$$
C_t(x,k)=\sum_{y=k}^{x}C_{t-1}(y,k).
$$

第一次展开后，每个不超过 $x$ 的数字都出现一次，因此 $C_1(x,k)=1$。再次使用组合数求和公式，得到

$$
C_t(x,k)=\binom{x-k+t-1}{t-1}.
$$

于是，在处理 $F_t(x)$ 的一个前缀时，每个子块 $F_{t-1}(y)$ 的长度为

$$
L_{t-1}(y)=\binom{y+t-2}{t-1},
$$

而当 $t\ge 2$ 且 $y\ge k$ 时，这个完整子块对答案的贡献为

$$
C_{t-1}(y,k)=\binom{y-k+t-2}{t-2}.
$$

现在考虑前 $a$ 个位置。按照排列顺序查看 $F_t(x)$ 的各个子块，一定存在唯一一个子块，使得前缀在这个子块内部结束。该子块之前的所有子块都被完整包含，之后的子块都没有被包含。因此，一次查询只需要完成三件事：

1. 按照子块长度找到前缀结束时所在的子块。
2. 计算它之前所有完整子块中数字 $k$ 的出现次数。
3. 对当前未完整包含的子块继续递归。

每次递归都会让 $t$ 减少 $1$，所以最多递归 $s\le 5$ 层。

问题转化为：给定上界 $x$，只保留排列中不超过 $x$ 的数字，按照排列位置排序；需要按权值找到前缀结束的位置，并统计某个位置前、数值位于 $[k,x]$ 内的若干项之和。

为此，按照数字大小建立持久化线段树。令 $\operatorname{pos}_y$ 表示数字 $y$ 在排列中的位置，版本 $\mathrm{root}_x$ 中包含所有数字 $1,2,\ldots,x$，其中数字 $y$ 被插入到位置 $\operatorname{pos}_y$。这样，线段树从左到右的叶子顺序就是原排列顺序，而版本 $\mathrm{root}_x$ 自动过滤掉了所有大于 $x$ 的数字。

线段树的每个结点保存两类信息。

第一类是 $t=1,2,\ldots,5$ 时的子块长度之和。数字 $y$ 在第 $t$ 层查询中的权值为

$$
\binom{y+t-2}{t-1}.
$$

利用这组权值，可以像在线段树上寻找第 $a$ 个元素一样，从根向下找到前缀结束的排列位置。由于询问中的 $a\le 10^9$，长度超过某个足够大的数后直接截断即可，不需要保存最终序列的真实长度。

第二类是数值的前四阶幂之和。对某个结点中的数字集合，保存

$$
S_j=\sum y^j,\qquad 0\le j\le 3.
$$

假设当前处理的是 $F_t(x)$，前缀在排列位置 $z$ 对应的子块内结束，那么完整子块来自所有满足

$$
\operatorname{pos}_y<z,\qquad k\le y\le x
$$

的数字 $y$。这个二维范围可以用版本 $\mathrm{root}_x-\mathrm{root}_{k-1}$，再在线段树上查询位置前缀 $[1,z-1]$ 得到。

当 $t\ge 2$ 时，每个完整子块的贡献是

$$
\binom{y-k+t-2}{t-2}.
$$

由于 $t\le 5$，令 $d=y-k$、$r=t-2$，则 $0\le r\le 3$，所需组合数只是关于 $d$ 的三次以内多项式：

$$
\binom{d+r}{r}=
\begin{cases}
1, & r=0,\\
d+1, & r=1,\\
\dfrac{d^2+3d+2}{2}, & r=2,\\
\dfrac{d^3+6d^2+11d+6}{6}, & r=3.
\end{cases}
$$

而 $d$ 的幂次和可以由 $S_0,S_1,S_2,S_3$ 得到：

$$
\begin{aligned}
\sum d &= S_1-kS_0,\\
\sum d^2 &= S_2-2kS_1+k^2S_0,\\
\sum d^3 &= S_3-3kS_2+3k^2S_1-k^3S_0.
\end{aligned}
$$

因此，一次线段树范围查询就能求出所有完整子块的贡献。虽然最终答案不超过 $10^9$，但原始幂次和可能超过 `long long`，代码中使用 `__int128` 保存它们。

最后说明递归查询的正确性。在线段树中按子块长度找到的位置，恰好是当前前缀经过的第一个未被完整包含的子块。这个位置之前的子块全部包含在前缀中，它们的贡献由完整子块公式和幂次和精确求出；之后的子块完全不属于前缀。剩余部分只位于当前子块中，因此递归到 $F_{t-1}(y)$ 不会遗漏或重复计算任何位置。当 $t=0$ 时序列只剩一个数字，可以直接判断。由递归层数归纳，最终得到的就是所求前缀中数字 $k$ 的出现次数。

### 复杂度分析

建立每个持久化版本需要 $O(\log n)$ 个新结点，因此预处理时间复杂度为 $O(n\log n)$，空间复杂度为 $O(n\log n)$。

一次查询最多递归 $s$ 层。每层进行一次按权值定位和一次位置前缀查询，时间复杂度均为 $O(\log n)$，所以每次询问的时间复杂度为 $O(s\log n)$。

总时间复杂度为 $O((n+qs)\log n)$，空间复杂度为 $O(n\log n)$。由于 $s\le 5$，可以通过本题的数据范围。

# 参考代码

```cpp
#include <bits/stdc++.h>
using namespace std;

using i128 = __int128_t;
const long long INF = 4'000'000'000'000'000'000LL;

struct Node {
    int ls = 0, rs = 0;
    long long len[5]{};
    i128 sum[4]{};
};

int n, s, q;
vector<int> p, pos, root;
vector<Node> tr(1);

long long add(long long x, long long y) {
    return x >= INF - y ? INF : x + y;
}

long long C(int x, int y) {
    i128 res = 1;
    for (int i = 1; i <= y; ++i) {
        res = res * (x - y + i) / i;
        if (res >= INF) return INF;
    }
    return (long long)res;
}

int modify(int pre, int l, int r, int x, int val, const long long w[5]) {
    int u = tr.size();
    tr.push_back(tr[pre]);
    for (int i = 0; i < 5; ++i) tr[u].len[i] = add(tr[u].len[i], w[i]);

    i128 pw = 1;
    for (int i = 0; i < 4; ++i) {
        tr[u].sum[i] += pw;
        pw *= val;
    }

    if (l == r) return u;
    int mid = (l + r) >> 1;
    if (x <= mid) tr[u].ls = modify(tr[pre].ls, l, mid, x, val, w);
    else tr[u].rs = modify(tr[pre].rs, mid + 1, r, x, val, w);
    return u;
}

// 按第 dep 层的子块长度定位，并返回在该子块内剩余的前缀长度。
pair<int, long long> locate(int u, int l, int r, int dep, long long a) {
    if (l == r) return {l, a};
    int mid = (l + r) >> 1;
    long long left = tr[tr[u].ls].len[dep - 1];
    if (a <= left) return locate(tr[u].ls, l, mid, dep, a);
    return locate(tr[u].rs, mid + 1, r, dep, a - left);
}

// 查询版本 u-v 中排列位置不超过 x 的各阶幂次和。
void query(int u, int v, int l, int r, int x, i128 res[4]) {
    if (r <= x) {
        for (int i = 0; i < 4; ++i) res[i] += tr[u].sum[i] - tr[v].sum[i];
        return;
    }
    int mid = (l + r) >> 1;
    query(tr[u].ls, tr[v].ls, l, mid, x, res);
    if (x > mid) query(tr[u].rs, tr[v].rs, mid + 1, r, x, res);
}

// 统计切分位置前所有完整子块对答案的贡献。
long long calc(int dep, int x, int k, int rpos) {
    if (rpos <= 0 || k > x) return 0;
    if (dep == 1) return pos[k] <= rpos;

    i128 sm[4]{};
    query(root[x], root[k - 1], 1, n, rpos, sm);

    int r = dep - 2;
    i128 d1 = sm[1] - (i128)k * sm[0];
    if (r == 0) return (long long)sm[0];
    if (r == 1) return (long long)(d1 + sm[0]);

    i128 d2 = sm[2] - (i128)2 * k * sm[1] + (i128)k * k * sm[0];
    if (r == 2) return (long long)((d2 + 3 * d1 + 2 * sm[0]) / 2);

    i128 d3 = sm[3] - (i128)3 * k * sm[2]
            + (i128)3 * k * k * sm[1] - (i128)k * k * k * sm[0];
    return (long long)((d3 + 6 * d2 + 11 * d1 + 6 * sm[0]) / 6);
}

long long solve(int dep, int x, long long a, int k) {
    if (!a || k > x) return 0;
    if (!dep) return x == k;
    auto [at, rest] = locate(root[x], 1, n, dep, a);
    return calc(dep, x, k, at - 1) + solve(dep - 1, p[at], rest, k);
}

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    cin >> n >> s >> q;
    p.resize(n + 1);
    pos.resize(n + 1);
    root.resize(n + 1);

    for (int i = 1; i <= n; ++i) {
        cin >> p[i];
        pos[p[i]] = i;
    }

    tr.reserve((size_t)n * 20 + 1);
    for (int x = 1; x <= n; ++x) {
        long long w[5];
        for (int dep = 1; dep <= 5; ++dep)
            w[dep - 1] = C(x + dep - 2, dep - 1);
        root[x] = modify(root[x - 1], 1, n, pos[x], x, w);
    }

    while (q--) {
        int k;
        long long a;
        cin >> k >> a;
        cout << solve(s, n, a, k) << '\n';
    }
    return 0;
}
```
