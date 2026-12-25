> 对序列 $a_1 \sim a_n$，将其视作 $(i,a_i)$ 的柱状图并从上方倒水，称这个过程为蓄水。
>
> 维护长为 $n$ 的序列 $a_i$，支持 $q$ 次操作：
>
> - 给定 $i,v$，令 $a_i \gets v$。
> - 给定 $l,r,v$，对 $i \in [l,r]$ 令 $a_i \gets v$。
> - 给定 $l,r,\delta$，对 $i \in [l,r]$ 令 $a_i \gets a_i+\delta$。
> - 给定 $l,r$，求 $[l,r]$ 未蓄水柱子数目。
> - 给定 $l,r$，求 $[l,r]$ 总蓄水量。
>
> $n,q \le 2\times 10^5$，4 秒，512 MB。

对查询区间 $l,r$，令 $l_i=\max \limits_{l \le j \le i} a_j, r_i=\max \limits_{i \le j\le r} a_j$。位置 $i$ 的蓄水量
$$
f_i=\min(l_i,r_i)-a_i \ge 0
$$
未蓄水位置 $f_i=0$，必有 $f_i=l_i \lor f_i=r_i$，所以 $a_i$ 必为前缀或后缀非严格 $\max$。

对未蓄水点计数，只要维护前后缀 $\max$ 数目，容斥掉区间 $\max$ 的出现次数即可。

设区间最大值为 $m$，必有 $\max(l_i,r_i)=m$。根据 $l_i+r_i=\min(l_i,r_i)+\max(l_i,r_i)$ 可知
$$
\begin{aligned}
\sum_{i=1}^n f_i&=\sum_{i=1}^n (l_i+r_i-\max(l_i,r_i)-a_i)\\
&=\sum_{i=1}^nl_i+\sum_{i=1}^n r_i-n\times m-\sum_{i=1}^n a_i
\end{aligned}
$$
使用单侧递归线段树维护区间和，区间 $\max$ 及出现次数，前后缀非严格 $\max$ 的数目，区间内 $\sum l$ 和 $\sum r$。

修改操作用两类标记处理，加法不改变相对大小，推平时覆盖原值。查询时将 $O(\log n)$ 个节点拉出来，新建若干虚点并复用单侧递归逻辑即可。

复杂度 $O(q \log^2 n)$，难点在代码实现。

```cpp line-numbers
const int N = 2e5 + 5;
int n, q, a[N];

struct info {
    int val, cnt; i64 sum;
    info() : val(-1), cnt(0), sum(0) {}
    info(int x) : val(x), cnt(1), sum(x) {}
};
info operator+ (const info& a, const info& b) {
    info c; c.val = max(a.val, b.val);
    c.sum = a.sum + b.sum;
    if (c.val == a.val) c.cnt += a.cnt;
    if (c.val == b.val) c.cnt += b.cnt;
    return c;
}

struct segtree {
    #define ls lc[rt]
    #define rs rc[rt]
    int num=1, lc[3*N], rc[3*N];
    int len[3*N], pcnt[3*N], scnt[3*N];
    info sum[3*N]; i64 psum[3*N], ssum[3*N];
    i64 add[3*N]; int cov[3*N]; 
    void applyc(int rt, i64 c) {
        sum[rt].val = c, cov[rt] = c, add[rt] = 0;
        sum[rt].sum = psum[rt] = ssum[rt] = c * len[rt];
        sum[rt].cnt = pcnt[rt] = scnt[rt] = len[rt];
    }
    void applya(int rt, i64 c) {
        sum[rt].val += c, sum[rt].sum += c * len[rt], add[rt] += c;
        psum[rt] += c * len[rt], ssum[rt] += c * len[rt];
    }
    void pushdown(int rt) {
        if (cov[rt] != -1) 
            applyc(ls, cov[rt]), applyc(rs, cov[rt]), cov[rt] = -1;
        if (add[rt] != 0) 
            applya(ls, add[rt]), applya(rs, add[rt]), add[rt] = 0;
    }
    void pushup(int rt) {
        sum[rt] = sum[ls] + sum[rs];
        auto pc = [&](auto&& pc, int rt, int x) -> int {
            if (sum[rt].val < x) return 0;
            if (len[rt] == 1) return 1;
            pushdown(rt);
            if (sum[ls].val < x) return pc(pc, rs, x);
            return pc(pc, ls, x) + pcnt[rt] - pcnt[ls];
        };
        auto ps = [&](auto&& ps, int rt, i64 x) -> i64 {
            if (sum[rt].val <= x) return x * len[rt];
            if (len[rt] == 1) return psum[rt];
            pushdown(rt);
            if (sum[ls].val <= x) return x * len[ls] + ps(ps, rs, x);
            return ps(ps, ls, x) + psum[rt] - psum[ls];
        };
        auto sc = [&](auto&& sc, int rt, int x) -> int {
            if (sum[rt].val < x) return 0;
            if (len[rt] == 1) return 1;
            pushdown(rt);
            if (sum[rs].val < x) return sc(sc, ls, x);
            return scnt[rt] - scnt[rs] + sc(sc, rs, x);
        };
        auto ss = [&](auto&& ss, int rt, i64 x) -> i64 {
            if (sum[rt].val <= x) return x * len[rt];
            if (len[rt] == 1) return ssum[rt];
            pushdown(rt);
            if (sum[rs].val < x) return ss(ss, ls, x) + x * len[rs];
            return ssum[rt] - ssum[rs] + ss(ss, rs, x);
        };

        pcnt[rt] = pcnt[ls] + pc(pc, rs, sum[ls].val);
        psum[rt] = psum[ls] + ps(ps, rs, sum[ls].val);
        scnt[rt] = sc(sc, ls, sum[rs].val) + scnt[rs];
        ssum[rt] = ss(ss, ls, sum[rs].val) + ssum[rs];
    }
    void build(int l = 1, int r = n, int rt = 1) {
        cov[rt] = -1, len[rt] = r - l + 1;
        if (l == r) {
            sum[rt] = info(a[l]), psum[rt] = ssum[rt] = a[l];
            pcnt[rt] = scnt[rt] = 1; return;
        }
        int mid = (l + r) >> 1; ls = ++num, rs = ++num;
        build(l, mid, ls), build(mid+1, r, rs), pushup(rt);
    }
    void cover(int tl, int tr, int c, int l = 1, int r = n, int rt = 1) {
        if (tl <= l && r <= tr) return applyc(rt, c);
        int mid = (l + r) >> 1; pushdown(rt);
        if (tl <= mid) cover(tl, tr, c, l, mid, ls);
        if (tr > mid) cover(tl, tr, c, mid+1, r, rs);
        pushup(rt);
    }
    void update(int tl, int tr, int c, int l = 1, int r = n, int rt = 1) {
        if (tl <= l && r <= tr) return applya(rt, c);
        int mid = (l + r) >> 1; pushdown(rt);
        if (tl <= mid) update(tl, tr, c, l, mid, ls);
        if (tr > mid) update(tl, tr, c, mid+1, r, rs);
        pushup(rt);
    }
    info ask(int tl, int tr, int l = 1, int r = n, int rt = 1) {
        if (tl <= l && r <= tr) return sum[rt];
        int mid = (l + r) >> 1; pushdown(rt);
        if (tl <= mid && mid < tr) return ask(tl, tr, l, mid, ls) + ask(tl, tr, mid+1, r, rs);
        return tl <= mid ? ask(tl, tr, l, mid, ls) : ask(tl, tr, mid+1, r, rs);
    }
    array<i64, 4> query(int tl, int tr) {
        vector<int> a;
        auto ask = [&](auto&& ask, int l, int r, int rt) -> void {
            if (tl <= l && r <= tr) return a.pb(rt), void();
            int mid = (l + r) >> 1; pushdown(rt);
            if (tl <= mid) ask(ask, l, mid, ls);
            if (tr > mid) ask(ask, mid+1, r, rs);
        };
        ask(ask, 1, n, 1); int k = num;
        auto sol = [&](auto&& sol, int l, int r) -> int {
            if (l == r) return a[l];
            int rt = ++num, mid = (l + r) >> 1;
            cov[rt] = -1, add[rt] = 0;
            ls = sol(sol, l, mid), rs = sol(sol, mid+1, r);
            len[rt] = len[ls] + len[rs];
            return pushup(rt), rt;
        };
        int u = sol(sol, 0, a.size()-1);
        array<i64, 4> b = {pcnt[u], psum[u], scnt[u], ssum[u]};
        num = k; return b;
    }
} T;

void _main() {
    cin >> n >> q;
    for (int i = 1; i <= n; i++) cin >> a[i];
    T.build();
    for (int op, l, r, x; q--; ) {
        cin >> op;
        if (op == 1) cin >> l >> x, T.cover(l, l, x);
        if (op == 2) cin >> l >> r >> x, T.cover(l, r, x);
        if (op == 3) cin >> l >> r >> x, T.update(l, r, x);
        if (op == 4) {
            cin >> l >> r;
            auto [mx, cnt, sum] = T.ask(l, r);
            auto [pc, ps, sc, ss] = T.query(l, r);
            cout << pc + sc - cnt << '\n';
        }
        if (op == 5) {
            cin >> l >> r;
            auto [mx, cnt, sum] = T.ask(l, r);
            auto [pc, ps, sc, ss] = T.query(l, r);
            cout << ps + ss - 1LL * (r-l+1) * mx - sum << '\n';
        }
    }
} 
```
