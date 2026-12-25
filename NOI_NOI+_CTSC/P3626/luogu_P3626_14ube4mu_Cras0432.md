### P3626

树上倍增做法。

对于第一个问题可 dp / 贪心解决。对于 dp，将线段按右端点排序后在右端点处统计，需要做带修前缀 $\max$，树状数组维护。对于贪心，以右端点为第一关键字，左端点为第二关键字排序，从第一条线段开始，能选就选。

第二个问题要求**排序后**字典序最小， 此时 dp 转移要记录一个二元组 $(id, S)$ 表示当前点编号和当前字符串。由于每次都是从前向后转移，最后会形成一个森林结构，倍增可支持动态添加叶子。但此时直接倍增 Hash 就寄了，因为题面要求的是**排序后**字典序最小。实际处理则更加简单，因为字符集即节点编号是不重的，对于两个字符串长度一样的节点，比较其从 lca 分出的两条链的链上编号最小值即可。（Hash 也是可以做的，可持久化线段树 / 平衡树支持有序插入，但空间是 $O(n \log n)$ 的。）

最后，直接套个线段树 / 树状数组维护时间复杂度会达到 $O(n \log^2 n)$，因为每次比较两个二元组是 $O(\log n)$ 的。

（写完才想到右端点是单调的，可以记一下前缀最小状态，即可做到  $O(n \log n)$）。

下面给出 $O(n \log^2 n)$ 的代码。

```cpp
#include <bits/stdc++.h>
const int N = 2e5 + 10;
struct Node { int w, id; };
struct _Seg {
    int id, L, R; 
    bool operator<(const _Seg &rhs) const {
        return R < rhs.R;
    }
} seg[N];
int n, b[N * 2];
int ans[N];
Node f[N];

int LG (int x) { return x ? std::__lg(x) : -1; }

int fa[20][N], g[20][N], dep[N];
void addLeaf (int u, int pre, int w) {
    fa[0][u] = pre, g[0][u] = u;
    dep[u] = dep[pre] + 1;
    for (int i = 1; i <= LG(dep[u]); ++i) {
        fa[i][u] = fa[i - 1][fa[i - 1][u]];
        g[i][u] = std::min(g[i - 1][u], g[i - 1][fa[i - 1][u]]);
    }
}
int cmpPath (int u, int v) {
    int x, y;
    x = y = n + 1;
    for (int i = LG(dep[u]); ~i; --i) {
        if (fa[i][u] != fa[i][v]) {
            x = std::min(x, g[i][u]);
            y = std::min(y, g[i][v]);
            u = fa[i][u], v = fa[i][v];
        }
    }
    x = std::min(x, g[0][u]), y = std::min(y, g[0][v]);
    return x < y;
}

int Cmp (Node x, Node y) { return x.w == y.w ? cmpPath(x.id, y.id) : x.w > y.w; }

Node t[N * 2];
Node Qry (int x) {
    Node res{0, 0};
    while (x) { if (Cmp(t[x], res)) res = t[x]; x -= (x & -x); }
    return res;
}
void Upd (int x, Node v) {
    while (x <= *b) { if (Cmp(v, t[x])) t[x] = v; x += (x & -x); }
}

int main () {
    std::cin.tie(0)->sync_with_stdio(0);
    std::cin >> n;
    
    for (int i = 1; i <= n; ++i) {
        std::cin >> seg[i].L >> seg[i].R;
        b[++*b] = seg[i].L;
        b[++*b] = seg[i].R;
        seg[i].id = i;
    }
    
    std::sort(b + 1, b + *b + 1);
    *b = std::unique(b + 1, b + *b + 1) - b - 1;
    for (int i = 1; i <= n; ++i) {
        seg[i].L = std::lower_bound(b + 1, b + *b + 1, seg[i].L) - b;
        seg[i].R = std::lower_bound(b + 1, b + *b + 1, seg[i].R) - b;
    }
    
    std::sort(seg + 1, seg + n + 1);
    int mx = 0;
    for (int i = 1; i <= n; ++i) {
        int id = seg[i].id;
        Node t = Qry(seg[i].L - 1);
        mx = std::max(mx, t.w + 1);
        addLeaf(id, t.id > 0 ? t.id : id, t.w + 1);
        Upd(seg[i].R, f[id] = {t.w + 1, id});
    }

    printf("%d\n", mx);
    int now = 0;
    for (int i = 1; i <= n; ++i)
        if (Cmp(f[i], f[now])) now = i;
    int tot = 0;
    ans[++tot] = now;
    while (fa[0][now] != now) now = fa[0][now], ans[++tot] = now;
    std::sort(ans + 1, ans + tot + 1);
    for (int i = 1; i <= tot; ++i)
        printf("%d ", ans[i]);
    puts("");
}
```
