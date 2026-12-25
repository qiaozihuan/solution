经验和输入格式几乎已经告诉我们在线不可做。考虑将边按照边权从大到小排序，这样只会有加边操作，也就是说点的度数只会增加。

表面上看，只有度数为 $0$ 的点和度数为 $2$ 的点会产生影响。当有点的度数 $0\rightarrow 1$ 时，点的个数会增加。当度数 $1\rightarrow 2$ 时，边、点的个数均会减少 $1$。当 $2\rightarrow 3$ 时，则复原。

理想很美好，现实很骨感。由于操作是按照顺序进行的，因此在操作过程中点的度数也会发生改变。但手搓几个情况后发现这事其实没有什么关系，只有在这个连通块自己是个环的时候会被删成一个点加一个自环。

我们发现并查集，然后再维护一下每个连通块上不同度数的点的个数可以很好地完成这个问题。

```cpp
#include <bits/stdc++.h>
using namespace std; 

int n, m, q; 
struct Edge {
    int u, v, w; 
    bool operator< (const Edge &a) const {
        if (w != a.w) return w > a.w; 
        return u > a.u; 
    }
} a[600005]; 
int tot, an1[300005], an2[300005]; 
int V, E; 

int fa[300005], sz[300005], sz2[300005], c[300005]; 
int find(int x) { return fa[x] == x ? x : fa[x] = find(fa[x]); }
int deg[300005]; 

int main(void) {
    ios::sync_with_stdio(0); 
    cin >> n >> m; 
    for (int i = 1; i <= m; ++i) cin >> a[i].u >> a[i].v >> a[i].w; 
    cin >> q; tot = m; 
    for (int i = 1; i <= q; ++i) {
        int w; cin >> w; ++tot; 
        a[tot].v = i, a[tot].w = w; 
    }
    sort(a + 1, a + tot + 1); 
    for (int i = 1; i <= n; ++i) fa[i] = i, sz[i] = 1; 
    int d0 = n, d2 = 0, cyc = 0, ec = 0; 
    for (int i = 1; i <= tot; ++i) {
        if (a[i].u == 0) { 
            an1[a[i].v] = V, an2[a[i].v] = E; 
            continue; 
        }
        int u = a[i].u, v = a[i].v; 
        // cout << "T " << u << " " << v << "\n"; 
        int uu = find(u), vv = find(v); 
        if (!deg[u]) --d0; if (deg[u] == 2) --d2, --sz2[uu]; 
        if (!deg[v]) --d0; if (deg[v] == 2) --d2, --sz2[vv]; 
        ++deg[u]; ++deg[v]; 
        if (c[vv]) c[vv] = 0, --cyc; 
        if (uu != vv) {
            if (c[uu]) c[uu] = 0, --cyc; 
            fa[uu] = vv, sz[vv] += sz[uu], sz2[vv] += sz2[uu]; 
        }
        if (deg[u] == 2) ++d2, ++sz2[vv]; 
        if (deg[v] == 2) ++d2, ++sz2[vv]; 
        if (sz2[vv] == sz[vv]) c[vv] = 1, ++cyc; 
        V = n - d0 - d2 + cyc; 
        ++ec; E = ec - d2 + cyc; 
        // cout << d0 << " " << d2 << " " << cyc << "\n"; 
        // cout << sz[vv] << " " << sz2[vv] << "\n"; 
    }
    for (int i = 1; i <= q; ++i) cout << an1[i] << " " << an2[i] << "\n"; 
    return 0; 
}
```
