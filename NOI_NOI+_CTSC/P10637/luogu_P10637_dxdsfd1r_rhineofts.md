给出一种不基于数据随机，也不需要历史和的做法。虽然这个做法与历史和做法本质可能相同，但是也算一个不同视角。

max 和 min 的处理是完全对称的，这里只讲 max。

首先刻画区间 max。对于每个 $a_i$，我们用单调栈求出以 $a_i$ 为最大值的极长区间。设上一个比 $a_i$ 大的数为 $a_j$，下一个**大于等于** $a_i$ 的数为 $a_k$，则所有左端点在 $[j+1,i]$，右端点为 $[i,k-1]$ 的区间都是合法的。注意这里为了保证**一个区间只被统计到一次**，两个端点的限制不完全相同，如果一个序列有重复元素，我们必须这么做。一个理解方式是我们人为规定先出现的数比后出现的同一种数要大，得到一个严格全序。

把上面的东西刻画到二维平面上。一个点 $(l,r)$ 表示 $[l,r]$ 这个区间。

我们相当于有 $N$ 个矩形，所有满足 $1\le l\le r\le N$ 的点都被这些矩形覆盖且恰好覆盖一次。而其他点则没有被这些矩形覆盖到。每个矩形有个权值。一个点的权值为覆盖它的矩形的权值，如果没有为 $0$。

而我们的查询操作就是在上面的矩形加操作进行完之后，问一个矩形内整点的点权和。

这个问题是很经典的，做法是扫描线。

首先我们将 4-side 矩形加，矩形求和都差分成 3-side 矩形加，矩形求和，如图：

![](https://cdn.luogu.com.cn/upload/image_hosting/qj2n54fh.png)

在扫描线移动的维上，修改是后缀加，查询是前缀求和。

回顾一下如何**用树状数组实现区间加区间求和**。我们现在有支持单点加前缀求和的树状数组，我们可以用两个这样的树状数组实现后缀加前缀求和：考查在 $[x,n]$ 后缀加 $t$ 对 $[1,p]$ 的前缀求和的贡献 $(p-x+1)t$，把它拆成两部分：$(p+1)t, -xt$。那么我们只需要用两个树状数组分别维护 $\sum t, \sum xt$。

对于这个题，可以发现**我们要做和能做的事情和上面完全一致**！我们在扫描线上能做的修改与查询就是单点加与前缀求和，与序列上的树状数组一致。因此我们扫描线上维护两个线段树，套用上面的方法即可。

```c++
const int N = 1e5 + 10;
int a[N];
int stk[N], top, lst[N], nxt[N];
const int n = 1e5;
int ql[N], qr[N], qx[N], qy[N];
struct qry { // 查询
    int l, r, x, id, sgn;
} qwq[N * 2];
struct upd { // 修改
    int l, r, x, val;
} owo[N * 2];
i64 ans[N];
void init() {
    const int mod = 1e9;
    long long fst = 1023, sec = 1025;
    for (int i = 1; i <= 100000; i++) {
        a[i] = fst ^ sec;
        fst = fst * 1023 % mod;
        sec = sec * 1025 % mod;
    }
}
struct seg {
    #define ls (u << 1)
    #define rs (u << 1 | 1)
    #define mid ((l + r) >> 1)
    i64 w[N << 2], tag[N << 2];
    void clear() {
        memset(w, 0, sizeof w);
        memset(tag, 0, sizeof tag);
    }
    void pushup(int u) {
        w[u] = w[ls] + w[rs];
    }
    void apply(int u, i64 x, int len) {
        w[u] += 1LL * len * x;
        tag[u] += x;
    }
    void pushdown(int u, int len) {
        if (tag[u]) {
            apply(ls, tag[u], len - len / 2);
            apply(rs, tag[u], len / 2);
            tag[u] = 0;
        }
    }
    void modify(int u, int l, int r, int ql, int qr, i64 x) {
        if (ql <= l && r <= qr) {
            apply(u, x, r - l + 1); return;
        }
        if (qr < l || r < ql) return;
        pushdown(u, r - l + 1);
        modify(ls, l, mid, ql, qr, x), modify(rs, mid + 1, r, ql, qr, x);
        pushup(u);
    }
    i64 query(int u, int l, int r, int ql, int qr) {
        if (ql <= l && r <= qr) return w[u];
        if (qr < l || r < ql) return 0LL;
        pushdown(u, r - l + 1);
        return query(ls, l, mid, ql, qr) + query(rs, mid + 1, r, ql, qr);
    }
    void modify(int l, int r, i64 x) {
        modify(1, 1, n, l, r, x);
    }
    i64 query(int l, int r) {
        return query(1, 1, n, l, r);
    }
} K, B; // K 维护 sum p*x, B 维护 sum x，贡献是一次函数关系
int Q;
void solve() {
    K.clear(); B.clear();
    top = 0; stk[0] = 0;
    F (i, 1, n) {
        while (top && a[stk[top]] <= a[i]) top--;
        lst[i] = stk[top] + 1;
        stk[++top] = i;
    }
    top = 0; stk[0] = n + 1;
    DF (i, n, 1) {
        while (top && a[stk[top]] < a[i]) top--; // 一侧小于号，一侧小于等于号
        nxt[i] = stk[top] - 1;
        stk[++top] = i;
    }
    F (i, 1, n) {
        owo[i * 2 - 1] = {lst[i], i, i, a[i]};
        owo[i * 2] = {lst[i], i, nxt[i] + 1, -a[i]};
    }
    sort(owo + 1, owo + 1 + 2 * n, [&](auto& l, auto& r) {
        return l.x < r.x;
    });
    int j = 1;
    F (i, 1, 2 * Q) {
        while (j <= 2 * n && owo[j].x <= qwq[i].x) {
            auto [l, r, x, val] = owo[j];
            K.modify(l, r, -1LL * x * val);
            B.modify(l, r, val);
            j++;
        }
        auto [l, r, x, id, sgn] = qwq[i];
        ans[id] += sgn * ((x + 1) * B.query(l, r) + K.query(l, r));
    }
}
int main() { setIO();
    init();
    cin >> Q;
    F (i, 1, Q) {
        cin >> ql[i] >> qr[i] >> qx[i] >> qy[i];
        qwq[i * 2 - 1] = {ql[i], qr[i], qx[i] - 1, i, -1};
        qwq[i * 2] = {ql[i], qr[i], qy[i], i, 1};
    }
    sort(qwq + 1, qwq + 1 + 2 * Q, [&](auto& l, auto& r) {
        return l.x < r.x;
    });
    solve();
    F (i, 1, n) a[i] = -a[i];
    solve();
    F (i, 1, Q) {
        cout << ans[i] << "\n";
    }
    return 0;
}
```

也可以把线段树换成两个树状数组，实测能快一倍：

```c++
auto lb = [](int x) {
    return x & -x;
};
struct bit {
    i64 t[N];
    void add(int p, i64 x) {
        while (p <= n + 1) t[p] += x, p += lb(p);
    }
    i64 query(int p) {
        i64 res = 0;
        while (p) res += t[p], p -= lb(p);
        return res;
    }
    void clear() {
        memset(t, 0, sizeof t);
    }
};
struct seg {
    bit K, B;
    void clear() {
        K.clear(); B.clear();
    }
    void add(int p, i64 x) {
        K.add(p, -1LL * p * x);
        B.add(p, x);
    }
    i64 query(int p) {
        return 1LL * (p + 1) * B.query(p) + K.query(p);
    }
    void modify(int l, int r, i64 t) {
        add(l, t);
        add(r + 1, -t);
    }
    i64 query(int l, int r) {
        return query(r) - query(l - 1);
    }
} K, B;
```
