简单题。

先考虑怎么做单组。把所有最大值拎出来，剩下的位置递归下去贪心地合并成尽可能少的、等于最大值的块，然后一堆块的代价是好算的。代码如下：

```cpp
pii slv(int l, int r) {
    if (l > r) return pii(-1, 0);
    int mx = 0, t = l, c = 0;
    rep(i, l, r) chkmx(mx, a[i]); // 最大值
    rep(i, l, r) if (a[i] == mx) {
        c++; auto [x, y] = slv(t, i - 1); t = i + 1;
        int z = bit(min(30, mx - x)); c += (y + z - 1) / z;
        // 递归下去之后会合并成一堆等于那个子区间最大值的块，把它们两两合并直到等于最大值
    } auto [x, y] = slv(t, r);
    int z = bit(min(30, mx - x)); c += (y + z - 1) / z;
    return pii(mx, c);
}

// 查询
auto [x, y] = slv(l, r);
x + lg2(y) + (y != lowbit(y)) // 答案
```

做多组就离线下来。设当前区间相邻两个最大值位置是 $u,v$，那么我们需要维护出 $(u,v)$ 这个子区间划分成若干等于 $\max\{a_i\mid u<i<v\}$ 的块，再从左到右贪心地合并成若干等于 $a_u$ 的块，再维护一个从右到左的（递归下去时也要是从右到左的），这样一次查询时最大值块的个数就是中间若干整块加上左边后半块加右边前半块，直接算就好了。

时间复杂度 $\mathcal O(n\log^2n)$。

```cpp
int n, m;
int tt;
int a[N];
int ans[N];
int xm[21][N];
vi va[M];
struct Q { int l, r, i; } q[N], _q[N];
vector<Q> vq[N << 5], vQ[M];

bool operator<(const Q &i, const Q &j) {
    return i.l == j.l ? i.r < j.r : i.l < j.l;
}

int qry(int l, int r) {
    int k = lg2(r - l + 1);
    return max(xm[k][l], xm[k][r - bit(k) + 1]);
}

void init(int l, int r) {
    if (l > r) return;
    int mx = qry(l, r); vi vt{l - 1}, vs, sv;
    vQ[mx].eb(Q{l, r, tt});
    int p = lower_bound(all(va[mx]), l) - va[mx].begin();
    while (p < va[mx].size() && va[mx][p] <= r)
        vt.eb(va[mx][p]), p++;
    vt.eb(r + 1), vs.rsz(vt.size()), sv.rsz(vt.size());
    req(i, 1, vt.size()) tt++, init(vt[i - 1] + 1, vt[i] - 1);
}

pair<vector<Q>, vector<Q>> slv(int l, int r) {
    if (l > r) return mkpr(vector<Q>{}, vector<Q>{});
    int mx = qry(l, r); vi vt{l - 1}, vs, sv;
    vQ[mx].eb(Q{l, r, tt});
    int p = lower_bound(all(va[mx]), l) - va[mx].begin();
    while (p < va[mx].size() && va[mx][p] <= r)
        vt.eb(va[mx][p]), p++;
    vt.eb(r + 1), vs.rsz(vt.size()), sv.rsz(vt.size());
    vector<Q> vo, ov; int I = tt;
    req(i, 1, vt.size()) {
        vector<Q> vp, pv, up; tt++;
        auto pp = slv(vt[i - 1] + 1, vt[i] - 1); vp = pp.fi, pv = pp.se;
        if (!vp.empty()) {
            int x;
            while (vp.size() > 1 && (x = vp[0].i) < mx) {
                req(j, 0, vp.size() >> 1) {
                    auto u = vp[j << 1], v = vp[j << 1 | 1];
                    up.eb(Q{u.l, v.r, max(u.i, v.i) + 1});
                } if (vp.size() & 1) up.eb(vp.back());
                vp = up, up.clear();
            } for (auto X : vp) vo.eb(X);
        }
        if (!pv.empty()) {
            int x; reverse(all(pv));
            while (pv.size() > 1 && (x = pv[0].i) < mx) {
                req(j, 0, pv.size() >> 1) {
                    auto u = pv[j << 1], v = pv[j << 1 | 1];
                    up.eb(Q{v.l, u.r, max(u.i, v.i) + 1});
                } if (pv.size() & 1) up.eb(pv.back());
                pv = up, up.clear();
            } reverse(all(pv)); for (auto X : pv) ov.eb(X);
        }
        if (i + 1 != iEnd) {
            vs[i] = vo.size();
            vo.eb(Q{vt[i], vt[i], mx});
            sv[i] = ov.size();
            ov.eb(Q{vt[i], vt[i], mx});
        }
    }
    for (auto x : vq[I]) {
        int u = lower_bound(all(vt), x.l) - vt.begin();
        int v = prev(upper_bound(all(vo), Q{x.r, inf, 0})) - vo.begin();
        int y = v - vs[u] + 1;
        v = prev(upper_bound(all(ov), Q{x.l, inf, 0})) - ov.begin();
        y += sv[u] - v;
        ans[x.i] = mx + lg2(y) + (y != lowbit(y));
    } return mkpr(vo, ov);
}

void mslv() {
    rd(n, m), rda(a, n);
    rep(i, 1, n) va[a[i]].eb(i), xm[0][i] = a[i];
    rep(k, 1, 20) rep(i, 1, n - bit(k) + 1)
        xm[k][i] = max(xm[k - 1][i], xm[k - 1][i + bit(k - 1)]);
    rep(i, 1, m) rd(q[i].l, q[i].r), q[i].i = i;
    rep(i, 1, n) sort(all(vq[i]));
    sort(q + 1, q + m + 1), init(1, n);
    req(i, 0, M) sort(all(vQ[i]));
    rep(i, 1, m) {
        int mx = qry(q[i].l, q[i].r);
        int x = prev(upper_bound(all(vQ[mx]), Q{q[i].l, inf, 0}))->i;
        vq[x].eb(q[i]);
    } tt = 0, slv(1, n);
    rep(i, 1, m) prs(ans[i]);
}
```
