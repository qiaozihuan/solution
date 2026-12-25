## 题意

实现一个数据结构，维护一个数列，支持如下操作：

1. 区间赋值（推平）；
2. 区间加等差数列；
3. 插入单个元素；
4. 区间求和。

## 题解

考虑使用 Splay。假定你已了解 Splay 基础。

下面分别讨论四种操作的实现。

### 区间赋值

对于目标区间 $[l, r]$，将下标 $l - 1$ 的节点旋到根，$r + 1$ 旋到 $l - 1$ 的（右）儿子。

此时 $r + 1$ 的左儿子即是区间 $[l, r]$ 的根节点，打推平标记即可（`vas`）。

### 区间加等差数列

取目标区间的方法同上。

考虑维护加上的等差数列的首项（`bgv`）和公差（`stp`）。这两者都是可加的。

对于区间的根节点，其点值应当加上 $bgv + stp \times size_{lson}$。

下传时，右儿子的首项增量为 $bgv + stp \times (size_{lson} + 1)$。

### 插入单个元素

将下标 $C - 1$ 的节点旋根，$C$ 旋到 $C - 1$ 的（右）儿子。

新建节点维护插入的值，作为 $C$ 的左儿子即可。

### 区间求和

略去。

## 代码

注意，题目中的 $A_i$ 等于代码实现中的 $a_{i + 1}$。

```cpp
#define rep(i, st, ed) for (int i = (st), _##i = (ed); i <= _##i; ++i)

constexpr int N = 2e5 + 5;

int n, m, op, a[N];

namespace SPLAY {
    #define ls(x) ch[x][0]
    #define rs(x) ch[x][1]

    int root, tot, ch[N][2], fa[N], siz[N];
    ll val[N], sum[N], vas[N], bgv[N], stp[N];
    bitset<N> ass;  // if has assign tag

    bool dir(int x) { return x == rs(fa[x]); }

    void pushup(int x) {
        siz[x] = siz[ls(x)] + 1 + siz[rs(x)];
        sum[x] = sum[ls(x)] + val[x] + sum[rs(x)];
    }

    void mAss(int x, ll v) {
        ass.set(x);
        val[x] = v;
        sum[x] = v * siz[x];
        vas[x] = v;
        bgv[x] = stp[x] = 0;   
    }

    void mAdd(int x, ll tbgv, ll tstp) {
        val[x] += tbgv + tstp * siz[ls(x)];
        sum[x] += tbgv * siz[x] + tstp * (siz[x] - 1) * siz[x] / 2;
        bgv[x] += tbgv; stp[x] += tstp;
    }

    void pushdown(int x) {
        if (ass[x]) {
            if (ls(x)) mAss(ls(x), vas[x]);
            if (rs(x)) mAss(rs(x), vas[x]);
            ass.reset(x);
        }
        if (bgv[x] || stp[x]) {
            if (ls(x)) mAdd(ls(x), bgv[x], stp[x]);
            if (rs(x)) mAdd(rs(x), bgv[x] + stp[x] * (siz[ls(x)] + 1), stp[x]);
            bgv[x] = stp[x] = 0;
        }
    }

    int build(int l, int r, int tfa) {
        if (l > r) return 0;
        int x = ++tot, mid = (l + r) / 2;
        val[x] = a[mid]; siz[x] = 1; fa[x] = tfa;
        ls(x) = build(l, mid - 1, x);
        rs(x) = build(mid + 1, r, x);
        pushup(x);
        return x;
    }

    void rotate(int x) {
        int y = fa[x], z = fa[y]; bool r = dir(x);
        ch[y][r] = ch[x][!r]; ch[x][!r] = y;
        if (z) ch[z][dir(y)] = x;
        if (ch[y][r]) fa[ch[y][r]] = y;
        fa[y] = x; fa[x] = z;
        pushup(y); pushup(x);
    }

    void splay(int x, int tgt) {
        for (; fa[x] != tgt; rotate(x))
            if (fa[fa[x]] != tgt)
                rotate(dir(x) ^ dir(fa[x]) ? x : fa[x]);
        if (!tgt) root = x;
    }

    int kthMinNode(int k) {
        int x = root;
        for (;;) {
            pushdown(x);
            if (ls(x) && k <= siz[ls(x)]) x = ls(x);
            else {
                k -= siz[ls(x)] + 1;
                if (k <= 0) return x;
                x = rs(x);
            }
        }
    }

    void getSeg(int lx, int rx) { splay(lx, 0); splay(rx, lx); }

    void assign() {
        int lp, rp, lx, rx; ll v;
        read(lp, rp, v);
        getSeg(lx = kthMinNode(lp), rx = kthMinNode(rp + 2));
        mAss(ls(rx), v);
        pushup(rx); pushup(lx);
    }

    void arithm() { // Arithmetic sequence
        int lp, rp, lx, rx; ll v;
        read(lp, rp, v);
        getSeg(lx = kthMinNode(lp), rx = kthMinNode(rp + 2));
        mAdd(ls(rx), v, v);
        pushup(rx); pushup(lx);
    }

    void insert() {
        int lp, lx, rx, nn; ll v;
        read(lp, v);
        getSeg(lx = kthMinNode(lp), rx = kthMinNode(lp + 1));
        nn = ls(rx) = ++tot;
        val[nn] = sum[nn] = v;
        siz[nn] = 1;
        fa[nn] = rx;
        pushup(rx); pushup(lx);
    }

    void getSum() {
        int lp, rp, rx;
        read(lp, rp);
        getSeg(kthMinNode(lp), rx = kthMinNode(rp + 2));
        printf("%lld\n", sum[ls(rx)]);
    }
} using namespace SPLAY;

int main() {
    read(n, m);
    rep(i, 2, n + 1) read(a[i]);
    root = build(1, n + 2, 0);
    rep(lol, 1, m) switch (read(op), op) {
    case 1: assign(); break;
    case 2: arithm(); break;
    case 3: insert(); break;
    case 4: getSum(); break;
    }
    return 0;
}

int main() { return SLV::main(); }
```
