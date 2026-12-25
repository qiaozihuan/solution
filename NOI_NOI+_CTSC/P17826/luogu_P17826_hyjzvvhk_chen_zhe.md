## 将接水问题变成两个方向的扫描

先固定查询区间 $[l,r]$。一根柱子上方能蓄多高的水，取决于左右两边各自最高的柱子。记 $P_i=\max_{l\le j\le i}a_j$、$S_i=\max_{i\le j\le r}a_j$，则第 $i$ 根柱子的蓄水量为 $\min(P_i,S_i)-a_i$。再记整个区间的最大高度为 $H$。前缀 $[l,i]$ 与后缀 $[i,r]$ 合起来覆盖整个区间，所以 $\max(P_i,S_i)=H$，从而有

$$
\sum_{i=l}^{r}\bigl(\min(P_i,S_i)-a_i\bigr)
=\sum_{i=l}^{r}P_i+\sum_{i=l}^{r}S_i-(r-l+1)H-\sum_{i=l}^{r}a_i.
$$

因此，总水量只需要前缀最大值之和、后缀最大值之和，以及普通的区间最大值、区间和。柱顶没有水的数量也能用相同的扫描处理：由于 $P_i,S_i\ge a_i$，柱顶没有水等价于 $a_i=P_i$ 或 $a_i=S_i$。前一个条件表示从左到右扫描时，这根柱子不低于此前见过的所有柱子；后一个条件则对应从右到左扫描。两种扫描都数到的位置恰好是高度为 $H$ 的柱子，所以答案为两个方向的计数之和，减去区间最大值出现次数。这里必须允许高度相等，例如整个查询区间的柱子都一样高时，每根柱子的顶部都没有水。

在线段树节点中，我们据此维护区间长度 `len`、最大高度 `mx`、最大高度出现次数 `num`、原高度和 `sum`。另外保存 `pre` 和 `suf`，分别表示仅扫描本节点区间时，前缀或后缀最大值的总和，以及该方向上满足“不低于此前最高柱子”的位置数量。每份方向信息由 `Info` 中的 `sum`、`cnt` 两个字段组成。

## 带着已有最大值扫描一个节点

合并两个节点时，右节点不能再从空状态开始扫描，因为左节点已经提供了一个最高高度。我们需要一个辅助函数 `calc(p,h,reverse)`：进入节点 $p$ 之前，已经见过的最大高度为 $h$，求扫过这个节点时产生的最大值总和与上述位置数量。参数 `reverse` 表示是否从右向左扫描。这个函数只负责计算贡献，不会把柱子改成水面高度。

若节点的最大值不超过 $h$，扫描时的最高高度一直是 $h$，总和就是 $h\cdot\text{len}$。这时只有高度恰好等于 $h$ 的柱子会计数：若 `mx` 等于 $h$，数量为 `num`；若 `mx` 小于 $h$，数量为零。代码还用 $h=-1$ 表示此前尚未扫描任何柱子，因为所有柱高非负，此时直接返回已保存的 `pre` 或 `suf` 即可。

其余情况中，将当前方向上先访问的儿子记为 $A$，后访问的儿子记为 $B$。若 $A$ 的最大值不小于 $h$，那么无论是否带着外部高度 $h$，扫完 $A$ 后的最大值都必然是 $A$ 的最大值。因此，$B$ 的贡献完全不变，可以直接复用。节点原有的方向信息减去 $A$ 原有的方向信息，恰好就是 $B$ 在这个进入高度下的贡献；只需递归计算 $A$ 受到 $h$ 影响后的贡献，再加上这个差。这个减法同时适用于总和和计数。

若 $A$ 的最大值小于 $h$，那么它不可能提高已经见过的最大值，对总和只贡献 $h\cdot\text{len}_A$，对计数贡献零。扫完它后仍然携带 $h$，于是只需要递归计算 $B$。两种情况都只访问一个儿子，递归路径长度不超过线段树高度，所以一次 `calc` 是 $O(\log n)$，而不是遍历整个区间。叶子的贡献可以直接计算；递归访问儿子之前下传懒标记，保证用到的儿子信息已经更新。

## 合并、修改与查询

有了 `calc`，合并就可以按真实扫描顺序完成。父节点的前缀信息等于左儿子的 `pre`，加上以左儿子最大值为进入高度扫描右儿子的贡献；后缀信息则等于右儿子的 `suf`，加上以右儿子最大值为进入高度反向扫描左儿子的贡献。最大值、最大值次数和原高度和按普通线段树方式合并。每次合并只调用两次 `calc`，用时 $O(\log n)$。

整段加上 $x$ 时，所有相对大小关系都不变，所以 `pre.cnt`、`suf.cnt` 和 `num` 不变；原高度和、前缀最大值和、后缀最大值和都增加 $x\cdot\text{len}$，最大高度增加 $x$。整段赋值为 $x$ 时，三个总和都变为 $x\cdot\text{len}$，三个计数都变为 `len`，最大高度变为 $x$。这些变化可以直接作用于一个节点，并记录赋值、加法懒标记。新的赋值覆盖之前的标记；已有赋值标记时再加一个数，直接修改赋值即可。部分覆盖的修改递归处理儿子，最后重新合并，所以一次修改的时间为 $O(\log^2 n)$。

查询时，把 $[l,r]$ 按从左到右的顺序拆成 $O(\log n)$ 个完整节点。令已见最大值为 $-1$，依次调用各节点的 `calc`，累加前缀总和与计数，扫过每个节点后将已见最大值更新为它与该节点最大值的较大者。再倒序处理这些节点，就得到后缀信息。查询区间的普通高度和、最高高度及其出现次数，也能直接合并这些节点的信息获得。代入前面的水量公式或计数公式，即可回答对应询问，整个过程只使用查询区间中的柱子。

所有维护量在叶子上都与定义一致，`calc` 的两种分支分别处理前一个儿子能否达到进入高度的情况，没有遗漏。合并过程又严格模拟了左右两段依次扫描，所以能从正确的儿子信息得到正确的父节点信息。区间赋值与加法都按照高度变化直接修改这些量，因而更新后定义仍然成立。最终查询相当于对指定区间做两次完整扫描，得到的两个答案也就正确。实现中，总和及水量可达到 $10^{14}$ 量级，必须使用 `long long`。

# 复杂度分析

每次区间修改需要沿 $O(\log n)$ 个节点进行合并，每次合并用时 $O(\log n)$；每次查询处理 $O(\log n)$ 个节点，每个节点调用一次对应方向的 `calc`。因此单次操作的时间复杂度为 $O(\log^2 n)$。

建树时，长度为 $m$ 的节点合并用时 $O(\log m)$。按节点高度分层，总代价为 $O(n\sum_{j\ge1}j/2^j)=O(n)$。总时间复杂度为 $O(n+q\log^2 n)$，空间复杂度为 $O(n)$。

# 参考代码

```cpp
#include <iostream>
#include <vector>
#include <algorithm>
using namespace std;
using ll = long long;

struct Info {
    ll sum = 0;
    int cnt = 0;
};

struct Node {
    int len = 0, num = 0;
    ll mx = 0, sum = 0;
    Info pre, suf;
    ll add = 0, cover = -1;
};

struct SegTree {
    vector<Node> tr;
    explicit SegTree(int n) : tr(4 * n + 4) {}

    void setValue(int p, ll x) {
        Node &u = tr[p];
        u.mx = x;
        u.sum = x * u.len;
        u.num = u.len;
        u.pre = u.suf = {u.sum, u.len};
        u.cover = x;
        u.add = 0;
    }
    void addValue(int p, ll x) {
        Node &u = tr[p];
        u.mx += x;
        u.sum += x * u.len;
        u.pre.sum += x * u.len;
        u.suf.sum += x * u.len;
        if (u.cover != -1) u.cover += x;
        else u.add += x;
    }
    void push(int p) {
        if (tr[p].cover != -1) {
            setValue(p * 2, tr[p].cover);
            setValue(p * 2 + 1, tr[p].cover);
            tr[p].cover = -1;
        }
        if (tr[p].add) {
            addValue(p * 2, tr[p].add);
            addValue(p * 2 + 1, tr[p].add);
            tr[p].add = 0;
        }
    }

    // 从指定方向扫描该节点；进入节点前，已见最大高度为 h。
    // 返回扫描过程中最大高度的总和，以及高度不小于此前最大值的柱子数。
    Info calc(int p, ll h, bool reverse) {
        Node &u = tr[p];
        if (h < 0) return reverse ? u.suf : u.pre;
        if (u.mx <= h) return {h * u.len, u.mx == h ? u.num : 0};
        if (u.len == 1) return {u.mx, 1};
        push(p);
        int a = p * 2, b = p * 2 + 1;
        if (reverse) swap(a, b);
        if (tr[a].mx >= h) {
            Info first = calc(a, h, reverse);
            Info whole = reverse ? u.suf : u.pre;
            Info original = reverse ? tr[a].suf : tr[a].pre;
            // 扫过前半段后最大值必为 tr[a].mx，后半段贡献可直接复用。
            return {first.sum + whole.sum - original.sum,
                    first.cnt + whole.cnt - original.cnt};
        }
        Info second = calc(b, h, reverse);
        return {h * tr[a].len + second.sum, second.cnt};
    }
    void pull(int p) {
        Node &u = tr[p], &a = tr[p * 2], &b = tr[p * 2 + 1];
        u.mx = max(a.mx, b.mx);
        u.num = (a.mx == u.mx ? a.num : 0) + (b.mx == u.mx ? b.num : 0);
        u.sum = a.sum + b.sum;
        Info right = calc(p * 2 + 1, a.mx, false);
        u.pre = {a.pre.sum + right.sum, a.pre.cnt + right.cnt};
        Info left = calc(p * 2, b.mx, true);
        u.suf = {b.suf.sum + left.sum, b.suf.cnt + left.cnt};
    }
    void build(int p, int l, int r, const vector<ll> &a) {
        tr[p].len = r - l + 1;
        if (l == r) {
            setValue(p, a[l]);
            return;
        }
        int mid = (l + r) / 2;
        build(p * 2, l, mid, a);
        build(p * 2 + 1, mid + 1, r, a);
        pull(p);
    }
    void update(int p, int l, int r, int ql, int qr, ll x, bool assign) {
        if (ql <= l && r <= qr) {
            if (assign) setValue(p, x);
            else addValue(p, x);
            return;
        }
        push(p);
        int mid = (l + r) / 2;
        if (ql <= mid) update(p * 2, l, mid, ql, qr, x, assign);
        if (qr > mid) update(p * 2 + 1, mid + 1, r, ql, qr, x, assign);
        pull(p);
    }
    // 按从左到右的顺序收集查询区间的线段树节点。
    void collect(int p, int l, int r, int ql, int qr, vector<int> &nodes) {
        if (ql <= l && r <= qr) {
            nodes.push_back(p);
            return;
        }
        push(p);
        int mid = (l + r) / 2;
        if (ql <= mid) collect(p * 2, l, mid, ql, qr, nodes);
        if (qr > mid) collect(p * 2 + 1, mid + 1, r, ql, qr, nodes);
    }
    ll query(int n, int l, int r, int type) {
        vector<int> nodes;
        collect(1, 1, n, l, r, nodes);
        ll h = -1, original = 0;
        int maxCount = 0;
        Info left, right;
        for (int p : nodes) {
            Info cur = calc(p, h, false);
            left.sum += cur.sum;
            left.cnt += cur.cnt;
            original += tr[p].sum;
            if (tr[p].mx > h) maxCount = tr[p].num;
            else if (tr[p].mx == h) maxCount += tr[p].num;
            h = max(h, tr[p].mx);
        }
        ll maximum = h;
        h = -1;
        for (int i = int(nodes.size()) - 1; i >= 0; --i) {
            int p = nodes[i];
            Info cur = calc(p, h, true);
            right.sum += cur.sum;
            right.cnt += cur.cnt;
            h = max(h, tr[p].mx);
        }
        if (type == 4) return left.cnt + right.cnt - maxCount;
        return left.sum + right.sum - maximum * (r - l + 1) - original;
    }
};

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    int n, q;
    cin >> n >> q;
    vector<ll> a(n + 1);
    for (int i = 1; i <= n; ++i) cin >> a[i];
    SegTree seg(n);
    seg.build(1, 1, n, a);
    while (q--) {
        int type, l, r;
        ll x;
        cin >> type >> l;
        if (type == 1) {
            cin >> x;
            seg.update(1, 1, n, l, l, x, true);
        } else {
            cin >> r;
            if (type <= 3) {
                cin >> x;
                seg.update(1, 1, n, l, r, x, type == 2);
            } else cout << seg.query(n, l, r, type) << '\n';
        }
    }
    return 0;
}
```
