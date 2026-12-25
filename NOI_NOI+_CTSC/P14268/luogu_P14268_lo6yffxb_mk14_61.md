好久没写过题解了哈，过来写一发团队题单里的题。

一句话题意：有 01 序列，维护区间修和历史区间全为 1 的个数。

## 思路

直接维护肯定做不了，存每个区间的状态空间也炸了，于是一个经典的想法是把区间个数转换为序列全局和。

具体的，记 $f_x$ 表示最小的位置满足历史上某时刻存在 $[f_x, x]$ 全为 $1$，答案即为 $\sum\limits_{i=1}^{n} i - f_i + 1$，于是我们只要维护 $f_x$ 的全局和即可。

为了下文记述方便设 $g_i$，表示当前满足 $[g_i, i]$ 全为 1 的最小位置。考虑修改会对 $g$ 产生什么影响，$c=0$ 肯定是没有影响的，若 $c=1$ 则可以找到最大的区间 $[l', r']$ 满足修改后 $[l', r']$ 全为 1，对 $g$ 的影响就是令 $g_i = l'(i \in [l', r'])$，对 $f$ 的影响当然是实时取 $\min$ 了，这个就是支持查全局历史最小和与区间修的吉司机板子。

那么如何找到 $[l', r']$ 呢？这个也是简单的，新开一颗线段树维护当前全为 1 的最大前缀与后缀长度，线段树二分即可。

还有一种做法是直接拎出区间 $[1, l-1]$ 在线段树上代表的节点顺序判断（设要找 $l'$）这种比我的好看但是懒得改了。

## 代码

长长长。

```c++
#include<bits/stdc++.h>
#define int long long
#define ls (u * 2)
#define rs (u * 2 + 1)
#define mid (l + r >> 1)
using namespace std;
const int N = 1e6 + 7, INF = 1e18;
int n, q, a[N];
struct Segtree1 {//一颗支持区间取min和查全局和的线段树
    struct node {
        int l, r;
        int tag;//最大值加法tag
        int mx, se;//最大值与次大值
        int cnt, sum;//最大值数量与区间和
    }tr[N << 3];
    void push_up(int u) {
        tr[u].sum = tr[ls].sum + tr[rs].sum;
        tr[u].mx = max(tr[ls].mx, tr[rs].mx);
        if (tr[ls].mx == tr[rs].mx) {
            tr[u].se = max(tr[ls].se, tr[rs].se);
            tr[u].cnt = tr[ls].cnt + tr[rs].cnt;
        }
        else if (tr[ls].mx < tr[rs].mx) {
            tr[u].se = max(tr[ls].mx, tr[rs].se);
            tr[u].cnt = tr[rs].cnt;
        }
        else {
            tr[u].se = max(tr[ls].se, tr[u].mx);
            tr[u].cnt = tr[ls].cnt;
        }
    }
    void chance(int u, int tag) {
        tr[u].mx = tr[u].mx + tag;
        tr[u].tag += tag;
        tr[u].sum = tr[u].sum + tr[u].cnt * tag, tr[u].r - tr[u].l + 1;
    }
    void push_down(int u) {
        int mx = max(tr[ls].mx, tr[rs].mx);
        if (tr[ls].mx == mx)
            chance(ls, tr[u].tag);
        if (tr[rs].mx == mx)
            chance(rs, tr[u].tag);
        tr[u].tag = 0;
    }
    void build(int u, int l, int r) {
        tr[u].l = l, tr[u].r = r;
        if (l == r) {
            tr[u].mx = tr[u].sum = l + 1;
            tr[u].se = -INF, tr[u].cnt = 1;
            return;
        }
        build(ls, l, mid);
        build(rs, mid + 1, r);
        push_up(u);
    }
    void update_min(int u, int ml, int mr, int x) {
        int l = tr[u].l, r = tr[u].r;
        // cerr << l << ' ' << r << ' ' << ml << ' ' << mr << ' ' << tr[u].mx << '\n';
        if (tr[u].mx <= x)
            return;
        if (ml <= l && r <= mr && tr[u].se < x) {
            chance(u, -(tr[u].mx - x));
            return;
        }
        push_down(u);
        if (ml <= mid)
            update_min(ls, ml, mr, x);
        if (mid + 1 <= mr)
            update_min(rs, ml, mr, x);
        push_up(u);
    }
    int get_sum(){
        return tr[1].sum;
    }
    void out(int u) {
        int l = tr[u].l, r = tr[u].r;
        cerr << l << ' ' << r << ' ' << tr[u].sum << ' ' << tr[u].mx << ' ' << tr[u].tag << '\n';
        if (l == r)
            return;
        out(ls), out(rs);
        if (u == 1)
            cerr << '\n';
    }
}tr1;
struct Segtree2 {//一颗维护原序列的线段树
    struct node {
        int l, r;
        int tag;//为-1代表没有值，否则代表要修为tag
        int llen, rlen;//从左/右端点出发的1段长
    }tr[N << 3];
    void push_up(int u) {
        int l = tr[u].l, r = tr[u].r;
        tr[u].llen = tr[ls].llen;
        if (tr[ls].llen == mid - l + 1)
            tr[u].llen += tr[rs].llen;
        tr[u].rlen = tr[rs].rlen;
        if (tr[rs].rlen == r - mid)
            tr[u].rlen += tr[ls].rlen;
    }
    void chance(int u, int tag) {
        if (tag == 1)
            tr[u].llen = tr[u].rlen = tr[u].r - tr[u].l + 1;
        else
            tr[u].llen = tr[u].rlen = 0;
        tr[u].tag = tag;
    }
    void push_down(int u) {
        if (tr[u].tag == -1)
            return;
        chance(ls, tr[u].tag);
        chance(rs, tr[u].tag);
        tr[u].tag = -1;
    }
    void build(int u, int l, int r) {
        tr[u].l = l, tr[u].r = r, tr[u].tag = -1;
        if (l == r) {
            tr[u].llen = tr[u].rlen = a[l];
            return;
        }
        build(ls, l, mid);
        build(rs, mid + 1, r);
        push_up(u);
    }
    void update(int u, int ml, int mr, int x) {
        int l = tr[u].l, r = tr[u].r;
        if (ml <= l && r <= mr) {
            chance(u, x);
            return;
        }
        push_down(u);
        if (ml <= mid)
            update(ls, ml, mr, x);
        if (mid + 1 <= mr)
            update(rs, ml, mr, x);
        push_up(u);
    }
    int get_l(int u, int w) {
        if (w == 0)
            return 0;
        int l = tr[u].l, r = tr[u].r;
        if (r <= w)
            return tr[u].rlen;
        push_down(u);
        if (w <= mid)
            return get_l(ls, w);
        int x = get_l(rs, w);
        if (x == w - mid)
            return get_l(ls, w) + x;
        return x;
    }
    int get_r(int u, int w) {
        if (w == n + 1)
            return 0;
        int l = tr[u].l, r = tr[u].r;
        if (w <= l)
            return tr[u].llen;
        push_down(u);
        if (mid + 1 <= w)
            return get_r(rs, w);
        int x = get_r(ls, w);
        if (x == mid - w + 1)
            return get_r(rs, w) + x;
        return x;
    }
}tr2;
signed main() {
    cin >> n >> q;
    for (int i = 1; i <= n; i ++) {
        char x;
        cin >> x;
        a[i] = x - '0';
    }
    tr1.build(1, 1, n);
    tr2.build(1, 1, n);
    for (int i = 1; i <= n; i ++) {
        if (!a[i])
            continue;
        int j = i;
        while (a[j + 1])
            j ++;
        tr1.update_min(1, i, j, i);
        i = j;
    }
    cout << n * (n + 1) / 2 - tr1.get_sum() + n << '\n';
    while (q --) {
        int l, r, c;
        cin >> l >> r >> c;
        tr2.update(1, l, r, c);
        if (c) {
            int L = l - tr2.get_l(1, l - 1);
            int R = r + tr2.get_r(1, r + 1);
            // cerr << L << ' ' << R << '\n';
            tr1.update_min(1, L, R, L);
        }
        cout << n * (n + 1) / 2 - tr1.get_sum() + n << '\n';
    }
    return 0;
}
```
