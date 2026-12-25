我们发现从 $1$ 走到 $u$ 整体上沿着 $1$ 到 $u$ 的路径走，但为了保证幸福感非负，有时需要在路径上某个点 $x$ 转出，前往 $x$ 子树中最近的分店。记 $d_x$ 表示 $x$ 子树内离其最近的分店距离，设 $f_u$ 表示从 $1$ 走到 $u$ 子树内某个分店且保证任何时候幸福感非负的最小代价，$g_u$ 表示从 $1$ 走到 $u$ 的最小代价，就有
$$
f_u = \min_{x \in \operatorname{path}(1, u), d_x + d_u + dep_u - dep_x \leq k}\{f_x + d_x + d_u + dep_u - dep_x\}\\
g_u = \min_{x \in \operatorname{path}(1, u), d_x + dep_u - dep_x \leq k}\{f_x + d_x + dep_u - dep_x\}
$$
在节点上维护主席树，每个节点首先在父亲的主席树上区间查询算出 $f_u$ 和 $g_u$，随后继承父亲的主席树并将 $f_u + d_u - dep_u$ 插到树上，这样就可以 $\mathcal{O}(n\log n)$ 维护转移。

Code：
```cpp
#include<bits/stdc++.h>
#define mem(a, v) memset(a, v, sizeof(a))

using namespace std;

const int maxn = 3e5 + 10, maxlog = 62;

struct{
    int v, w, nex;
} edge[maxn << 1];

int n, k;
int a[maxn];
long long d[maxn], dep[maxn], res[maxn];
int head[maxn], top = 0;

namespace segtree{
    struct{
        int lson, rson;
        long long val;
    } tree[maxn * maxlog];
    int rt[maxn], tot = 0;
    inline void modify(int &p, int pre, long long x, long long k, long long L = -1e18, long long R = 1e18){
        tree[p = ++tot] = tree[pre], tree[p].val = min(tree[p].val, k);
        if (L == R){
            return;
        }
        const long long mid = L + R >> 1;
        x <= mid ? modify(tree[p].lson, tree[pre].lson, x, k, L, mid) : modify(tree[p].rson, tree[pre].rson, x, k, mid + 1, R);
    }
    inline long long query(int p, long long l, long long r, long long L = -1e18, long long R = 1e18){
        if (l <= L && r >= R){
            return tree[p].val;
        }
        const long long mid = L + R >> 1;
        long long res = 1e18;
        l <= mid && (res = min(res, query(tree[p].lson, l, r, L, mid))), r > mid && (res = min(res, query(tree[p].rson, l, r, mid + 1, R)));
        return res;
    }
}

using namespace segtree;

inline void add(int u, int v, int w, bool o = true){
    edge[++top].v = v, edge[top].w = w, edge[top].nex = head[u], head[u] = top, o && (add(v, u, w, false), 1538);
}

inline void dfs1(int u, int fa){
    d[u] = a[u] ? 0 : 1e18;
    for (int i = head[u]; i; i = edge[i].nex){
        const int v = edge[i].v, w = edge[i].w;
        v != fa && (dep[v] = dep[u] + w, dfs1(v, u), d[u] = min(d[u], d[v] + w));
    }
}

inline void dfs2(int u, int fa){
    fa && (res[u] = query(rt[fa], dep[u] - k, 1e18) + dep[u], modify(rt[u], rt[fa], dep[u] - d[u], query(rt[fa], dep[u] + d[u] - k, 1e18) + (d[u] << 1)), 1538);
    for (int i = head[u]; i; i = edge[i].nex){
        const int v = edge[i].v;
        v != fa && (dfs2(v, u), 1538);
    }
}

int main(){
    scanf("%d %d", &n, &k), tree[0].val = 1e18;
    for (int i = 1; i < n; i++){
        int u, v, w;
        scanf("%d %d %d", &u, &v, &w), add(u, v, w);
    }
    for (int i = 1; i <= n; i++){
        scanf("%d", &a[i]);
    }
    dfs1(1, 0), modify(rt[1], rt[0], 0, 0), dfs2(1, 0);
    for (int i = 2; i <= n; i++){
        printf("%lld ", res[i] >= 1e18 ? -1 : res[i]);
    }

return 0;
}
```
