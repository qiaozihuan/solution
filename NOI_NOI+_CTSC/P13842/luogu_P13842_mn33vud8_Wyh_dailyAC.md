## 前言

谔谔。

奶龙。

复健期能自己想出来的为数不多的奶龙题。

## Sol

开题时先看了特殊性质 B，于是先讲一下特殊性质 B。

---

### 特殊性质 B

此时如果两只奶龙 $i,j$ 互不攻击，就有 $a_{i}<a_{j}<b_{j}<b_{i}$ 或者 $a_{i}<a_{j}<b_{i}<b_{j}$ 或者啥啥啥。

手模一下两个奶龙的情况，发现只要满足 $a_{i}$ 全滚到小于号左边，$b_{i}$ 全滚到小于号右边即可。

设目前查的序列的最大的 $a_{i}$ 为 $\max_{a}$，最小的 $b_{i}$ 为 $\min_{b}$，则上面这一句话就是 $\max_{a}<\min_{b}$ 的意思。

点的关系可以尝试放到坐标系里。如果答案要求含有 $\max_{a}$ 上的这个点，易得此时答案就是在 $x$ 方向（$a$ 方向）从 $0\sim\max_{a}$ 扫到的点数，减去 $(0,0)(0,\max_{a})(\max_{a},0)(\max_{a},\max_{a})$ 围成的正方形内（不含边）的点数。

说人话吧，就是 $a_{i}\le\max_{a},b_{i}\ge\max_{a}$ 的矩形内点数。此时，$[a_{i},b_{i}]$ 中间的任何一个值作为 $\max_{a}$，都满足矩形内点数计数的要求。（**注：在此段前面的地方以及特殊性质 A 都很好想，但就这个位置我想了 $20$ 分钟。我认为这是最大的难点**）

所以，加入一个点 $i$ 时，我们在 $[a_{i},b_{i}]$ 这段 $+1$，查询时查最大值即可。

这是性质 B 的做法。

::::success[Segment Tree]{open}

```cpp line-numbers
struct SegTree {
    int c[N * 4], maxn[N * 4], tag[N * 4];
    #define lc(u) u << 1
    #define rc(u) u << 1 | 1
    auto pushtag(int u, int cl, int cr, int k) -> void {
        c[u] += (cr - cl + 1) * k;
        tag[u] += k;
        maxn[u] += k;
    }
    auto pushdown(int u, int cl, int cr) -> void {
        if (tag[u] == 0) return;
        int mid = (cl + cr) >> 1;
        pushtag(lc(u), cl, mid, tag[u]), pushtag(rc(u), mid + 1, cr, tag[u]);
        tag[u] = 0;
    }
    auto modify(int u, int tl, int tr, int nl, int nr, int k) -> void {
        if (tl <= nl && nr <= tr) {
            pushtag(u, nl, nr, k);
            return;
        }
        pushdown(u, nl, nr);
        int mid = (nl + nr) >> 1;
        if (tl <= mid) modify(lc(u), tl, tr, nl, mid, k);
        if (tr > mid) modify(rc(u), tl, tr, mid + 1, nr, k);
        c[u] = c[lc(u)] + c[rc(u)];
        maxn[u] = max(maxn[lc(u)], maxn[rc(u)]);
    }
    auto query(int u, int tl, int tr, int nl, int nr) -> int {
        if (tl <= nl && nr <= tr) {
            return maxn[u];
        }
        pushdown(u, nl, nr);
        int ans = 0, mid = (nl + nr) >> 1;
        if (tl <= mid) ans = max(ans, query(lc(u), tl, tr, nl, mid));
        if (tr > mid) ans = max(ans, query(rc(u), tl, tr, mid + 1, nr));
        return ans;
    }
    #undef lc
    #undef rc
} Seg1;
```

::::

::::success[特殊性质 B]{open}

```cpp line-numbers
auto solB() -> void {
    // smx, zfx & y = x
    int minn = 1e9, maxn = 0;
    for (int i = 1; i <= n; ++i) {
        Seg1.modify(1, a[i], b[i], 1, 2 * n, 1);
        maxn = max(maxn, b[i]);
        minn = min(minn, a[i]);
        cout << Seg1.query(1, minn, maxn, 1, 2 * n) << "\n";
    }
}
```

::::

---

特殊性质 B 看完，当然看特殊性质 A。

---

### 特殊性质 A

很简单的一个特殊性质。

手模。考虑奶龙 $i,j$ 在特殊性质 A 下互不攻击，则必有 $b_{i}<a_{i}<b_{j}<a_{j}$，但此时 $a_{j}>b_{i}$，构成攻击，与前文矛盾。所以，特殊性质 A 下，答案**最最多多**为 $1$。

这是特殊性质 A 的做法。

::::success[特殊性质 A]{open}

```cpp line-numbers
auto solA() -> void {
    for (int i = 1; i <= n; ++i) cout << "1\n";
}
```

::::

---

此时我觉得我具备了考虑正解的前提条件，于是我开始考虑正解。

---

### 正解

一开始结合答案的单调性尝试考虑动态维护啥的，但试了 $5$ 分钟发现显然狗屁不是。

起码可猜测答案应该是特殊性质 A 和特殊性质 B 的融合怪。

$a_{i}>b_{i}$ 这种奶龙太烦人了，有没有什么办法能把这玩意放到特殊性质 B 的考量中去。

显然，$a_{i}>b_{i}$ 意味着 $b_{i}<a_{i}$，我可以尝试一下把左右坐标颠倒一下。

呃呃呃。

然后考虑一下我梦到啥说啥而弄出的东西（兼备手模）。

假设说原先靠着一车 $a_{i}<b_{i}$ 建立起来了 $a_{i_{1}}<a_{i_{2}}<\dots<a_{i_{k}}<b_{i'_{1}}<b_{i'_{2}}<\dots<b_{i'_{k}}$ 的一坨东西。

此时如果我们插个 $b_{\lambda}<a_{\lambda}$ 的状物进去，怎样才能维系奶龙的和谐局面？

显然，不能有任何的 $a_{i_{j}}$ 越到 $b_{\lambda}$ 前面去，而且新加的 $a_{\lambda}$ 不能越到任意的 $b_{i'_{j'}}$ 前面去。

岂不就是要满足 $a_{i_{1}}<a_{i_{2}}<\dots<a_{i_{k}}<b_{\lambda}<a_{\lambda}<b_{i'_{1}}<b_{i'_{2}}<\dots<b_{i'_{k}}$？！

！？强强？！

转化为代数关系，就是 $b_{\lambda}\ge\max_{a},a_{\lambda}\le\min_{b}$（根据互异性，等号取不到，所以不用管）。

可以反过来说，如果答案要带 $(a_{\lambda},b_{\lambda})$ 且 $a_{\lambda}>b_{\lambda}$，则 $a_{i}<b_{i}$ 的点必须选自 $a$ 轴上 $\le b_{\lambda}$，$b$ 轴上 $\ge a_{\lambda}$ 的点。

那么那些满足 $a_{\lambda'}>b_{\lambda'}$，且 $b_{\lambda'}>b_{\lambda},a_{\lambda'}<a_{\lambda}$ 的点 $(a_{\lambda'},b_{\lambda'})$，显然更具备优势（因为可选点范围严格增大）。

先把最有优势的点筛出来。

此时图应该长这个样子：

![1](https://cdn.luogu.com.cn/upload/image_hosting/a6ehfxd2.png)

我们把所有的满足 $a_{\lambda}>b_{\lambda}$ 的点 $(a_{\lambda},b_{\lambda})$ 的点全翻上去（翻到 $(b_{\lambda},a_{\lambda})$），不考虑原先的 $(a_{\lambda},b_{\lambda})$，去尝试统计。

发现此时直接像 B 性质那样统计不太行了。

不妨容斥。我们可以把 $b_{i}<a_{\lambda}$ 的点数求出来，再把 $a_{i}>b_{\lambda}$ 的点数求出来。

考虑两者重叠部分，发现有意义的只在 $(b_{\lambda},a_{\lambda})(a_{\lambda},a_{\lambda})(b_{\lambda},b_{\lambda})$ 三点围成的三角形内。前文提到，我们“先把最有优势的点筛出来”了，所以这个三角形内肯定没有点了（如果有 $a_{i}<b_{i}$ 的点怎么办？没关系，此时我们扫出横坐标 $\le b_{i}$，纵坐标 $\ge b_{i}$ 的点数，发现这个点数肯定不劣于我们考虑 $(a_{\lambda},b_{\lambda})$ 这个特殊情况下的答案值，于是 $(a_{\lambda},b_{\lambda})$ 就可以滚出去不考虑了）。

所以“总点数（即当前未翻折时直线 $b=a$ 及以上的点数）”减去“求出来的两者的相加值”加 $1$（即 $(a_{\lambda},b_{\lambda})$ 本身），即加入 $(a_{\lambda},b_{\lambda})$ 为答案考量后的最大点数。这部分很简单，横纵方向各维护一个数据结构即可。

怎么维护 $(b_{\lambda},a_{\lambda})(a_{\lambda},a_{\lambda})(b_{\lambda},b_{\lambda})$ 三点围成的三角形，成了一个问题。

显然，如果一个满足 $a_{\lambda'}>b_{\lambda'}$ 的点的翻折点在这个三角形内，那其必然满足 $b_{\lambda'}>b_{\lambda},a_{\lambda'}<a_{\lambda}$，拼起来就有 $a_{\lambda}>a_{\lambda'}>b_{\lambda'}>b_{\lambda}$。这拿 set 啥的也是可以随便做的。

::::warning[set 怎么做？]{open}

把 B 性质点坐标正常丢进去，A 性质点坐标沿着 $b=a$ 对称后丢进去，此时 set 按第一个键单调递增先排序，如果第二个键也是自然呈现单调递增，则上文三角形内有点的条件不满足，此时称为“稳定态”）。

此时新加入一个点，$O(\log n)$ 自动排序（设其在 set 内点对为 $(b_{i_{k}},a_{i_{k}})$（此处 $a,b$ 与前文无关））。如果第二个键值上有一段“凹”下去了（即 $a_{i_{1}}<a_{i_{2}}<\dots<a_{i_{k-1}}>a_{i_{k}}<a_{i_{k+1}}<\dots<a_{i_{k+k'}}$），就让新点**前面**紧贴着的点不断滚，直到回到“稳定态”；如果是“凸”的（即 $a_{i_{1}}<a_{i_{2}}<\dots<a_{i_{k-1}}<a_{i_{k}}>a_{i_{k+1}}<\dots<a_{i_{k+k'}}$），新加入点自己滚出去；如果加入时即稳定态，则不用操作。

如图：

![凹](https://cdn.luogu.com.cn/upload/image_hosting/259k95vp.png)

![凸](https://cdn.luogu.com.cn/upload/image_hosting/8sj5dmlp.png)

注意：删除 set 中的点不意味着欺负奶龙、让奶龙滚出去，而是说这个点如果作为 A 性质点，则其算入答案后铁定不优秀 / 不为全局唯一最优秀情况（这个情况在未来的加入操作中显然持续，所以踢出去的点回不来）。

::::

显然，行列数据结构时间复杂度大概是 $O(n\log n)$ 的（比如线段树 / 树状数组）；每个点最多会被插入 set 一次 & 弹出 set 一次，而每次 $O(\log n)$，所以统共在 set 上是 $O(n\log n)$ 的时间复杂度。

综上，时间复杂度 $O(n\log n)$。

## Code

代码实现是很困难的一部分。

[Record.](https://www.luogu.com.cn/record/282299761)

::::success[Code]{open}

```cpp line-numbers
#include <bits/stdc++.h>
#define sfr return cerr << "safe\n", 0;
#define sf_void return cerr << "safe\n", void();
using namespace std;
using ll = long long;
using i128 = __int128;
using prt = pair<int, int>;
using tpt = tuple<int, int, int>;
const int N = 2e6 + 10, inf = 1e9;;

int c, n;
int a[N], b[N];

struct SegTree {
    int c[N * 4], maxn[N * 4], tag[N * 4];
    #define lc(u) u << 1
    #define rc(u) u << 1 | 1
    auto pushtag(int u, int cl, int cr, int k) -> void {
        c[u] += (cr - cl + 1) * k;
        tag[u] += k;
        maxn[u] += k;
    }
    auto pushdown(int u, int cl, int cr) -> void {
        if (tag[u] == 0) return;
        int mid = (cl + cr) >> 1;
        pushtag(lc(u), cl, mid, tag[u]), pushtag(rc(u), mid + 1, cr, tag[u]);
        tag[u] = 0;
    }
    auto modify(int u, int tl, int tr, int nl, int nr, int k) -> void {
        if (tl <= nl && nr <= tr) {
            pushtag(u, nl, nr, k);
            return;
        }
        pushdown(u, nl, nr);
        int mid = (nl + nr) >> 1;
        if (tl <= mid) modify(lc(u), tl, tr, nl, mid, k);
        if (tr > mid) modify(rc(u), tl, tr, mid + 1, nr, k);
        c[u] = c[lc(u)] + c[rc(u)];
        maxn[u] = max(maxn[lc(u)], maxn[rc(u)]);
    }
    auto query(int u, int tl, int tr, int nl, int nr) -> int {
        if (tl <= nl && nr <= tr) {
            return maxn[u];
        }
        pushdown(u, nl, nr);
        int ans = 0, mid = (nl + nr) >> 1;
        if (tl <= mid) ans = max(ans, query(lc(u), tl, tr, nl, mid));
        if (tr > mid) ans = max(ans, query(rc(u), tl, tr, mid + 1, nr));
        return ans;
    }
    #undef lc
    #undef rc
} Seg1;

auto solB() -> void {
    // smx, zfx & y = x
    int minn = 1e9, maxn = 0;
    for (int i = 1; i <= n; ++i) {
        Seg1.modify(1, a[i], b[i], 1, 2 * n, 1);
        maxn = max(maxn, b[i]);
        minn = min(minn, a[i]);
        cout << Seg1.query(1, minn, maxn, 1, 2 * n) << "\n";
    }
}

auto solA() -> void {
    for (int i = 1; i <= n; ++i) cout << "1\n";
}

struct BIT {
    int lim, t[N];
    auto init(int n) -> void {
        lim = n;
    }
    auto modify(int x, int k) -> void {
        for (; x <= lim; x += x & -x) t[x] += k;
    }
    auto query(int x) -> int {
        int ans = 0;
        for (; x; x -= x & -x) ans += t[x];
        return ans;
    }
    auto kth(int k) -> int {
        int x = 0;
        for (int d = 1 << 21; d; d >>= 1) {
            if (x + d <= lim && t[x + d] < k) {
                x += d;
                k -= t[x];
            }
        }
        return x + 1;
    }
} BitA, BitB, BitY;

int pos[N];
bool rev[N];

struct SegTree2 {
    int maxn[N * 4], tag[N * 4];
    #define lc(u) u << 1
    #define rc(u) u << 1 | 1
    auto init(int n) -> void {
        fill(maxn, maxn + n * 4 + 5, -inf);
        fill(tag, tag + n * 4 + 5, 0);
    }
    auto pushtag(int u, int k) -> void {
        maxn[u] += k;
        tag[u] += k;
    }
    auto pushdown(int u) -> void {
        if (tag[u] == 0) return;
        pushtag(lc(u), tag[u]);
        pushtag(rc(u), tag[u]);
        tag[u] = 0;
    }
    auto modify(int u, int tl, int tr, int nl, int nr, int k) -> void {
        if (tl <= nl && nr <= tr) {
            pushtag(u, k);
            return;
        }
        pushdown(u);
        int mid = (nl + nr) >> 1;
        if (tl <= mid) modify(lc(u), tl, tr, nl, mid, k);
        if (tr > mid) modify(rc(u), tl, tr, mid + 1, nr, k);
        maxn[u] = max(maxn[lc(u)], maxn[rc(u)]);
    }
    auto change(int u, int p, int nl, int nr, int k) -> void {
        if (nl == nr) {
            maxn[u] = k;
            return;
        }
        pushdown(u);
        int mid = (nl + nr) >> 1;
        if (p <= mid) change(lc(u), p, nl, mid, k);
        else change(rc(u), p, mid + 1, nr, k);
        maxn[u] = max(maxn[lc(u)], maxn[rc(u)]);
    }
    #undef lc
    #undef rc
} Seg2;

auto sol() -> void {
    set<prt> st;
    int m = 2 * n;
    BitA.init(m), BitB.init(m), BitY.init(m);
    Seg2.init(m);
    auto insp = [&](int x, int y, bool type) -> bool {
        rev[x] = type;
        auto it = st.lower_bound({x, -inf});
        if (it != st.end() && it->second < y) return false;
        while (it != st.begin()) {
            auto jt = prev(it);
            if (jt->second < y) break;
            int xx = jt->first, yy = jt->second;
            BitY.modify(yy, -1);
            if (rev[xx]) Seg2.change(1, xx, 1, m, -inf);
            st.erase(jt);
        }
        st.emplace_hint(it, x, y);
        BitY.modify(y, 1);
        pos[y] = x;
        return true;
    };
    for (int i = 1; i <= n; ++i) {
        int x = min(a[i], b[i]);
        int y = max(a[i], b[i]);
        bool okk = insp(x, y, a[i] > b[i]);
        if (a[i] < b[i]) {
            Seg1.modify(1, a[i], b[i], 1, m, 1);
            int cnt = BitY.query(b[i] - 1);
            if (cnt) {
                int yy = BitY.kth(cnt);
                int r = pos[yy];
                if (a[i] < r) {
                    Seg2.modify(1, a[i] + 1, r, 1, m, 1);
                }
            }
            BitA.modify(a[i], 1);
            BitB.modify(b[i], 1);
        } else if (okk) {
            int val = 1 + BitA.query(x - 1) - BitB.query(y - 1);
            Seg2.change(1, x, 1, m, val);
        }
        cout << max(Seg1.maxn[1], Seg2.maxn[1]) << "\n";
    }
}

auto main() -> signed {
    ios::sync_with_stdio(false);
    cin.tie(nullptr), cout.tie(nullptr);
    cin >> c >> n;
    for (int i = 1; i <= n; ++i) cin >> a[i] >> b[i];
    if (c == 4 || c == 13 || c == 7) {
        return solB(), 0;
    }
    if (c == 12) {
        return solA(), 0;
    }
    sol();
}
```

::::
