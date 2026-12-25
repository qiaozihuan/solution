## Analysis

对于每个 $f_k(x)$，我们需要求 $\sum_{i=1}^{k} \lvert a_ix+b_i\rvert$ 的最小值。

首先，将一次函数的系数提取出来，统一化为寻找距离的形式。当 $a_i \neq 0$ 时：

$$
|a_ix+b_i| = |a_i| \cdot |x - (-\frac{b_i}{a_i})|
$$

我们定义：$v_i = -\frac{b_i}{a_i},w_i = |a_i|$

此时问题转换为了：在数轴上有一系列点 $v_i = -\frac{b_i}{a_i}$，每个点有对应的权重 $w_i = |a_i|$，我们需要找一个位置 $x$，使得加权距离之和 $\sum w_i |x-v_i|$ 最小。

那么最优解 $x$ 一定取在所有 $v_i$ 的带权中位数处。

在找到最优解 $x$ 后，如何快速求出最小值？直接遍历显然会超时。我们引入 $c_i$，定义如下：

$$
c_i = \begin{cases}
    b_i, & a_i > 0 \\
    -b_i, & a_i < 0
\end{cases}
$$

我们看当点 $v_i$ 在 $x$ 的左侧或右侧时：

1. **当 $v_i \le x$ 时：**
   - 若 $a_i > 0$，则 $a_i x + b_i \ge 0$，原式拆解为 $a_i x + b_i = w_i x + c_i$。
   - 若 $a_i < 0$，则 $a_i x + b_i \le 0$，原式拆解为 $-a_i x - b_i = w_i x + c_i$。
   - **结论：** 只要 $v_i \le x$，该项的贡献严格为 $w_i x + c_i$。
2. **当 $v_i > x$ 时：**
   - 同理可得，符号完全翻转，该项的贡献严格为 $-(w_i x + c_i)$。

因此，设所有 $\le x$ 的节点集合为 $L$，$> x$ 的节点集合为 $R$，最终的答案可以表示为：

$$
\text{Ans} = x \sum_{L} w_i + \sum_{L} c_i - x \sum_{R} w_i - \sum_{R} c_i
$$

## Code

```cpp
#include <iostream>
#include <algorithm>
#include <vector>
#include <cmath>
#include <iomanip>
#include <cstring>
#include <random>

using ll = long long;
constexpr int MAXN = 5e5 + 10;

#define lson tr[k].ls
#define rson tr[k].rs

std::mt19937 rng(1337);

struct Treap {
    struct Node {
        int ls, rs, key;
        double val;
        ll w, c, sw, sc;
        Node() { ls = rs = w = sw = c = sc = key = 0; val = 0.0; }
    } tr[MAXN];

    int root, tot;

    Treap() { root = tot = 0; std::memset(tr, 0, sizeof tr); }

    inline void push_up(int k) {
        tr[k].sw = tr[lson].sw + tr[rson].sw + tr[k].w;
        tr[k].sc = tr[lson].sc + tr[rson].sc + tr[k].c;
    }

    inline int newNode(double val, ll w, ll c) {
        ++tot;
        tr[tot].val = val;
        tr[tot].w = tr[tot].sw = w;
        tr[tot].c = tr[tot].sc = c;
        tr[tot].key = rng();
        return tot;
    }

    void split(int k, int& l, int& r, double val) {
        if (!k) { l = r = 0; return; }
        else if (tr[k].val <= val) { l = k; split(rson, rson, r, val); }
        else { r = k; split(lson, l, lson, val); }
        push_up(k);
    }

    int merge(int l, int r) {
        if (!l || !r) return l | r;
        else if (tr[l].key <= tr[r].key) { tr[l].rs = merge(tr[l].rs, r); push_up(l); return l; }
        else { tr[r].ls = merge(l, tr[r].ls); push_up(r); return r; }
    }

    inline void insert(double val, ll w, ll c) {
        int x, y; split(root, x, y, val);
        root = merge(merge(x, newNode(val, w, c)), y);
    }

    int query(int k, ll sz) {
        if (!k) return 0;
        ll leftsz = tr[lson].sw;
        if (sz <= leftsz) return query(lson, sz);
        else if (sz <= leftsz + tr[k].w) return k;
        else return query(rson, sz - leftsz - tr[k].w);
    }
} fhq;

int n;
ll a[MAXN], b[MAXN];

int main() {
    std::ios::sync_with_stdio(false);
    std::cin.tie(nullptr);

    std::cin >> n;

    for (int i = 1; i <= n; i++) std::cin >> a[i];
    for (int i = 1; i <= n; i++) std::cin >> b[i];

    double base = 0;

    for (int k = 1; k <= n; k++) {
        if (a[k] == 0)
            base += std::abs(b[k]);
        else {
            double v = - 1.0 * b[k] / a[k];
            ll w = std::abs(a[k]);
            ll c = a[k] > 0 ? b[k] : -b[k];
            fhq.insert(v, w, c);
        }

        double ans = base;
        if (fhq.tr[fhq.root].sw > 0) {
            ll target_w = (fhq.tr[fhq.root].sw + 1) / 2;
            int u = fhq.query(fhq.root, target_w);
            double x = fhq.tr[u].val;

            int l, r;
            fhq.split(fhq.root, l, r, x);

            ans += x * fhq.tr[l].sw + fhq.tr[l].sc;
            ans += -x * fhq.tr[r].sw - fhq.tr[r].sc;

            fhq.root = fhq.merge(l, r);
        }
        
        std::cout << std::fixed << std::setprecision(10) << ans << '\n';
    }

    return 0;
}
```
