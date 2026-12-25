不好评价。

先考虑区间最大的数一定在三元组中，因为如果不在，我们总是可以依据最大值的位置在 $y$ 左边还是右边来替换 $x, z$。

于是问题变成找到一个区间 $[l, r]$ 内满足 $2a_y - a_x \le a_z$ 且 $l \le x < y \le r$ 的 $(x, y)$ 中 $a_x + a_y$ 的最大值（我们假定原区间最大值是 $a_z$，$a_x$ 为最大值的情况是类似的），这时发现 $q \le 5 \times 10^4$，考虑分块。

我们先固定 $y$，显然最优的 $x$ 一定是 $[l, y)$ 中 $a_x$ 最大的一个，于是我们首先想到，对于若干个整块，我们记录前缀最大值，如果我们能获知下一个块的数排序后的结果，便可以二分出满足条件的最大的 $a_y$，于是我们修改重构的时候直接排序就可以了。这样的算法可以处理出块之间、单点和块、单点之间的贡献，只剩下块内贡献了。

发现如果 $a_x \ge a_y$ 一定满足要求，对于 $a_x < a_y$ 的情况，不难发现，这一对 $(x, y)$ 有贡献的一个必要条件是，$a_x$ 是块内比 $a_y$ 小的最大的数。
> 证明：若存在 $x < y$ 且 $a_x \ge a_y$，直接选择这一对 $(x, y)$ 会比上述情况更优，否则考虑 $a_x$ 是块内比 $a_y$ 小的最大的数且 $x > y$，发现 $(x, y)$ 显然满足要求。

所以我们只需在对整个块排序的时候，拉出值域上相邻的一对数，再按 $2a_y - a_x$ 排一遍序然后求贡献前缀最大值，查询时二分就可以了，具体实现中，我们可以忽略 $x < y$ 的限制。

值得注意的是，考虑 $a_z$ 为最大值的时候，最大值的位置应当是最靠右的那个，反之亦然。

需要一个线段树辅助求区间最大值，复杂度 $O(n \log n + q \sqrt n \log n)$。
```cpp
#include <bits/stdc++.h>
#define ll long long
using namespace std;
inline ll Read() {
    int sig = 1; ll num = 0; char c = getchar();
    while(!isdigit(c)) { if(c == '-') sig = -1; c = getchar(); }
    while(isdigit(c)) num = (num << 3) + (num << 1) + (c ^ 48), c = getchar();
    return num * sig;
}
void Write(ll x) {
    if(x < 0) putchar('-'), x = -x;
    if(x > 9) Write(x / 10);
    putchar((x % 10) ^ 48);
}
const int N = 1000005, B = 1000;
const ll inf = 1e18;
int n, k, bel[N], bl[N / B + 5], br[N / B + 5];
ll a[N], b[N / B + 5][B + 5], tag[N / B + 5], maxn[N / B + 5], res[2][N / B + 5], c[N / B + 5][B + 5], d[N / B + 5][B + 5];
struct Pair { ll x, y; friend bool operator <(Pair x, Pair y) { return x.x < y.x; } }p[B + 5];
inline void PushDown(int x) {
    for(int i = br[x] - bl[x] - 1; i >= 0; i--) a[bl[x] + i] += tag[x], b[x][i] += tag[x], c[x][i] += tag[x], d[x][i] += tag[x] * 2;
    a[br[x]] += tag[x], b[x][br[x] - bl[x]] += tag[x], res[0][x] += tag[x] * 2, res[1][x] += tag[x] * 2, maxn[x] += tag[x], tag[x] = 0;
}
inline void PushDown_(int x) {
    for(int i = bl[x]; i <= br[x]; i++) a[i] += tag[x];
    tag[x] = 0;
}
inline void Build(int x) {
    int i; ll cur = -inf; PushDown_(x), maxn[x] = res[0][x] = -inf;
    for(i = bl[x]; i <= br[x]; i++) {
        if(cur >= a[i]) res[0][x] = max(res[0][x], cur + a[i]);
        b[x][i - bl[x]] = a[i], cur = max(cur, a[i]), maxn[x] = max(maxn[x], a[i]);
    }
    cur = -inf, res[1][x] = -inf;
    for(i = br[x]; i >= bl[x]; i--) {
        if(cur >= a[i]) res[1][x] = max(res[1][x], cur + a[i]);
        cur = max(cur, a[i]);
    }
    sort(b[x], b[x] + br[x] - bl[x] + 1);
    for(i = br[x] - bl[x] - 1; i >= 0; i--) p[i] = {b[x][i + 1] * 2 - b[x][i], b[x][i + 1] + b[x][i]};
    sort(p, p + br[x] - bl[x]);
    for(i = 0; i < br[x] - bl[x]; i++) c[x][i] = p[i].x, d[x][i] = max(p[i].y, i ? d[x][i - 1] : -inf);
}
struct tNode {
    int l, r, lpos, rpos; ll maxn, tag;
    inline void Tag(ll x) { tag += x, maxn += x; }
};
struct SegTree {
    tNode a[N << 2];
    void PushUp(int u) {
        if(a[u << 1].maxn > a[u << 1 | 1].maxn) a[u].lpos = a[u << 1].lpos, a[u].rpos = a[u << 1].rpos, a[u].maxn = a[u << 1].maxn;
        else if(a[u << 1].maxn < a[u << 1 | 1].maxn) a[u].lpos = a[u << 1 | 1].lpos, a[u].rpos = a[u << 1 | 1].rpos, a[u].maxn = a[u << 1 | 1].maxn;
        else a[u].lpos = a[u << 1].lpos, a[u].rpos = a[u << 1 | 1].rpos, a[u].maxn = a[u << 1].maxn;
    }
    void PushDown(int u) { if(a[u].tag) a[u << 1].Tag(a[u].tag), a[u << 1 | 1].Tag(a[u].tag), a[u].tag = 0ll; }
    void Build(int u, int l, int r) {
        a[u].l = l, a[u].r = r; if(l == r) { a[u].lpos = a[u].rpos = l, a[u].maxn = ::a[l]; return ; }
        int mid = (l + r) >> 1; Build(u << 1, l, mid), Build(u << 1 | 1, mid + 1, r), PushUp(u);
    }
    void Modify(int u, int ml, int mr, ll x) {
        int l = a[u].l, r = a[u].r, mid = (l + r) >> 1;
        if(ml <= l && r <= mr) { a[u].Tag(x); return ; }
        PushDown(u);
        if(ml <= mid) Modify(u << 1, ml, mr, x);
        if(mr > mid) Modify(u << 1 | 1, ml, mr, x);
        PushUp(u);
    }
    tNode Query(int u, int ql, int qr) {
        int l = a[u].l, r = a[u].r, mid = (l + r) >> 1;
        if(ql <= l && r <= qr) return a[u];
        PushDown(u);
        if(ql <= mid && qr > mid) {
            tNode x = Query(u << 1, ql, qr), y = Query(u << 1 | 1, ql, qr), res;
            if(x.maxn > y.maxn) res.lpos = x.lpos, res.rpos = x.rpos, res.maxn = x.maxn;
            else if(x.maxn < y.maxn) res.lpos = y.lpos, res.rpos = y.rpos, res.maxn = y.maxn;
            else res.lpos = x.lpos, res.rpos = y.rpos, res.maxn = x.maxn;
            return res;
        } 
        if(ql <= mid) return Query(u << 1, ql, qr);
        return Query(u << 1 | 1, ql, qr);
    }
}seg;
inline ll Floor(ll x) { return (x - (abs(x) % 2 == 1)) / 2; }
ll QueryL(int l, int r, ll x) {
    int i; ll res = -inf, cur = -inf, cur_;
    if(bel[l] == bel[r]) {
        PushDown(bel[l]);
        for(i = l; i <= r; i++) {
            if(a[i] * 2 - cur <= x) res = max(res, cur + a[i]);
            cur = max(cur, a[i]);
        }
        return res;
    }
    PushDown(bel[l]), PushDown(bel[r]);
    for(i = l; i <= br[bel[l]]; i++) {
        if(a[i] * 2 - cur <= x) res = max(res, cur + a[i]);
        cur = max(cur, a[i]);
    }
    cur_ = cur;
    if(bel[l] + 1 < bel[r]) cur = max(cur, seg.Query(1, br[bel[l]] + 1, bl[bel[r]] - 1).maxn);
    for(i = bl[bel[r]]; i <= r; i++) {
        if(a[i] * 2 - cur <= x) res = max(res, cur + a[i]);
        cur = max(cur, a[i]);
    }
    cur = cur_;
    for(i = bel[l] + 1; i < bel[r]; i++) {
        res = max(res, ::res[0][i] + tag[i] * 2);
        int p = upper_bound(b[i], b[i] + br[i] - bl[i] + 1, Floor(x + cur) - tag[i]) - b[i] - 1;
        if(p >= 0) res = max(res, cur + b[i][p] + tag[i]);
        p = upper_bound(c[i], c[i] + br[i] - bl[i], x - tag[i]) - c[i] - 1;
        if(p >= 0) res = max(res, d[i][p] + tag[i] * 2);
        cur = max(cur, maxn[i] + tag[i]);
    }
    return res;
}
ll QueryR(int l, int r, ll x) {
    int i; ll res = -inf, cur = -inf, cur_;
    if(bel[l] == bel[r]) {
        PushDown(bel[l]);
        for(i = r; i >= l; i--) {
            if(a[i] * 2 - cur <= x) res = max(res, cur + a[i]);
            cur = max(cur, a[i]);
        }
        return res;
    }
    PushDown(bel[l]), PushDown(bel[r]);
    for(i = r; i >= bl[bel[r]]; i--) {
        if(a[i] * 2 - cur <= x) res = max(res, cur + a[i]);
        cur = max(cur, a[i]);
    }
    cur_ = cur;
    if(bel[l] + 1 < bel[r]) cur = max(cur, seg.Query(1, br[bel[l]] + 1, bl[bel[r]] - 1).maxn);
    for(i = br[bel[l]]; i >= l; i--) {
        if(a[i] * 2 - cur <= x) res = max(res, cur + a[i]);
        cur = max(cur, a[i]);
    }
    cur = cur_;
    for(i = bel[r] - 1; i > bel[l]; i--) {
        res = max(res, ::res[1][i] + tag[i] * 2);
        int p = upper_bound(b[i], b[i] + br[i] - bl[i] + 1, Floor(x + cur) - tag[i]) - b[i] - 1;
        if(p >= 0) res = max(res, cur + b[i][p] + tag[i]);
        p = upper_bound(c[i], c[i] + br[i] - bl[i], x - tag[i]) - c[i] - 1;
        if(p >= 0) res = max(res, d[i][p] + tag[i] * 2);
        cur = max(cur, maxn[i] + tag[i]);
    }
    return res;
}
void Bf_Modify(int l, int r, ll x) {
    for(int i = l; i <= r; i++) a[i] += x;
    Build(bel[l]);
}
int main() {
    // freopen("triple.in", "r", stdin), freopen("triple.out", "w", stdout);
    int i, j, q; n = Read(), q = Read(), k = (n + B - 1) / B;
    for(i = 1; i <= n; i++) a[i] = Read();
    seg.Build(1, 1, n);
    for(i = 1; i <= k; i++) {
        bl[i] = br[i - 1] + 1, br[i] = min(br[i - 1] + B, n), Build(i);
        for(j = bl[i]; j <= br[i]; j++) bel[j] = i;
    }
    while(q--) {
        int o = Read(), l = Read(), r = Read();
        if(o == 1) {
            tNode t = seg.Query(1, l, r); ll res = -inf;
            if(t.rpos > l + 1) res = max(res, QueryL(l, t.rpos - 1, t.maxn));
            if(t.lpos < r - 1) res = max(res, QueryR(t.lpos + 1, r, t.maxn));
            if(res < -1e17) printf("No\n");
            else Write(res + t.maxn), putchar('\n');
        }
        else {
            ll x = Read(); seg.Modify(1, l, r, x);
            if(bel[l] == bel[r]) { Bf_Modify(l, r, x); continue; }
            Bf_Modify(l, br[bel[l]], x), Bf_Modify(bl[bel[r]], r, x);
            for(i = bel[l] + 1; i < bel[r]; i++) tag[i] += x;
        }
    }
}
```
