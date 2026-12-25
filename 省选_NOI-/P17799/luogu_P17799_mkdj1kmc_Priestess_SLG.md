Official Solution.

~~[题目背景来源](https://transky.mtf.wiki/04/593)。~~

记左括号 `(` 的权值为 $1$，右括号 `)` 的权值为 $-1$。求出括号序列权值的前缀和 $pre_i$，则 $u,v$（$u<v$）两个点之间有一条边当且仅当 $pre_{u-1}=pre_v$ 且 $\min\limits_{j=u}^v pre_j\ge pre_{u-1}$。

直接建图可以做到 $O(n^3)$ 求图上两点最短路，用一些手法可以将时间复杂度优化到 $O(n^2)$。

但是建图看着就没什么前途，因此考虑挖掘图的特殊结构。套路地把前缀和刻画成折线的形式，折线的端点坐标就是 $(i,pre_i)$。对每个位置 $i$ 只关心这条线段对应的较低端点，即：

+ 若 $s_i$ 是左括号，则其较低端点就是 $(i-1,pre_{i-1})$。
+ 若 $s_i$ 是右括号，则其较低端点就是 $(i,pre_i)$。

记 $i$ 位置对应的较低端点坐标为 $(x_i,y_i)$。

首先需要判断一个点是否为孤立点。

若 $s_i$ 是左括号，则它不是孤立点，当且仅当 $\min\limits_{j=i}^n pre_j\le y_i$。也就是在它后面，前缀和能够重新回到高度 $y_i$。
若 $s_i$ 是右括号，则它不是孤立点，当且仅当 $\min\limits_{j=0}^{i-1}pre_j\le y_i$。也就是在它前面，前缀和曾经到达过高度 $y_i$。

然后考虑怎么判定 $u,v$（$u<v$）两个点是否在 $G$ 上连通。其必须同时满足下面三个条件：

+ $u,v$ 都不是孤立点。
+ $y_u=y_v$，即其低端高度相等。
+ $\min\limits_{j=u}^v pre_j\ge y_u$。

可以简单证明这也是 $u,v$ 两个点在图上连通的充要条件。

然后考虑求 $u,v$ 两点间的最短路长度。若 $u=v$，答案显然为 $0$。下面假设 $u<v$ 且 $u,v$ 已经连通，对最短路长度进行分类讨论：

$u$ 是左括号，且 $v$ 是右括号：此时 $u,v$ 两点之间有边相连，最短路长度就是 $1$。
$u,v$ 同时是左括号或同时是右括号：此时必然可以找到一个类型和这两个括号不同的位置 $w$，满足 $u,w$ 和 $v,w$ 之间都有边相连，因此可以先从 $u$ 移动到 $w$，再移动到 $v$，最短路长度就是 $2$。
$u$ 是右括号，$v$ 是左括号：此时可以在 $u$ 左侧找到一个点 $x$，满足 $x,u$ 之间有边相连；再在 $v$ 右侧找到一个点 $y$，满足 $v,y$ 之间有边相连。同时 $x,y$ 两点间也一定有边相连，因此最短路长度就是 $3$。

上面的分类讨论涵盖了所有连通的情况，因此不会出现最短路长度超过 $3$ 的情况。若两个点不连通，则答案为 $-1$。

如果没有区间括号反转操作，可以直接用 ST 表维护区间最小值，然后模拟上述流程分类讨论，做到 $O(n\log n+Q)$ 的时间复杂度。

对于反转 $[l,r]$ 区间内括号的操作，$pre$ 数组信息的变化需要分段讨论：

+ $i<l$：操作前后 $pre_i$ 的值不会变化。
+ $l\le i\le r$：操作后 $pre_i$ 的值会变为 $2pre_{l-1}-pre_i$。
+ $i>r$：操作后 $pre_i$ 的值会变为 $pre_i+2(pre_{l-1}-pre_r)$。

容易想到用线段树维护 $pre$ 数组的信息，需要支持区间求最值、区间加和区间乘 $-1$ 三个操作，直接维护即可做到 $O(n+Q\log n)$ 的时间复杂度解决问题。

:::success[代码实现]
```cpp line-numbers
namespace lowspeed_song {

char s[N];

inline void init() {
}

int pre[N];

struct Node {
    int l, r, mi, mx, add, mul;
    inline void init(int p) { l = r = p, mi = mx = pre[p], add = 0, mul = 1; }
    inline void push(int Add, int Mul) {
        if (Mul == 1) mi += Add, mx += Add;
        else {
            int tmp = mi;
            mi = -mx + Add, mx = -tmp + Add;
        }
        add = add * Mul + Add;
        mul *= Mul;
    }
} tree[N << 2];

inline Node operator+(const Node &l, const Node &r) {
    return {l.l, r.r, min(l.mi, r.mi), max(l.mx, r.mx), 0, 1};
}

inline void build(int l, int r, int rt) {
    if (l == r) return tree[rt].init(l);
    int mid = l + r >> 1;
    build(l, mid, rt << 1), build(mid + 1, r, rt << 1 | 1);
    tree[rt] = tree[rt << 1] + tree[rt << 1 | 1];
}

inline void pushdown(int rt) {
    if (tree[rt].add || tree[rt].mul != 1) {
        tree[rt << 1].push(tree[rt].add, tree[rt].mul);
        tree[rt << 1 | 1].push(tree[rt].add, tree[rt].mul);
        tree[rt].add = 0, tree[rt].mul = 1;
    }
}

inline void mdf(int rt, int ll, int rr, int v) {
    int &l = tree[rt].l, &r = tree[rt].r;
    if (ll <= l && r <= rr) return tree[rt].push(v, 1);
    int mid = l + r >> 1; pushdown(rt);
    if (ll <= mid) mdf(rt << 1, ll, rr, v);
    if (mid < rr) mdf(rt << 1 | 1, ll, rr, v);
    tree[rt] = tree[rt << 1] + tree[rt << 1 | 1];
}

inline void flp(int rt, int ll, int rr) {
    int &l = tree[rt].l, &r = tree[rt].r;
    if (ll <= l && r <= rr) return tree[rt].push(0, -1);
    int mid = l + r >> 1; pushdown(rt);
    if (ll <= mid) flp(rt << 1, ll, rr);
    if (mid < rr) flp(rt << 1 | 1, ll, rr);
    tree[rt] = tree[rt << 1] + tree[rt << 1 | 1];
}

inline int qry(int rt, int pos) {
    int &l = tree[rt].l, &r = tree[rt].r;
    if (l == r) return tree[rt].mi;
    int mid = l + r >> 1; pushdown(rt);
    return qry((pos <= mid) ? (rt << 1) : (rt << 1 | 1), pos);
}

inline int qry(int rt, int ll, int rr) {
    int &l = tree[rt].l, &r = tree[rt].r;
    if (ll <= l && r <= rr) return tree[rt].mi;
    int mid = l + r >> 1, mi = 1e9; pushdown(rt);
    if (ll <= mid) mi = qry(rt << 1, ll, rr);
    if (mid < rr) mi = min(mi, qry(rt << 1 | 1, ll, rr));
    return mi;
}

inline void sol() {
    int n, q; cin >> n >> q;
    scanf("%s", s + 1);
    for (int i = 1; i <= n; ++i) {
        pre[i] = pre[i - 1];
        if (s[i] == '(') ++pre[i];
        else --pre[i];
    }
    build(0, n, 1);
    while (q--) {
        int o; cin >> o;
        if (o == 1) {
            int l, r; cin >> l >> r;
            int L = qry(1, l - 1, l - 1), R = qry(1, r, r);
            flp(1, l, r), mdf(1, l, r, 2 * L);
            if (r < n) mdf(1, r + 1, n, 2 * (L - R));
        } else {
            int x, y; cin >> x >> y;
            if (x == y) { cout << 0 << '\n'; continue; }
            int l1 = qry(1, x - 1), l2 = qry(1, x);
            int r1 = qry(1, y - 1), r2 = qry(1, y);
            if (min(l1, l2) != min(r1, r2)) { cout << -1 << '\n'; continue; }
            if (l1 < l2) {
                if (qry(1, x, n) > l1) { cout << -1 << '\n'; continue; }
            } else {
                if (qry(1, 0, x - 1) > l2) { cout << -1 << '\n'; continue; }
            }
            if (r1 < r2) {
                if (qry(1, y, n) > r1) { cout << -1 << '\n'; continue; }
            } else {
                if (qry(1, 0, y - 1) > r2) { cout << -1 << '\n'; continue; }
            }
            int pos1 = x, pos2 = y;
            if (l1 < l2) pos1 = x - 1;
            if (r1 < r2) pos2 = y - 1;
            if (pos1 > pos2) swap(pos1, pos2);
            if (qry(1, pos1, pos2) < min(l1, l2)) { cout << -1 << '\n'; continue; }
            int ty1 = 0, ty2 = 0;
            if (l1 > l2) ty1 = 1;
            if (r1 > r2) ty2 = 1;
            if (ty1 == ty2) cout << 2 << '\n';
            else {
                int L = x, R = x;
                if (ty1) L = y;
                if (ty2) R = y;
                if (L < R) cout << 1 << '\n';
                else cout << 3 << '\n';
            }
        }
    }
}


} // namespace lowspeed_song
```
:::
