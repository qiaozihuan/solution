该题解使用 ChatGPT 生成，已经通过测试数据评测验证。

# 题意简述

维护一列整数，支持区间加。每次询问给出一个区间，先将其中连续相等的数合并，再按原顺序取出局部极小值，判断它们是否严格递增。区间的首尾只与各自唯一的邻居比较。

# 思路

把查询区间拆成若干段时，每段内部已经确定的极小值可以直接保留。真正需要重新判断的是两段接起来的地方。例如，左段的末值原本只需要和左边比较，拼接以后还要和右段首值比较。如果两个端值相等，还需要先把它们的等值段合起来。线段树结点因此只维护**两边都有邻居**的局部极小值，首尾留到拼接时处理。

判断一段极小值是否严格递增，只需记住它是否为空、首末值以及它本身是否严格递增。将两个非空的极小值序列拼在一起，除了要求它们分别递增，还要检查前一段最后一个值是否小于后一段第一个值。这样就能在常数时间内按顺序拼接这些信息。

合并左段 $A$ 和右段 $B$ 时，比较 $A$ 的末值与 $B$ 的首值。若接缝上升，$A$ 的末值只在它左边是下降方向时才会成为新的内部极小值。若接缝下降，$B$ 的首值只在它右边是上升方向时才会成为新的内部极小值。若接缝相等，两边的等值段合成一段，恰在左边下降、右边上升时成为极小值。若一侧全相等，就没有该侧所需的邻居。新的极小值加在 $A$ 原有的极小值之后、$B$ 原有的极小值之前。

为了知道接缝两侧的方向，结点还要记录区间首末值和首末两个非零变化方向，上升记作 $1$，下降记作 $-1$，全相等时记作 $0$。合并时按 $A$ 内部、接缝、$B$ 内部的顺序寻找首末非零方向。对整段加上同一个数只会平移存储的数值，比较结果与方向都不变，可以打懒标记。询问合并出整段信息后，若首方向上升就在序列前面加入首值，若末方向下降就在后面加入末值，最后检查递增性。全相等的区间至多产生一个局部极小值，直接满足要求。

# 复杂度分析

建树耗时 $O(n)$，一次区间加或询问耗时 $O(\log n)$。共 $m$ 次操作，总时间复杂度为 $O(n+m\log n)$，空间复杂度为 $O(n)$。指数和懒标记均使用 64 位整数。

# 参考代码

```cpp
#include <bits/stdc++.h>
using namespace std;

using ll = long long;

struct Minima {
    ll first = 0, last = 0;
    bool empty = true, inc = true;

    void append(ll x) {
        if (empty) {
            first = x;
            empty = false;
        } else {
            inc &= last < x;
        }
        last = x;
    }
    void append(const Minima &b) {
        if (b.empty) return;
        append(b.first);
        inc &= b.inc;
        last = b.last;
    }
    void shift(ll d) {
        if (empty) return;
        first += d;
        last += d;
    }
};

struct Info {
    ll l = 0, r = 0;
    int firstDir = 0, lastDir = 0;
    Minima mid;
};

// 方向取自相邻的不同值，0 表示整段只有一种数值。
Info mergeInfo(const Info &a, const Info &b) {
    Info c;
    c.l = a.l;
    c.r = b.r;
    int dir = (b.l > a.r) - (b.l < a.r);
    c.firstDir = a.firstDir ? a.firstDir : (dir ? dir : b.firstDir);
    c.lastDir = b.lastDir ? b.lastDir : (dir ? dir : a.lastDir);
    c.mid = a.mid;
    if (dir > 0 && a.lastDir < 0) c.mid.append(a.r);
    if (dir < 0 && b.firstDir > 0) c.mid.append(b.l);
    if (dir == 0 && a.lastDir < 0 && b.firstDir > 0) c.mid.append(a.r);
    c.mid.append(b.mid);
    return c;
}

struct SegTree {
    vector<Info> tree;
    vector<ll> tag;

    explicit SegTree(int n) : tree(4 * n), tag(4 * n) {}

    void apply(int p, ll d) {
        tree[p].l += d;
        tree[p].r += d;
        tree[p].mid.shift(d);
        tag[p] += d;
    }
    void push(int p) {
        if (!tag[p]) return;
        apply(p * 2, tag[p]);
        apply(p * 2 + 1, tag[p]);
        tag[p] = 0;
    }
    void pull(int p) {
        tree[p] = mergeInfo(tree[p * 2], tree[p * 2 + 1]);
    }
    void build(int p, int l, int r, const vector<ll> &a) {
        if (l == r) {
            tree[p].l = tree[p].r = a[l];
            return;
        }
        int m = (l + r) / 2;
        build(p * 2, l, m, a);
        build(p * 2 + 1, m + 1, r, a);
        pull(p);
    }
    void add(int p, int l, int r, int ql, int qr, ll d) {
        if (ql <= l && r <= qr) {
            apply(p, d);
            return;
        }
        push(p);
        int m = (l + r) / 2;
        if (ql <= m) add(p * 2, l, m, ql, qr, d);
        if (m < qr) add(p * 2 + 1, m + 1, r, ql, qr, d);
        pull(p);
    }
    Info query(int p, int l, int r, int ql, int qr) {
        if (ql <= l && r <= qr) return tree[p];
        push(p);
        int m = (l + r) / 2;
        if (qr <= m) return query(p * 2, l, m, ql, qr);
        if (m < ql) return query(p * 2 + 1, m + 1, r, ql, qr);
        return mergeInfo(query(p * 2, l, m, ql, qr),
                         query(p * 2 + 1, m + 1, r, ql, qr));
    }
};

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n, m;
    cin >> n;
    vector<ll> a(n);
    for (ll &x : a) cin >> x;
    SegTree seg(n);
    seg.build(1, 0, n - 1, a);
    cin >> m;
    while (m--) {
        string op;
        int l, r;
        cin >> op >> l >> r;
        --l;
        --r;
        if (op == "update") {
            ll d;
            cin >> d;
            seg.add(1, 0, n - 1, l, r, d);
        } else {
            Info x = seg.query(1, 0, n - 1, l, r);
            Minima all;
            if (x.firstDir > 0) all.append(x.l);
            all.append(x.mid);
            if (x.lastDir < 0) all.append(x.r);
            cout << (all.inc ? "YES\n" : "NO\n");
        }
    }
}
```
