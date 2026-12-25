很神奇的思路。

一次删除只可能影响其到根节点的路径上的节点的重边，且设这个受影响的节点为 $u$，删除的节点为 $x$，一定满足 $siz_x\le\dfrac{siz_u}{2}$。（$siz_x$ 表示 $x$ 的子树大小）

显然，从 $x$ 到根节点（记为 $rt$）的路径上的节点的子树大小一定单调递增，所以考虑二分找到满足 $siz_x\le\dfrac{siz_u}{2}$ 的深度最小的点 $v$，判断其是否会变为轻儿子（即其父亲的重儿子是否是 $v$，**注意要特判其父亲只有一个儿子 $v$ 的情况**）。然后将 $rt$ 设为 $v$，继续操作直到所有点都不满足条件。

复杂度应该是 $O(\log^2n)$，因为每次操作会进行一次二分，并导致 $siz_{rt}$ 减半，$siz_{rt}$ 的最大值为 $n$。


代码如下，线段树常数大。

```cpp
#include <iostream>

#define int long long

using namespace std;

int n, q;
struct node {
    int l, r;
} a[200005];
int top[200005];
int siz[200005];
int dep[200005];
int f[200005];
int son[200005];
int dfn[200005], dfn_clock;
int nfd[200005];
int low[200005];

static inline void dfs1(int u, int fa) {
    f[u] = fa;
    dep[u] = dep[fa] + 1;
    siz[u] = 1;
    if (a[u].l) {
        dfs1(a[u].l, u);
        siz[u] += siz[a[u].l];
        son[u] = a[u].l;
    }
    if (a[u].r) {
        dfs1(a[u].r, u);
        siz[u] += siz[a[u].r];
        if (siz[a[u].r] > siz[son[u]]) {
            son[u] = a[u].r;
        }
    }
}

static inline void dfs2(int u) {
    dfn[u] = low[u] = ++dfn_clock;
    nfd[dfn_clock] = u;
    if (!son[u]) {
        return;
    }
    top[son[u]] = top[u];
    dfs2(son[u]);
    if (a[u].l && a[u].l != son[u]) {
        top[a[u].l] = a[u].l;
        dfs2(a[u].l);
        low[u] = max(low[u], low[a[u].l]);
    }
    if (a[u].r && a[u].r != son[u]) {
        top[a[u].r] = a[u].r;
        dfs2(a[u].r);
        low[u] = max(low[u], low[a[u].r]);
    }
}

// 线段树维护区间没有被删的点的个数
int d[800005];
static inline void pushup(int p) {
    d[p] = d[p << 1] + d[p << 1 | 1];
}
static inline void build(int s, int t, int p) {
    if (s == t) {
        d[p] = 1;
        return;
    }
    int mid = (s + t) >> 1;
    build(s, mid, p << 1);
    build(mid + 1, t, p << 1 | 1);
    pushup(p);
}
static inline void update(int x, int s, int t, int c, int p) {
    if (s == t) {
        d[p] += c;
        return;
    }
    int mid = (s + t) >> 1;
    if (x <= mid)
        update(x, s, mid, c, p << 1);
    else
        update(x, mid + 1, t, c, p << 1 | 1);
    pushup(p);
}
static inline int query(int l, int r, int s, int t, int p) {
    if (l == 0 || r == 0) {
        return 0;
    }
    if (l <= s && r >= t) {
        return d[p];
    }
    int mid = (s + t) >> 1;
    int ret = 0;
    if (l <= mid) {
        ret += query(l, r, s, mid, p << 1);
    }
    if (r > mid) {
        ret += query(l, r, mid + 1, t, p << 1 | 1);
    }
    return ret;
}

static inline int find(int x, int d) { // 找到节点 x 深度为 d 的祖先
    while (dep[top[x]] > d)
        x = f[top[x]];
    return nfd[dfn[x] - dep[x] + d];
}

signed main() {
#ifndef ONLINE_JUDGE
    freopen("P5773.in", "r", stdin);
#endif
    ios::sync_with_stdio(false);
    cin.tie(0);
    cout.tie(0);
    cin >> n;
    for (int i = 1; i <= n; ++i) {
        cin >> a[i].l >> a[i].r;
    }
    dfs1(1, 0);
    top[1] = 1;
    dfs2(1);
    build(1, n, 1);
    int tot = 0;
    for (int i = 1; i <= n; ++i) { // 处理第一次询问的结果
        tot += son[i];
    }
    cout << tot << endl;
    cin >> q;
    while (q--) {
        int x;
        cin >> x;
        int rt = 1;
        update(dfn[x], 1, n, -1, 1); // 标记这个点已被删除 WA
        while (true) {
            int l = dep[rt] + 1, r = dep[x]; // 二分这个节点的深度
                                             // 其具有单调性 因为深度越小，子树大小越大
            int ans = 0;
            int rtq = query(dfn[rt], dfn[rt] + siz[rt] - 1, 1, n, 1) / 2;
            while (l <= r) {
                int mid = (l + r) >> 1;
                int p = find(x, mid);
                if (query(dfn[p], dfn[p] + siz[p] - 1, 1, n, 1) <= rtq) {
                    ans = mid;
                    r = mid - 1;
                } else {
                    l = mid + 1;
                }
            }
            if (!ans) {
                break;
            }
            int x1 = find(x, ans);
            int x2;
            if (a[f[x1]].l == x1) {
                x2 = a[f[x1]].r;
            } else {
                x2 = a[f[x1]].l;
            }
            int x1q = query(dfn[x1], dfn[x1] + siz[x1] - 1, 1, n, 1);
            int x2q = query(dfn[x2], dfn[x2] + siz[x2] - 1, 1, n, 1);
            if (son[f[x1]] == x1) {
                if (x1q + 1 == x2q) {
                    tot += x2 - x1; // 把 x2 设为重边
                    son[f[x1]] = x2;
                } else if (!x1q && !x2q) { // 没有孩子
                    tot -= x1;             // 直接从答案里删除
                    son[f[x1]] = 0;
                }
            }
            rt = x1;
        }
        cout << tot << endl;
    }
    return 0;
}
```
