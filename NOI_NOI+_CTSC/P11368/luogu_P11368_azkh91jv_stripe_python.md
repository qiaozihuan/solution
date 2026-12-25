> 维护两个长为 $n$ 的序列 $a_i,b_i$，初始全为 $0$，支持 $q$ 次操作，给定 $x,v$，令 $a_x \gets v$，对 $k=1,2,\cdots,n$ 令 $b_k \gets b_k+\max \limits_{i=1}^k a_i$，查询 $\sum \limits_{i=1}^x b_i$。
>
> $n,q \le 10^6$，2.5 秒，512 MB。

对着题意做需要单侧递归线段树维护历史和，复杂度 2log 无法通过。

转 $i-t$ 二维平面分析，则 $a_i$ 是关于 $t$ 的分段常函数，段数总和 $\le n+q$。每个线段对开口向上的 3-side 矩形 chkmax，询问是 2-side 矩形求和。

对 $i$ 轴扫描线，数据结构维护时间轴。扫描线每次移动时，更新历史和拼出询问答案，故我们需要区间 chkmax，更新历史和，查询前缀历史和。

![](https://cdn.luogu.com.cn/upload/image_hosting/pynv047q.webp)

可以用 SegBeats 配合历史和半群。我们用向量—矩阵法构造半群，信息设计为 $\begin{bmatrix} \sum a_i \\ H \\ \text{len}\end{bmatrix}$，其中 $H$ 是历史和，$\text{len}$ 是区间长。信息合并是对位加，修改操作为：

- 区间 $+v$：$\begin{bmatrix} \sum (a_i+v) \\ H \\ \text{len}\end{bmatrix}=\begin{bmatrix} 1 & 0 & v \\ 0 & 1 & 0\\ 0 & 0 & 1\end{bmatrix}\begin{bmatrix} \sum a_i \\ H \\ \text{len}\end{bmatrix} $。
- 更新历史和：$\begin{bmatrix} \sum a_i \\ H+\sum a_i \\ \text{len}\end{bmatrix}=\begin{bmatrix} 1 & 0 & 0 \\ 1 & 1 & 0\\ 0 & 0 & 1\end{bmatrix}\begin{bmatrix} \sum a_i \\ H \\ \text{len}\end{bmatrix} $。

标记复合是矩阵乘法。进行半群优化，只维护 $\begin{bmatrix} 1 & 0 & A \\ B & 1 & C\\ 0 & 0 & 1\end{bmatrix}$ 形式的标记即可。

现在将半群套用到 SegBeats 上。将标记分成两类，专门作用于最小值和非最小值，标记下传时对最小值和严格次小值分别处理即可。

视 $n,q$ 同阶复杂度 $O(n \log n)$。下面的代码可以在 QOJ 通过，LG 上需要一些奇异搞笑的卡常才能通过。

```cpp line-numbers
const int N = 1e6 + 5, inf = 1e9;
int n, q; i64 ans[N];
vector<pair<int, int>> P[N];
vector<int> Q[N];  

using tag_t = tuple<i64, i64, i64>;
const tag_t I = {0, 0, 0};
tag_t operator* (const tag_t& u, const tag_t& v) {
    auto [a1, b1, c1] = u; auto [a2, b2, c2] = v;
    return {a1 + a2, b1 + b2, b1 * a2 + c1 + c2};
}
struct segtree {
    #define ls (rt << 1)
    #define rs (rt << 1 | 1)
    int mn[4*N], mn2[4*N], cnt[4*N];
    i64 sum[4*N], his[4*N];
    tag_t tg1[4*N], tg2[4*N];
    void pushup(int rt) {
        sum[rt] = sum[ls] + sum[rs], his[rt] = his[ls] + his[rs];
        if (mn[ls] == mn[rs]) mn[rt] = mn[ls], mn2[rt] = min(mn2[ls], mn2[rs]), cnt[rt] = cnt[ls] + cnt[rs];
        else if (mn[ls] < mn[rs]) mn[rt] = mn[ls], mn2[rt] = min(mn[rs], mn2[ls]), cnt[rt] = cnt[ls];
        else mn[rt] = mn[rs], mn2[rt] = min(mn[ls], mn2[rs]), cnt[rt] = cnt[rs];
    }
    void apply(int rt, int len, const tag_t& t1, const tag_t& t2) {
        auto [a1, b1, c1] = t1; auto [a2, b2, c2] = t2;
        i64 s1 = 1LL * mn[rt] * cnt[rt], s2 = sum[rt] - s1;
        sum[rt] += a1 * cnt[rt] + a2 * (len - cnt[rt]);
        his[rt] += s1 * b1 + cnt[rt] * c1 + s2 * b2 + (len - cnt[rt]) * c2;
        mn[rt] += a1, mn2[rt] += a2;
        tg1[rt] = t1 * tg1[rt], tg2[rt] = t2 * tg2[rt];
    }
    void pushdown(int rt, int ln, int rn) {
        if (tg1[rt] == I && tg2[rt] == I) return;
        int x = min(mn[ls], mn[rs]);
        if (mn[ls] == x) apply(ls, ln, tg1[rt], tg2[rt]);
        else apply(ls, ln, tg2[rt], tg2[rt]);
        if (mn[rs] == x) apply(rs, rn, tg1[rt], tg2[rt]);
        else apply(rs, rn, tg2[rt], tg2[rt]);
        tg1[rt] = tg2[rt] = I;
    }
    void build(int l = 0, int r = q, int rt = 1) {
        if (l == r) return mn2[rt] = inf, cnt[rt] = 1, void();
        int mid = (l + r) >> 1;
        build(l, mid, ls), build(mid + 1, r, rs), pushup(rt);
    }
    void change(int tl, int tr, int c, int l = 0, int r = q, int rt = 1) {
        if (c <= mn[rt]) return;
        if (tl <= l && r <= tr && c < mn2[rt]) return apply(rt, r-l+1, {c - mn[rt], 0, 0}, I), void();
        int mid = (l + r) >> 1; pushdown(rt, mid-l+1, r-mid);
        if (tl <= mid) change(tl, tr, c, l, mid, ls);
        if (tr > mid) change(tl, tr, c, mid + 1, r, rs);
        pushup(rt);
    }
    void update() {
        apply(1, q+1, {0, 1, 0}, {0, 1, 0});
    }
    i64 ask(int tl, int tr, int l = 0, int r = q, int rt = 1) {
        if (tl <= l && r <= tr) return his[rt];
        int mid = (l + r) >> 1; pushdown(rt, mid-l+1, r-mid);
        if (tl <= mid && mid < tr) return ask(tl, tr, l, mid, ls) + ask(tl, tr, mid + 1, r, rs);
        return tl <= mid ? ask(tl, tr, l, mid, ls) : ask(tl, tr, mid + 1, r, rs);
    }
} T;

void _main() {
    read(n, q);
    for (int i = 1; i <= n; i++) P[i].emplace_back(0, 0);
    for (int i = 1, x, v; i <= q; i++) {
        read(x, v);
        P[x].emplace_back(i, v);
        Q[x].emplace_back(i);
    }
    T.build();
    for (int i = 1; i <= n; i++) {
        int len = P[i].size();
        for (int j = 0; j < len; j++) {
            auto [l, v] = P[i][j]; 
            int r = j+1 < len ? P[i][j+1].fi - 1 : q;
            T.change(l, r, v);
        }
        T.update();
        for (int t : Q[i]) ans[t] = T.ask(0, t); 
    }
    for (int i = 1; i <= q; i++) writeln(ans[i]);
} 
```
