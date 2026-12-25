- 注意到 $\operatorname{mex}\cdot \min=0$。

于是将情况分为：

- $\operatorname{mex}(l, r)+k\geq \max(l, r)$
- $\min(l, r)+k\geq \max(l, r)$
- 发现满足 $k\geq \max(l, r)$ 的区间被计算两遍，因此需要计算出来减掉。

对于后两种区间，$l$ 固定时，$r$ 的取值为一段区间，倍增或二分即可。

对于第一种，考虑一个经典结论：极短 $\operatorname{mex}$ 区间只有 $\mathcal O(n)$ 个。

求解方式：先求出 $\operatorname{mex}=0$ 和 $\operatorname{mex}=1$ 的极短区间，长度均为 $1$。接下来，从小到大枚举 $x$，倘若 $\operatorname{mex}=x$ 的所有极短区间已被找到，则用来向后推新的极短区间。可以证明，将某 $\operatorname{mex}(l, r) = x$ 的极短区间左侧扩展到第一个 $x$，或者右侧扩展到第一个 $x$，只有这两个区间可能成为极短区间。新的区间 $\operatorname{mex}$ 需要一个主席树在线求。

这样求出的区间可能不是极短的，按照对区间右端点排序后贪心处理即可。求解极短区间的时间复杂度为 $\mathcal O(n\log n)$。

回到原问题，对于每个 $\operatorname{mex}=x$ 的极短区间 $[l, r]$，向左找到第一个 $x$，向右找到第一个 $x$，所获区间 $[L, R]$ 是一个极长区间。此时 $\forall l_0\in[L, l],r_0\in[r, R]$，均有 $\operatorname{mex}(l_0,r_0)=x$。由于区间 $\max$ 的单调性，可以倍增或二分出一个极长区间 $[l_0,r_0]$，使得 $\operatorname{mex}(l_0, r_0)+k\geq \max(l_0, r_0)$，则合法区间为 $l'\in[l_0,l],r'\in[r,r_0]$。矩形面积并即可。

倍增比较好写，常数也小。总时间复杂度 $\mathcal O(n\log n)$。

[AC record](https://www.luogu.com.cn/record/213624413)

```cpp
int n, k, a[MAXN], rt[MAXN], cnt[MAXN], mx[20][MAXN], mi[20][MAXN];
vector <int> pos[MAXN];
vector <pii> seg[MAXN], add[MAXN], del[MAXN], tmp;
ll A, B, C;

struct setr {
    int tot;
    
    struct {
        int lp, rp, mii;
    } t[MAXN * 20];

    il void pushup(int x) {
        t[x].mii = min(t[t[x].lp].mii, t[t[x].rp].mii);
    }

    il int upd(int x, int l, int r, int k, int p) {
        int now = ++tot; t[now] = t[x];
        if (l == r) return (k ? seg[0].eb(p, p) : seg[1].eb(p, p)), pos[k].eb(p), t[now].mii = p, now;
        int mid = l + r >> 1;
        if (k <= mid) t[now].lp = upd(t[x].lp, l, mid, k, p);
        else t[now].rp = upd(t[x].rp, mid + 1, r, k, p);
        return pushup(now), now;
    }

    il int query(int x, int l, int r, int k) {
        if (l == r) return l;
        int mid = l + r >> 1;
        if (t[t[x].lp].mii < k) return query(t[x].lp, l, mid, k);
        return query(t[x].rp, mid + 1, r, k);
    }
} T;

struct {
    #define ls(x) x << 1
    #define rs(x) x << 1 | 1
    int cnt[MAXN << 3], tag[MAXN << 3];

    il void pushup(int x, int l, int r) {
        cnt[x] = tag[x] ? r - l + 1 : cnt[ls(x)] + cnt[rs(x)];
    }

    il void upd(int x, int l, int r, int ql, int qr, int k) {
        if (l > qr || r < ql) return;
        if (l >= ql && r <= qr) return tag[x] += k, pushup(x, l, r);
        int mid = l + r >> 1;
        upd(ls(x), l, mid, ql, qr, k); upd(rs(x), mid + 1, r, ql, qr, k);
        pushup(x, l, r);
    }

    il int query() { return cnt[1]; }
} T2;

il int mex(int l, int r) {
    return T.query(rt[r], 0, n, l);
}

int main() {
    read(n, k);
    rep1(i, 1, n) rt[i] = T.upd(rt[i - 1], 0, n, mx[0][i] = mi[0][i] = read(), i);
    rep1(i, 1, 19) rep1(j, 1, n - (1 << i - 1)) mx[i][j] = max(mx[i - 1][j], mx[i - 1][j + (1 << i - 1)]), mi[i][j] = min(mi[i - 1][j], mi[i - 1][j + (1 << i - 1)]);
    rep1(l, 1, n) {
        int now = -1, r = l - 1;
        rep2(j, 19, 0) if (r + (1 << j) <= n && max(now, mx[j][r + 1]) <= k) gmax(now, mx[j][r + 1]), r += 1 << j;
        C += r - l + 1; r = l;
        int mn = mi[0][l], ma = mx[0][l];
        rep2(j, 19, 0) if (r + (1 << j) <= n && max(ma, mx[j][r + 1]) <= k + min(mn, mi[j][r + 1])) gmax(ma, mx[j][r + 1]), gmin(mn, mi[j][r + 1]), r += 1 << j;
        B += r - l + 1;
    }
    rep1(i, 0, n) {
        sort(begin(seg[i]), end(seg[i]), [&](const pii &x, const pii &y) {return x.snd < y.snd; }); int mxl = -1;
        for (auto [l, r] : seg[i]) if (l > mxl) tmp.eb(mxl = l, r);
        seg[i].clear(); swap(seg[i], tmp);
        for (auto [l, r] : seg[i]) {
            int L = 1, R = n;
            auto it = lower_bound(begin(pos[i]), end(pos[i]), l);
            if (it != begin(pos[i])) L = *--it + 1, seg[mex(*it, r)].eb(*it, r);
            it = upper_bound(begin(pos[i]), end(pos[i]), r);
            if (it != end(pos[i])) R = *it - 1, seg[mex(l, *it)].eb(l, *it);
            
            int now = -1, r2 = l - 1, t = i + k;
            rep2(j, 19, 0) if (r2 + (1 << j) <= R && max(now, mx[j][r2 + 1]) <= t) gmax(now, mx[j][r2 + 1]), r2 += 1 << j;
            now = -1; int l2 = r + 1;
            rep2(j, 19, 0) if (l2 - (1 << j) >= L && max(now, mx[j][l2 - (1 << j)]) <= t) gmax(now, mx[j][l2 - (1 << j)]), l2 -= 1 << j;
            if (l2 <= l && r2 >= r) add[l2].eb(r, r2), del[l + 1].eb(r, r2);
        }
    }
    rep1(i, 1, n) {
        for (auto [l, r] : add[i]) T2.upd(1, 1, n, l, r, 1);
        for (auto [l, r] : del[i]) T2.upd(1, 1, n, l, r, -1);
        A += T2.query();
    } printf("%lld", A + B - C);
    return 0;
}
```
