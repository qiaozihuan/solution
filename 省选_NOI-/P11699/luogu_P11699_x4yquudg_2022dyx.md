来点暴力数据结构。

首先是区间合并，我们可以维护每个位置处于第几个区间当中，这样子找到第 $i$ 个区间是线段树二分，合并区间是一个后缀减 $1$，可以轻松维护。

然后是题目要求的答案，首先把 $-h_i$ 单独拿出去前缀和，然后不难发现，假设区间最大值位置为 $p$，则 $p$ 左侧一定有 $d_i = l_i-h_i$，右侧 $d_i = r_i - h_i$，因此只要维护区间内前缀最大值和后缀最大值即可。

考虑如何维护：在区间合并的时候，左侧区间所有点的前缀最大值不变，后缀最大值会对右侧区间的最大值取 $\max$；右侧区间所有点的后缀最大值不变，前缀最大值会对左侧区间的最大值取 $\max$。

因此，这是一个区间取 $\max$ 区间和的形式，大力吉司机线段树维护即可。因为没有区间加操作，复杂度 $O(n \log n)$。

下面是代码：

```cpp

#include <bits/stdc++.h>
using namespace std;
#define int long long
#define fin(x) freopen(#x ".in", "r", stdin);
#define fout(x) freopen(#x ".out", "w", stdout);
#define file(x) fin(x) fout(x)
#define ls (x << 1)
#define rs (ls ^ 1)
#define mid ((l + r) >> 1)
constexpr int N = 1e5 + 5;
constexpr int inf = 0x3f3f3f3f3f3f3f3f;
int n, a[N], pre[N], ST[20][N], pos[20][N];
struct Seg1{
    struct Node { int mnv, mxv, laz; } tree[N << 2];
    void pushup(int x) { tree[x].mnv = min(tree[ls].mnv, tree[rs].mnv), tree[x].mxv = max(tree[ls].mxv, tree[rs].mxv); }
    void update(int x, int y) { tree[x].mnv += y, tree[x].mxv += y, tree[x].laz += y; }
    void pushdown(int x) { update(ls, tree[x].laz), update(rs, tree[x].laz), tree[x].laz = 0; }
    void build(int l, int r, int x) {
        if (l == r) return (tree[x].mnv = tree[x].mxv = l), void();
        build(l, mid, ls), build(mid + 1, r, rs);
        pushup(x);
    }
    void modify(int l, int r, int x, int y, int z) {
        if (y <= l && r <= z) return update(x, -1), void();
        pushdown(x);
        if (y <= mid) modify(l, mid, ls, y, z);
        if (z > mid) modify(mid + 1, r, rs, y, z);
        pushup(x);
    }
    int getfst(int l, int r, int x, int y) {
        if (l == r) return l;
        pushdown(x);
        if (tree[ls].mxv >= y) return getfst(l, mid, ls, y);
        return getfst(mid + 1, r, rs, y);
    }
    int getlst(int l, int r, int x, int y) {
        if (l == r) return l;
        pushdown(x);
        if (tree[rs].mnv <= y) return getlst(mid + 1, r, rs, y);
        return getlst(l, mid, ls, y);
    }
} seg1;
struct Seg2{
    struct Node { int mnv, mnc, sev, sum, laz; } tree[N << 2];
    void pushup(int x) {
        if (tree[ls].mnv == tree[rs].mnv) {
            tree[x].mnv = tree[ls].mnv, tree[x].mnc = tree[ls].mnc + tree[rs].mnc;
            tree[x].sev = min(tree[ls].sev, tree[rs].sev);
            tree[x].sum = tree[ls].sum + tree[rs].sum;
        }
        if (tree[ls].mnv < tree[rs].mnv) {
            tree[x].mnv = tree[ls].mnv, tree[x].mnc = tree[ls].mnc;
            tree[x].sev = min(tree[ls].sev, tree[rs].mnv);
            tree[x].sum = tree[ls].sum + tree[rs].sum;
        }
        if (tree[ls].mnv > tree[rs].mnv) {
            tree[x].mnv = tree[rs].mnv, tree[x].mnc = tree[rs].mnc;
            tree[x].sev = min(tree[ls].mnv, tree[rs].sev);
            tree[x].sum = tree[ls].sum + tree[rs].sum;
        }
    }
    void update(int x, int y) {
        if (y <= tree[x].mnv) return;
        tree[x].sum += tree[x].mnc * (y - tree[x].mnv);
        tree[x].mnv = y, tree[x].laz = y;
    }
    void pushdown(int x) { update(ls, tree[x].laz), update(rs, tree[x].laz), tree[x].laz = 0; }
    void build(int l, int r, int x) {
        if (l == r) return (tree[x].mnv = tree[x].sum = a[l], tree[x].sev = inf, tree[x].mnc = 1), void();
        build(l, mid, ls), build(mid + 1, r, rs);
        pushup(x);
    }
    void modify(int l, int r, int x, int y, int z, int o) {
        if (y <= l && r <= z && o < tree[x].sev) return update(x, o);
        pushdown(x);
        if (y <= mid) modify(l, mid, ls, y, z, o);
        if (z > mid) modify(mid + 1, r, rs, y, z, o);
        pushup(x);
    }
    int query(int l, int r, int x, int y, int z) {
        if (y > z) return 0;
        if (y <= l && r <= z) return tree[x].sum;
        pushdown(x);
        int ret = 0;
        if (y <= mid) ret += query(l, mid, ls, y, z);
        if (z > mid) ret += query(mid + 1, r, rs, y, z);
        return ret; 
    }
} seg2, seg3;
pair <int, int> getmax(int l, int r) {
    int len = __lg(r - l + 1);
    if (ST[len][l] > ST[len][r - (1 << len) + 1]) return make_pair(ST[len][l], pos[len][l]);
    return make_pair(ST[len][r - (1 << len) + 1], pos[len][r - (1 << len) + 1]);
}
signed main() {
    // file(a);
    cin.tie(0) -> sync_with_stdio(false); 
    cin >> n;
    for (int i = 1; i <= n; ++i) cin >> a[i], ST[0][i] = a[i], pos[0][i] = i, pre[i] = pre[i - 1] + a[i];
    for (int i = 1; i < 19; ++i) for (int j = 1; j + (1 << i) - 1 <= n; ++j) {
        if (ST[i - 1][j] > ST[i - 1][j + (1 << (i - 1))]) ST[i][j] = ST[i - 1][j], pos[i][j] = pos[i - 1][j];
        else ST[i][j] = ST[i - 1][j + (1 << (i - 1))], pos[i][j] = pos[i - 1][j + (1 << (i - 1))];
    }
    seg1.build(1, n, 1), seg2.build(1, n, 1), seg3.build(1, n, 1);
    for (int i = 1, x; i < n; ++i) {
        cin >> x;
        int l0 = seg1.getfst(1, n, 1, x), r0 = seg1.getlst(1, n, 1, x), l1 = r0 + 1, r1 = seg1.getlst(1, n, 1, x + 1);
        seg1.modify(1, n, 1, l1, n);
        seg2.modify(1, n, 1, l0, r0, getmax(l1, r1).first), seg3.modify(1, n, 1, l1, r1, getmax(l0, r0).first);
        int p = getmax(l0, r1).second;
        cout << seg3.query(1, n, 1, l0, p) + seg2.query(1, n, 1, p + 1, r1) - (pre[r1] - pre[l0 - 1]) << '\n';
    } 
}

```
