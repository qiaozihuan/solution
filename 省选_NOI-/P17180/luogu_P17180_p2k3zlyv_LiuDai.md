[题目传送门](https://www.luogu.com.cn/problem/P17180)

赛时犯糖认为线段树不可做然后打了一个平衡树的来了。

## 解法

操作 $1$ 的本质是将差分数组 $d$ 的 $[l, r]$ 区间全部取相反数。

操作 $2$ 需要分类讨论：

- 当 $k = 0$ 时，只能 $B = A$，答案为 $1$。
- 当 $k > 1$ 时，$B$ 只能由 $A$ 整体上下平移得到，答案为 $2$。
- 当 $k = 1$ 时，考虑 DP：设 $f_{i,0/1}$ 表示考虑前 $i$ 个位置，且 $B_i = A_i + 1$（$0$ 状态）或 $B_i = A_i - 1$（$1$ 状态）的方案数。转移方程为：

$$
\begin{cases}
f_{i,0} = f_{i-1,0} + [d_i=-1]\, f_{i-1,1} \\[2pt]
f_{i,1} = [d_i=1]\, f_{i-1,0} + f_{i-1,1}
\end{cases}
$$

其中 $[\cdot]$ 是艾弗森括号。

转移只与差分 $d_i$ 有关，因此可以写成矩阵形式：

$$
\begin{bmatrix}f_{i,0}\\f_{i,1}\end{bmatrix}
=
\begin{bmatrix}1 & [d_i=-1] \\ [d_i=1] & 1\end{bmatrix}
\begin{bmatrix}f_{i-1,0}\\f_{i-1,1}\end{bmatrix}
$$

记 $M_1 = \begin{bmatrix}1 & 0 \\ 1 & 1\end{bmatrix}$ 对应 $d_i=1$，$M_{-1} = \begin{bmatrix}1 & 1 \\ 0 & 1\end{bmatrix}$ 对应 $d_i=-1$。

于是查询一个区间 $[l,r]$ 的答案就是矩阵积 $M_{d_r} M_{d_{r-1}} \cdots M_{d_{l+1}}$ 四个元素之和（初始向量为 $(1,1)^\top$）。

由于有修改，直接使用动态 DP：用平衡树或线段树维护这些转移矩阵的乘积。

修改操作需要将一段区间的差分值全部取反，即 $M_1$ 与 $M_{-1}$ 互换。注意到存在矩阵 $R = \begin{bmatrix}0 & 1 \\ 1 & 0\end{bmatrix}$，满足 $R M_1 R = M_{-1}$，$R M_{-1} R = M_1$。

> 另，这是相似变换，对任意矩阵幂和乘积都成立：$R (M_{v_1} M_{v_2} \cdots ) R = (R M_{v_1} R)(R M_{v_2} R) \cdots$。

因此，翻转一段区间时，只需取出对应子树，左乘 $R$、右乘 $R$ 即可完成整棵子树矩阵的取反，然后打上懒标记。这样一次翻转只需 $O(\log m)$ 时间。

发现 $n$ 高达 $10^{12}$，但操作数 $m \le 2\times 10^5$。差分数组初值全为 $1$，只有修改操作会引起变化。我们可以用 FHQ Treap（或动态开点线段树）按大小维护连续同值段，每个节点储存该段的长度 和对应的块矩阵。这样总节点数为 $O(m)$，矩阵快速幂计算块矩阵的复杂度为 $O(\log len)$，总复杂度 $O(m \log m \log n)$。

注意 `split` 分裂块时需要修改当前节点的长度，并重新计算块矩阵。

## 代码

赛时 AC 代码，细节适中，FHQ Treap 实现。

:::success[AC 代码，FHQTreap 实现]
```cpp
#include <bits/stdc++.h>
using namespace std;

namespace IO {
}
using namespace IO;

using ll = long long;
constexpr ll mod = 19990721;
constexpr ll N = 5e5 + 5;

struct mat {
    ll a[2][2];
    mat operator*(const mat &b) const {
        mat c{};
        for (int i = 0; i < 2; ++i)
            for (int k = 0; k < 2; ++k)
                for (int j = 0; j < 2; ++j)
                    (c.a[i][j] += a[i][k] * b.a[k][j]) %= mod;
        return c;
    }
    mat pow(ll b) const {
        mat r = {{{1, 0}, {0, 1}}}, a = *this;
        for (; b; a = a * a, b >>= 1) if (b & 1) r = r * a;
        return r;
    }
    ll sum() const { return (a[0][0] + a[0][1] + a[1][0] + a[1][1]) % mod; }
};
constexpr mat I = {{{1, 0}, {0, 1}}};
constexpr mat R = {{{0, 1}, {1, 0}}};
constexpr mat A = {{{1, 0}, {1, 1}}};
constexpr mat B = {{{1, 1}, {0, 1}}};
mat get_mat(const int i) { return i == 1 ? A : B; }

struct Treap {
    struct node {
        int ls, rs;
        uint32_t key;
        int val;
        ll len, size;
        mat M, prod;
        bool rev;
    } st[N];
    int cnt;
    mt19937 mt;
    Treap() : st{}, cnt(0), mt(chrono::steady_clock::now().time_since_epoch().count()) {}
    int new_node(const int v, const ll len) {
        const int u = ++cnt;
        const auto M = get_mat(v).pow(len);
        st[u] = {0, 0, mt(), v, len, len, M, M, false};
        return u;
    }
    void apply(const int u) {
        if (!u) return;
        st[u].val = -st[u].val;
        st[u].M = R * st[u].M * R;
        st[u].prod = R * st[u].prod * R;
        st[u].rev ^= 1;
    }
    void pushdown(const int u) {
        if (u && st[u].rev) apply(st[u].ls), apply(st[u].rs), st[u].rev = false;
    }
    void pushup(const int u) {
        const auto &L = st[st[u].ls], &R = st[st[u].rs];
        st[u].size = st[u].len + L.size + R.size;
        st[u].prod = (st[u].rs ? R.prod : I) * st[u].M * (st[u].ls ? L.prod : I);
    }
    int merge(const int x, const int y) {
        if (!x || !y) return x | y;
        pushdown(x), pushdown(y);
        if (st[x].key < st[y].key) {
            st[x].rs = merge(st[x].rs, y), pushup(x);
            return x;
        }
        st[y].ls = merge(x, st[y].ls), pushup(y);
        return y;
    }
    void split(const int u, const ll k, int &x, int &y) {
        if (!u) { x = y = 0; return; }
        pushdown(u);
        const ll lsz = st[st[u].ls].size;
        if (k <= lsz) {
            y = u;
            split(st[u].ls, k, x, st[u].ls);
            pushup(y);
        } else if (k >= lsz + st[u].len) {
            x = u;
            split(st[u].rs, k - lsz - st[u].len, st[u].rs, y);
            pushup(x);
        } else {
            const ll rl = st[u].len;
            const int ls = st[u].ls, rs = st[u].rs;
            st[u].ls = st[u].rs = 0;
            st[u].len = k - lsz;
            st[u].M = get_mat(st[u].val).pow(k - lsz);
            pushup(u);
            x = merge(ls, u);
            y = merge(new_node(st[u].val, rl - (k - lsz)), rs);
        }
    }
    void rev(const ll L, const ll R, int &root) {
        int t1, t2, mid;
        split(root, R, t1, t2);
        split(t1, L - 1, t1, mid);
        apply(mid);
        root = merge(merge(t1, mid), t2);
    }
    ll query(const ll L, const ll R, int &root) {
        if (L > R) return 2;
        int t1, t2, mid;
        split(root, R, t1, t2);
        split(t1, L - 1, t1, mid);
        const ll ans = mid ? st[mid].prod.sum() : 2;
        root = merge(merge(t1, mid), t2);
        return ans % mod;
    }
} tr;

signed main() {
    ll n, m;
    cin >> n >> m;
    int root = tr.new_node(1, n - 1);
    ll ans = 0;
    for (int $ = 1; $ <= m; ++$) {
        int o; cin >> o;
        if (o == 0) {
            ll l, r;
            cin >> l >> r;
            l = (l + ans) % n + 2;
            r = (r + ans) % n + 2;
            if (l > r) swap(l, r);
            tr.rev(l - 1, r - 1, root);
        } else {
            ll l, r, k;
            cin >> l >> r >> k;
            l = (l + ans) % n + 1;
            r = (r + ans) % n + 1;
            if (l > r) swap(l, r);
            if (k == 0) ans = 1;
            else if (k >= 2 || l == r) ans = 2;
            else ans = tr.query(l, r - 1, root);
            cout << ans << '\n';
        }
    }
    return 0;
}
```
:::

:::info[本文使用 Deepseek 润色]
:::
