感觉我这个做法得升紫，太难写了。

我们先解决不构造方案的版本，即 [ARC136C](https://www.luogu.com.cn/problem/AT_arc136_c)。

用环上差分刻画操作。设 $d_i=a_i-a_{i-1}$，特别地 $d_1=a_1-a_n$。

注意到积木大赛的结论 $D=\dfrac{1}{2} \sum \limits_{i=1}^n |d_i|$，这是答案的一个下界，因为一次操作至多让 $D$ 减去 $1$，而目标是 $D \gets 0$。

但是由于环的特殊结构，只考虑 $D$ 会导致存在 $a_i >0$，如样例 #3。注意到另外一个下界：$M=\max \limits_{i=1}^n a_i$。

观察到，当环中存在 $0$ 时，必有 $M<D$。因为 $D \ge \max \limits_{i=1}^n a_i-\min \limits_{i=1}^n a_i $，后一项为 $0$ 时 $D \ge M$，矛盾。

下面的充分性证明可能比较抽象，建议自己举一些例子来理解。

- 当 $M=D$ 时，环中不存在 $0$，选择一个最小的包含了所有最大值的区间即可令 $M \gets M-1,D \gets D-1$。
- 当 $M > D$ 时，环中不存在 $0$，对整环操作即可令 $M \gets M-1$，$D$ 至多减去 $1$。可以规约到 $M=D$ 的情况。
- 当 $M < D$ 时，选择一个全为最大值的极长区间，则 $D \gets D-1$，$M$ 至多减去 $1$。同样规约到 $M=D$ 的情况。

因此，我们证明了答案为 $\max(M,D)$ 的充分性。

接下来我们开始构造方案。由于我比较魔怔，自然想到用线段树来维护环上的最大值结构。

- 对于 $M<D$：
  - 我们需要找到一个全为最大值的极长区间，故线段树需要维护最大值、最大值的出现位置。   
  - 同时还需要记录最小值，这样我们可以从最左位置出发跑线段树二分，找到极长区间的右端点。    
  - 注意处理跨过 $1$ 号点的情况，做一个反方向的线段树二分即可。

- 对于 $M=D$：
   - 我们还需记录这个“最小的包含了所有最大值的区间”，称这个结构为一个 Gap。
  - 需记录 Gap 最长长度及左右端点。
  - 在讨论 Gap 的形态时，需要区分 Gap 是否跨过 $1$ 号点。

综上，我们用线段树维护七个值：最大值、最小值、最大值的最左 / 最右出现位置、Gap 最长长度、Gap 左右端点。这些信息都具有可加性，简单讨论即可。

三种情况中也需要一定讨论。最终复杂度为 $O(n \log n)$。

实现细节较多。我自己写了两周调不出来，让 Gemini 写了一下两发过了，彻底怒了。

```cpp
#define int long long
const int N = 2e5 + 5;
int n, a[N];

struct node {
    int mx, mn, lm, rm, gap, lg, rg;
};
node operator+ (const node& a, const node& b) {
    if (a.mx > b.mx) return node{a.mx, min(a.mn, b.mn), a.lm, a.rm, a.gap, a.lg, a.rg};
    if (a.mx < b.mx) return node{b.mx, min(a.mn, b.mn), b.lm, b.rm, b.gap, b.lg, b.rg};
    node res{a.mx, min(a.mn, b.mn), a.lm, b.rm, -1, -1, -1};
    int d = b.lm - a.rm; 
    if (a.gap >= max(b.gap, d)) res.gap = a.gap, res.lg = a.lg, res.rg = a.rg;
    else if (b.gap >= max(a.gap, d)) res.gap = b.gap, res.lg = b.lg, res.rg = b.rg;
    else res.gap = d, res.lg = a.rm, res.rg = b.lm;
    return res;
}
struct segtree {
#define ls (rt << 1)
#define rs (rt << 1 | 1)
    node val[N << 2]; int tag[N << 2];
    void pushup(int rt) {val[rt] = val[ls] + val[rs];}
    void apply(int rt, int c) {val[rt].mx += c, val[rt].mn += c, tag[rt] += c;} 
    void pushdown(int rt) {
        if (!tag[rt]) return;
        apply(ls, tag[rt]), apply(rs, tag[rt]), tag[rt] = 0;
    }
    void build(int l = 1, int r = n, int rt = 1) {
        if (l == r) return val[rt] = node{a[l], a[l], l, l, 0, -1, -1}, void();
        int mid = (l + r) >> 1;
        build(l, mid, ls), build(mid + 1, r, rs), pushup(rt);
    }
    void change(int tl, int tr, int c, int l = 1, int r = n, int rt = 1) {
        if (tl <= l && r <= tr) return apply(rt, c), void();
        pushdown(rt);
        int mid = (l + r) >> 1;
        if (tl <= mid) change(tl, tr, c, l, mid, ls);
        if (tr > mid) change(tl, tr, c, mid + 1, r, rs);
        pushup(rt);
    }
    int qval(int x, int l = 1, int r = n, int rt = 1) {
        if (l == r) return val[rt].mx;
        pushdown(rt);
        int mid = (l + r) >> 1;
        return x <= mid ? qval(x, l, mid, ls) : qval(x, mid + 1, r, rs);
    }
    int qleft(int tl, int tr, int c, int l = 1, int r = n, int rt = 1) {
        if (val[rt].mn >= c) return -1;
        if (l == r) return l;
        pushdown(rt);
        int mid = (l + r) >> 1, res = -1;
        if (tl <= mid) res = qleft(tl, tr, c, l, mid, ls);
        if (res != -1) return res;
        return tr > mid ? qleft(tl, tr, c, mid + 1, r, rs) : -1;
    }
    int qright(int tl, int tr, int c, int l = 1, int r = n, int rt = 1) {
        if (val[rt].mn >= c) return -1;
        if (l == r) return l;
        pushdown(rt);
        int mid = (l + r) >> 1, res = -1;
        if (tr > mid) res = qright(tl, tr, c, mid + 1, r, rs);
        if (res != -1) return res;
        return tl <= mid ? qright(tl, tr, c, l, mid, ls) : -1;
    }
    node all() {return val[1];}
} sgt;

void A(int l, int r) {
    cout << l << ' ' << r << '\n';
	if (l <= r) sgt.change(l, r, -1);
	else sgt.change(l, n, -1), sgt.change(1, r, -1);
}

void _main() {
    cin >> n;
    for (int i = 1; i <= n; i++) cin >> a[i];
    int M = *max_element(a + 1, a + n + 1), D = abs(a[1] - a[n]);
    for (int i = 2; i <= n; i++) D += abs(a[i] - a[i - 1]);
    D /= 2, cout << max(M, D) << '\n';
    if (max(M, D) > 2e5) return;
    sgt.build();
    while (M > D) A(1, n), M--;
    while (D > M) {
        int l = sgt.all().lm, ed = sgt.qleft(l, n, M), r = ed == -1 ? n : ed - 1;
        if (l == 1 && sgt.qval(n) == M) A(sgt.qright(1, n, M) + 1, r);
        else A(l, r);
        D--, M = sgt.all().mx;
    }
    while (D--) {
        int igap = sgt.all().gap, ogap = n - sgt.all().rm + sgt.all().lm;
        if (ogap >= igap) A(sgt.all().lm, sgt.all().rm);
        else A(sgt.all().rg, sgt.all().lg);
    }
} 
```
