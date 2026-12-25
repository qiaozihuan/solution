## 前记

**[别样的阅读体验](https://www.cnblogs.com/Charllote/p/23761460)**

![](https://cdn.luogu.com.cn/upload/image_hosting/6brnkvlz.webp)

## 思路

首先考虑手摸，容易发现女装若干次可以等效于一次女装。

:::info[证明]
首先你发现原命题等价于女装若两次可以等效于一次女装，应为可以通过这个一直合并，知道变成一次女装。

设原来的序列为 $[1, n]$。

考虑在 $p$ 做一次女装，$[1,p](p,n]$ 变成 $[p,1](n,p]$。

再在 $q$ 做一次女装（不妨设 $q<p$，其他同理），$[p,q)[q,1](n,p]$ 变成 $[q,p)(p,n][1,q]$。

可以发现这等价于在 $q$ 做一次女装。

在题解区你还可以见到一些更聪明的证明方法，就是考虑一次女装操作就是把一段区间连成环转一下再把环割开，显然可以发现上面的性质。
:::

知道这个之后发现答案就只有两种：

1. 本来就在区间中的连续段；
2. 由于女装而被翻转到中间拼在一起的连续段，但是前提是 $k>0$。

于是你使用线段树维护左右连续段的颜色与长度，区间中的最长连续段，是否整个区间是同一色即可。具体节点合并和实现可以参考下方代码。

## 代码

```cpp
#include <bits/stdc++.h>
using namespace std;

const int N = 3e5 + 5;
int n, m, a[N];

struct SegmentTree_Node {
#define stn SegmentTree_Node
    int sl, cl, sr, cr, mx;
    bool sm;
    stn(int _sl = 0, int _cl = 0, int _sr = 0, int _cr = 0, int _mx = 0, bool _sm = false) : sl(_sl), cl(_cl), sr(_sr), cr(_cr), mx(_mx), sm(_sm) {}
    // 获取答案
    int dm(int x) { 
        // 第 1 类答案
        int res = mx;
        // 第 2 类答案
        if (!sm && cl == cr && x) res = max(res, sl + sr);
        return res;
    }
    // 合并节点
    stn operator*(const stn &b) const {
        // 首先从之前的节点继承信息
        stn res(sl, cl, b.sr, b.cr, mx < b.mx ? b.mx : mx, sm & b.sm & (cl == b.cl));
        // 如果左右是纯色的那么左右连续段可以扩展到旁边
        if (sm && cl == b.cl) res.sl += b.sl;
        if (b.sm && cr == b.cr) res.sr += sr;
        // 如果中间部分的颜色相同，可以更新答案
        if (cr == b.cl) res.mx = max(res.mx, sr + b.sl);
        return res;
    }
} ;
struct SegmentTree {
    stn tr[N << 2];
    int tag[N << 2];
    // 更新节点信息
    void pushUp(int u) { tr[u] = tr[u << 1] * tr[u << 1 | 1]; }
    // 把 u 节点所在区间染成 x
    void fix(int u, int l, int r, int x) {
        int len = r - l + 1;
        tr[u] = {len, x, len, x, len, true};
        tag[u] = x;
    }
    // 下传懒标记
    void pushDown(int u, int l, int r) {
        if (tag[u]) {
            int mid = (l + r) >> 1;
            // 跟新左右节点
            fix(u << 1, l, mid, tag[u]);
            fix(u << 1 | 1, mid + 1, r, tag[u]);
            // 清除标记
            tag[u] = 0;
        }
    }
    // 建树
    void build(int u = 1, int l = 1, int r = n) {
        if (l == r) return fix(u, l, r, a[l]);
        int mid = (l + r) >> 1;
        build(u << 1, l, mid), build(u << 1 | 1, mid + 1, r);
        pushUp(u);
    }
    // 区间修改
    void update(int ul, int ur, int x, int u = 1, int l = 1, int r = n) {
        if (ul <= l && r <= ur) return fix(u, l, r, x);
        pushDown(u, l, r);
        int mid = (l + r) >> 1;
        if (ul <= mid) update(ul, ur, x, u << 1, l, mid);
        if (mid < ur) update(ul, ur, x, u << 1 | 1, mid + 1, r);
        pushUp(u);
    }
    // 区间查询
    stn query(int ql, int qr, int u = 1, int l = 1, int r = n) {
        if (ql <= l && r <= qr) return tr[u];
        pushDown(u, l, r);
        int mid = (l + r) >> 1;
        // 这么写的原因是我懒得找一个 SegmentTree_Node x 使得 x * a = a
        // 所以在这里按区间与查询的关系分 3 种情况讨论
        if (qr <= mid) return query(ql, qr, u << 1, l, mid);
        if (mid < ql) return query(ql, qr, u << 1 | 1, mid + 1, r);
        return query(ql, qr, u << 1, l, mid) * query(ql, qr, u << 1 | 1, mid + 1, r);
    }
} st;

signed main() {
    cin.tie(nullptr)->sync_with_stdio(false);

    cin >> n >> m;
    for (int i = 1; i <= n; i++) cin >> a[i];

    st.build();
    while (m--) {
        char ch; int l, r, x; cin >> ch >> l >> r >> x;
        if (ch == 'R') st.update(l, r, x);
        else cout << query(l, r).dm(x) << '\n';、
    }

    return 0;
}
```

## 后记

~~我都可以想出来难度应该不高吧~~，感觉是青到蓝左右，和小白逛公园有点像。

~~点赞破 $30$ 私信我女装？~~
