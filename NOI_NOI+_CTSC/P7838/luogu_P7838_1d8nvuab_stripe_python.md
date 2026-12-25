> 给定一个 $1 \sim 2n+1$ 的排列 $a_i$。你持有一个集合 $S$，初始为空集。对 $a$ 进行 $n+1$ 轮操作，第 $i$ 轮操作中：
>
> - 将当前正中央的数字取出，加入集合 $S$。
> - 若 $i \le n$，则任取一个数字将其删去。
>
> 操作完成后，$a$ 序列为空，且 $|S|=n+1$。
>
> 记 $S$ 的价值为满足 $T \subseteq S$ 且 $T$ 内元素构成公差为 $1$ 的等差数列的最大的 $|T|$。最大化 $S$ 的价值并输出。
>
> $n \le 2\times 10^5$，1 秒，250 MB。

先对操作进行转化。首先，$a_{n+1}$ 在第一轮必然加入 $S$。之后，我们得到了两个长为 $n$ 的序列 $L=[a_n,a_{n-1},\cdots,a_1], R=[a_{n+2},a_{n+3},\cdots,a_{2n+1}]$。

定义元素 $i$ 到中心的距离为 $d_i$。将操作描述为：在某侧序列删去一个元素，并使得另一侧序列中 $d_i$ 最小的元素 $i$ 加入 $S$。

考虑枚举 $T=[l,r]$，将 $T$ 内的元素记为 $1$，$T$ 外的元素记为 $0$。我们需要寻找 $T$ 合法的充要条件。

直观上，$T$ 合法的条件是所有 $1$ 都被归入 $S$。将一轮操作中，被删去的元素和加入 $S$ 的元素描述为一组匹配，从而：

- $L$ 中的 $1$ 被加入 $S$，必能匹配到 $R$ 侧的 $0$。
- $R$ 中的 $1$ 被加入 $S$，必能匹配到 $L$ 侧的 $0$。

考察 $L$ 中的一个 $1$，将其记作 $y$。令 $R$ 侧与 $y$ 匹配的 $0$ 为 $x$，则必有 $d_x \ge d_y$。建二分图 $G=(X,Y,E)$，对 $d_x \ge d_y$ 连边 $x \to y$，此处 $T$ 合法的条件被转化为 $G$ 存在 $Y$ 的完美匹配。由 Hall 定理进一步转化为
$$
\min_{W \subseteq Y}(|N(W)|-|W|) \ge 0
$$
分析知，上式取 $\min$ 的 $W$ 的形态必定是一段后缀。枚举后缀长度 $d$，记 $p_d$ 为 $L$ 中距离 $\ge d$ 的 $1$ 的数目，$q_d$ 为 $R$ 中距离 $\ge d$ 的 $1$ 的数目，则 $|W|=p_d,|N(W)|=n-d+1-q_d$。条件转化为
$$
n-d+1-q_d-p_d \ge 0 \iff p_d+q_d+d \le n+1
$$
其中 $p_d+q_d$ 的实际意义是：距离中心 $\ge d$ 的 $1$ 的数目。条件改写成
$$
\forall d \in [1,n], \sum_{i=l}^r [d_i \ge d]+d \le n+1
$$
对 $T$ 双指针，用线段树维护 $\sum\limits_{i=l}^r [d_i \ge d]+d$ 的全局 $\max$。具体地，线段树初始化为 $1,2,\cdots,n$，加入数值 $i$ 时对 $[1,d_i]$ 区间 $+1$，删去数值 $i$ 时对 $[1,d_i]$ 区间 $-1$ 即可。

复杂度 $O(n \log n)$。

```cpp line-numbers
const int N = 4e5 + 5;
int n, a[N], d[N];

struct segtree {
    #define ls (rt << 1)
    #define rs (rt << 1 | 1)
    int val[N << 2], tag[N << 2];
    void pushup(int rt) {val[rt] = max(val[ls], val[rs]);}
    void apply(int rt, int c) {val[rt] += c, tag[rt] += c;}
    void pushdown(int rt) {
        if (!tag[rt]) return;
        apply(ls, tag[rt]), apply(rs, tag[rt]), tag[rt] = 0;
    }
    void build(int l = 0, int r = n, int rt = 1) {
        if (l == r) return val[rt] = l, void();
        int mid = (l + r) >> 1;
        build(l, mid, ls), build(mid + 1, r, rs), pushup(rt);
    }
    void add(int tl, int tr, int c, int l = 0, int r = n, int rt = 1) {
        if (tl <= l && r <= tr) return apply(rt, c), void();
        int mid = (l + r) >> 1; pushdown(rt);
        if (tl <= mid) add(tl, tr, c, l, mid, ls);
        if (tr > mid) add(tl, tr, c, mid + 1, r, rs);
        pushup(rt);
    }
    int all() {return val[1];}
} T;
void add(int x) {T.add(1, d[x], 1);}
void del(int x) {T.add(1, d[x], -1);}

void _main() {
    cin >> n;
    for (int i = 1; i <= 2*n+1; i++) cin >> a[i];
    for (int i = 1; i <= n; i++) d[a[i]] = n+1 - i;
    for (int i = n+2; i <= 2*n+1; i++) d[a[i]] = i - (n+1);
    T.build(); int res = 0;
    for (int l = 1, r = 1; r <= 2*n+1; r++) {
        add(r);
        while (l <= r && T.all() > n+1) del(l++);
        chkmax(res, r - l + 1);
    } cout << res;
}
```
