# P4865 题解

## 题意简述

给定一颗无根树，边带权，要求回答若干次询问，形如：有多少对点之间的路径不经过边权 $\ge x$ 的边以及第 $i$ 条边。

## 分析

先考虑边权问题，很容易想到把询问离线，将边按边权从小到大加入的过程中查询。可以用并查集合并，查询时只需知道所有连通块的大小即可。一个大小为 $siz$ 的连通块对答案的贡献为 $siz*(siz-1)$。

但是棘手的是删除特定边的需求，这不是并查集支持的操作。

我们可以发现题面中一个不同寻常的点——数据保证不同的 $K_i$ 最多只有 $10^3$ 个。出题人不会无缘无故设计这个性质。

设不同的 $K_i$ 的数量为 $k$。我们发现 $O(nk)$ 是一个可接受的复杂度。这意味着我们可以建出 $k$ 个并查集，每个并查集有一条不能添加的边。每次合并时，我们遍历所有能合并的并查集并合并，这是 $O(k)$ 的。对于每个询问，让它在有着相同禁忌的并查集里查询即可。

复杂度还有最后一个瓶颈——如果在并查集里暴力搜出所有连通块的大小是 $O(n)$ 的，$O(nm)$ 在较为严格的时限下无法通过（或许有卡常大佬能卡过？）。注意到我们真正想要的不是每个连通块的大小，而是处理后的值。因此，我们可以在合并的过程中 $O(1)$ 维护这个式子的值。这样，最后的查询也是 $O(1)$ 的。

## 代码实现

对了，即便是 $O(nk)$ 的做法也要卡常才能过，把并查集寻根函数改成非递归实现即可。

空间也要卡，注意到两个大数组的值域只到 $n <= 1000 < 2^{16}-1$，所以用 $16$ 位整数存即可。

~~丧心病狂的出题人~~
```
#include <bits/stdc++.h>
#define getchar getchar_unlocked
#define ls (i << 1)
#define rs (i << 1 | 1)
#define mid ((l + r) >> 1)
template <typename T>
inline void read(T &x) {
    x = 0; T f = 1; char ch = getchar();
    while (!isdigit(ch)) {if (ch == '-') f = -1; ch = getchar();}
    while (isdigit(ch)) {x = x * 10 + (ch - '0'); ch = getchar();}
    x *= f;
}
template <typename T>
inline void print(T x, char suf = 0) {
    if (x < 0) {putchar('-'); x = -x;}
    if (x > 9) print(x / 10, 0);
    putchar(x % 10 + '0');
    if(suf) putchar(suf);
}
using namespace std;
const int K = 1e3 + 5;
const int N = 1e4 + 5;
const int M = 1e4 + 5;
int m, n, k, id[K], num[N], ans[M], ans_arr[K];
short fa[K][N], siz[K][N];
struct edge {
    int u, v, w, id;
} e[N];
struct qry {
    int w, id, idx;
} q[M];
int find(int k, int x) {
    int root = x;
    while (root != fa[k][root]) {
        root = fa[k][root];
    }
    while (x != root) {
        int next = fa[k][x];
        fa[k][x] = root;
        x = next;
    }
    return root;
}
void merge(int k, int x, int y) {
    int fx = find(k, x), fy = find(k, y);
    if (fx == fy) return;
    if (siz[k][fx] < siz[k][fy]) swap(fx, fy);
    ans_arr[k] += 2 * siz[k][fx] * siz[k][fy];
    fa[k][fy] = fx;
    siz[k][fx] += siz[k][fy];
}
void init() {
    for (int i = 1; i <= k; i++) {
        for (int j = 1; j <= n; j++) {
            fa[i][j] = j;
            siz[i][j] = 1;
        }
        ans_arr[i] = 0;
    }
}
signed main() {
    read(m), read(n);
    for (int i = 1; i < n; i++) {
        read(e[i].u), read(e[i].v), read(e[i].w);
        e[i].id = i;
    }
    set<int> st;
    for (int i = 1; i <= m; i++) {
        read(q[i].w), read(q[i].id);
        q[i].idx = i;
        st.insert(q[i].id);
    }
    sort(e + 1, e + n,
        [](edge a, edge b) -> bool {
            return a.w < b.w;
        }
    );
    sort(q + 1, q + m + 1,
        [](qry a, qry b) -> bool {
            return a.w < b.w;
        }
    );
    for (int x : st) {
        k++;
        id[k] = x;
        num[x] = k;
    }
    init();
    int p = 1;
    for (int i = 1; i <= m; i++) {
        while (p < n && e[p].w < q[i].w) {
            for (int j = 1; j <= k; j++) {
                if (e[p].id == id[j]) continue;
                merge(j, e[p].u, e[p].v);
            }
            p++;
        }
        ans[q[i].idx] = ans_arr[num[q[i].id]];
    }
    for (int i = 1; i <= m; i++) {
        print(ans[i], '\n');
    }
    return 0;
}
```
