> 给出 $n$ 个有 $a_i,b_i$ 属性的奶龙。
>
> 对于每个前缀，求最大子集，使得 $\min\limits_{i\in S} b_i\ge \max\limits_{j\in S\setminus\{i\}} a_j$。
>
> $n\le 10^6$。$a_i,b_i$ 互不相同。

考虑对于 $a_i<b_i$ 的情况怎么做。

设每个奶龙为坐标系上 $(a_i,b_i)$ 的点，那么答案就是使得 $y\ge k$ 且 $x\le k$ 围成矩形中点数量最多，每次新增点 $(a_i,b_i)$ 相当于对于区间 $[a_i,b_i]$ 加 $1$，查询即全局最大值。把这类点称作一类点。

引入 $a_i>b_i$ 的情况。

两种情况被直线 $l:y=x$ 划分为上下两部分，$a_i<b_i$ 的奶龙在 $l$ 上侧，$a_i>b_i$ 的奶龙在 $l$ 下侧。假设引入此类点 $(p,q)$，那么可以被加入的其他点为如下黄色的矩形区域。把这类点称作二类点。

![](https://cdn.luogu.com.cn/upload/image_hosting/beyk3cb4.png)

可以断言，当且仅当红色区域没有点时，取此类点才会更优，这是因为二类点的贡献至多是 $1$。也就是说，存在 $b_i\in(q,p)\land a_i\in[1,p)$ 或者 $a_i\in(q,p)\land b_i>q$ 的一类点时，就不统计这一贡献。

这个条件等价于任意二类点区间 $[q,p]$ 中不含一类点的端点，可以在两点处直接 $+1$。判断时直接用树状数组查询 $q,p$ 处前缀和是否相同即可。

另外，设两个二类点具有包含关系 $[p,q]\subset [u,v]$，那么显然，后者黄色区域更小，红色区域更大。故取更小的 $[p,q]$ 更优。这样维护的二类点一定没有包含关系的，故构成区间的 $r$ 与 $l$ 是正相关的。因此就可以用 `set` 维护区间。

对于每个区间，只需考虑是否取二类点。可以这样考虑，对于每个二类点 $[p,q]$，可以取的一类点满足 $q\in[a,b]$。由于前文已经排除 $a\in[p,q]$ 的情况，所以这就是对的。类比维护一类点最大贡献的方法，再开一个线段树来维护右端点为 $q$ 的二类点可取一类点的个数 $c$。答案为 $c+1$。

因此答案就是两棵线段树全局最大值的最大值。对于几个点要卡常，所以

```cpp
#include <set>
#include <ctime>
#include <vector>
#include <iostream>
#include <algorithm>

using namespace std;

int n;

struct SegmenTree {
    vector <int> t, lazy;

    #define ls (u << 1)
    #define rs (u << 1 | 1)
    #define mid (l + r >> 1)
    
    void init (int x, int k) { n = x; t.assign (n << 2 | 1, k); lazy.assign (n << 2 | 1, 0); }
    void upd (int u, int k) { t[u] += k; lazy[u] += k; }
    void pushdown (int u) { int& p = lazy[u]; if (p) upd (ls, p), upd (rs, p), p = 0; }
    void pushup (int u) { t[u] = max (t[ls], t[rs]);  }
    void add (int ql, int qr, int k, int u = 1, int l = 1, int r = n) {
        if (l >= ql && r <= qr) return upd (u, k);
        pushdown (u);
        if (ql <= mid) add (ql, qr, k, ls, l, mid);
        if (qr > mid)  add (ql, qr, k, rs, mid + 1, r);
        pushup (u);
    }
    int qry (int q, int u = 1, int l = 1, int r = n) {
        if (l == r) return t[u];
        pushdown (u);
        if (q <= mid) return qry (q, ls, l, mid);
        else          return qry (q, rs, mid + 1, r);
    } 
    void assign (int p, int k, int u = 1, int l = 1, int r = n) {
        if (l == r) return t[u] = k, lazy[u] = 0, void ();
        pushdown (u);
        if (p <= mid) assign (p, k, ls, l, mid);
        else          assign (p, k, rs, mid + 1, r);
        pushup (u);
    } 
} sgt, sgt2;

struct BIT {
    int n;
    vector <int> t;
    void init (int u) { n = u; t.assign (n + 1, 0); }
    void add (int u, int k) { for (; u <= n; u += u & -u) t[u] += k; }
    int qry (int u) { int ret = 0; for (; u; u -= u & -u) ret += t[u]; return ret; }
} bit;

set <int> p;
set < pair <int, int> > s2;

void insert (int l, int r) {
    if (bit.qry (r) - bit.qry (l - 1) > 0) return ;
    if (!s2.empty ()) {
        auto it = s2.lower_bound ({l, 0});
        if (it != s2.end () && it -> second < r) return ; // include others

        if (it != s2.begin ()) {
            auto itr = it;
            -- it;
            while (it != s2.begin () && it -> second > r) sgt2.assign (it -> second, 0), -- it; 
            if (it -> second < r) ++ it;
            else                  sgt2.assign (it -> second, 0);
            s2.erase (it, itr);
        }
    }
    sgt2.assign (r, 1 + sgt.qry (r));
    s2.insert ({l, r});
}

void clear (int l, int r) {
    if (!s2.empty ()) {
        auto it = s2.lower_bound ({l, 0}); 
        if (it != s2.begin ()) {
            auto itr = it;
            it --;
            while (it != s2.begin () && it -> second > l) sgt2.assign (it -> second, 0), -- it;
            if (it -> second < l) ++ it;
            else                  sgt2.assign (it -> second, 0);
            s2.erase (it, itr);
        }
        it = s2.lower_bound ({r, 0});
        if (it != s2.begin ()) {
            auto itr = it;
            it --;
            while (it != s2.begin () && it -> second > r) sgt2.assign (it -> second, 0), -- it;
            if (it -> second < r) ++ it;
            else                  sgt2.assign (it -> second, 0);
            s2.erase (it, itr);
        }
    }
    sgt2.add (l, r, 1);
    sgt.add (l, r, 1);
    bit.add (l, 1); bit.add (r, 1);
}

signed main (void) {

    auto st = clock ();

    int c, a, b; scanf ("%d%d", &c, &n); sgt.init (n << 1, 0); sgt2.init (n, 0); bit.init (n);
    for (int i = 1; i <= n; i += 2) {
        scanf ("%d%d", &a, &b);
        if (a > b) insert (b, a);
        else       clear (a, b);
        printf ("%d\n", max (sgt.t[1], sgt2.t[1]));
    }

    fprintf (stderr, "%.2fms.\n", (clock () - st) * 1000.0 / CLOCKS_PER_SEC);

    return 0;
}
```
