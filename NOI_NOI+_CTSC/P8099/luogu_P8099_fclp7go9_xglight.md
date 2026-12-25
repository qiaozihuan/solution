## 前置

1. 拓扑排序

2. 可持久化权值线段树（主席树）

## 解法

观察题面，我们希望高度小的尽可能在前面。

但不难发现，对于两个草堆 $i,j$，若 $i<j$ 且 $|h_i-h_j|>k$，则 $i$ 一定在 $j$ 前面。

联系 [P8100](https://www.luogu.com.cn/problem/P8100)，不妨从 $i$ 向 $j$ 连边，这样就确定了每个草堆的先后次序。

连出来的图一定是 DAG，跑一遍拓扑排序即可。

拓扑的注意事项：每次要优先取**原来就有的点**（草堆的点）。

不过还有一个问题，$N$ 是 $10^5$ 级别，边数太多，可能会 MLE+TLE。

我选择的是主席树优化连边，不会的可以看[P3834 【模板】可持久化线段树](https://www.luogu.com.cn/problem/P3834)。

具体来说，将草堆以高度为关键字从小到大排序。

遍历所有草堆，每次先二分查找前面所有满足 $|h_i-h_j|>k$ 的草堆，可分两段查询（$(h_i-h_j)>k$ 和 $(h_j-h_i)>k$），将这两段区间向草堆编号连边。

再将新草堆插入主席树，注意要将旧树向新树连边。

这样你就能收获 $O(n \log n)$ 的飞快解法。

```cpp
#include <algorithm>
#include <cstdio>
#include <queue>
using namespace std;
const int N = 1e5 + 5;
int n, k;
int h[N];
struct edge {
    int to, nt;
} e[N << 6];
int hd[N << 5], in[N << 5], tot;
inline void add(int u, int v) { e[++tot] = {v, hd[u]}, in[v]++, hd[u] = tot; }
void uadd(int u, int v) { add(u, v), add(v, u); }
int cnt; // 主席树节点数量
struct seg_node {
    int ls, rs, siz; //左儿子，右儿子，子树大小
};
struct segtree {
    int rt[N];
    seg_node tr[N << 5]; //32倍空间
    void push_up(int x) {
        int ls = tr[x].ls, rs = tr[x].rs;
        if (tr[ls].siz) add(ls, x);
        if (tr[rs].siz) add(rs, x);
        tr[x].siz |= tr[ls].siz, tr[x].siz |= tr[rs].siz;
    }
    void build_tree(int &x, int l, int r) {
        if (!x) x = ++cnt; //用了动态开点
        if (l == r) return;
        int mid = (l + r) >> 1;
        build_tree(tr[x].ls, l, mid), build_tree(tr[x].rs, mid + 1, r);
        push_up(x);
    }
    void insert(int &x, int y, int l, int r, int p, int id) {
        if (!x) x = ++cnt;
        if (l == r) {
            add(id, x), tr[x].siz = 1;
            return;
        }
        tr[x] = tr[y];
        int mid = (l + r) >> 1;
        if (p <= mid) {
            tr[x].ls = 0;
            insert(tr[x].ls, tr[y].ls, l, mid, p, id);
            if (tr[tr[y].ls].siz) add(tr[y].ls, tr[x].ls); //要由旧树向新树连边
        } else {
            tr[x].rs = 0;
            insert(tr[x].rs, tr[y].rs, mid + 1, r, p, id);
            if (tr[tr[y].rs].siz) add(tr[y].rs, tr[x].rs);
        }
        push_up(x);
    }
    void link(int x, int l, int r, int L, int R, int p) {
        if ((!x) || (!tr[x].siz) || (L > R)) return;
        if (L <= l && r <= R) {
            add(x, p); //区间向点连边
            return;
        }
        int mid = (l + r) >> 1;
        if (L <= mid) link(tr[x].ls, l, mid, L, R, p);
        if (R > mid) link(tr[x].rs, mid + 1, r, L, R, p);
    }
};
segtree tree;
int tmp[N], len;

struct node {
    int id;
    bool operator<(const node x) const {
        if (id > n || x.id > n) return id <= n; //优先选择原来就有的节点
        return h[id] > h[x.id];
    };
};
priority_queue<node> q;
void topsort() {
    for (int i = 1; i <= n; i++)
        if (in[i] == 0) q.push({i});
    while (!q.empty()) {
        int u = q.top().id;
        q.pop();
        if (u <= n) printf("%d\n", h[u]);
        for (int i = hd[u]; i; i = e[i].nt) {
            int v = e[i].to;
            if (--in[v] == 0) q.push({v});
        }
    }
}
int main() {
    scanf("%d%d", &n, &k), cnt = n;
    for (int i = 1; i <= n; i++)
        scanf("%d", &h[i]), tmp[++tmp[0]] = h[i];
    sort(tmp + 1, tmp + 1 + tmp[0]);
    len = unique(tmp + 1, tmp + 1 + tmp[0]) - tmp - 1; // 离散化去重，len为离散化后数组的长度
    tree.build_tree(tree.rt[0], 1, len);               // 建树
    int id = lower_bound(tmp + 1, tmp + 1 + len, h[1]) - tmp;
    tree.insert(tree.rt[1], tree.rt[0], 1, len, id, 1);
    for (int i = 2; i <= n; i++) {
        int l = lower_bound(tmp + 1, tmp + 1 + len, h[i] - k) - tmp - 1;
        int r = upper_bound(tmp + 1, tmp + 1 + len, h[i] + k) - tmp;                              //查找区间
        tree.link(tree.rt[i - 1], 1, len, 1, l, i), tree.link(tree.rt[i - 1], 1, len, r, len, i); //由区间向点连边
        id = lower_bound(tmp + 1, tmp + 1 + len, h[i]) - tmp;
        tree.insert(tree.rt[i], tree.rt[i - 1], 1, len, id, i); // 插入草堆
    }
    topsort(); // 拓扑
    return 0;
}
```
