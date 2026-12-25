题面是[分数规划](https://oi-wiki.org/misc/frac-programming/)的经典形式！那么就考虑分数规划。用二分求 $\dfrac{\sum a_i}{\sum b_i}$ 的最小值，设当前需要 check 的值为 $mid$，推式子：

$$\dfrac{\sum a_i}{\sum b_i}\le mid\iff\sum a_i\le mid\sum b_i\iff \sum(a_i-mid\cdot b_i)\le 0$$

对于 check 部分，我们把点 $u$ 的权设为 $a_u-mid\cdot b_u$。这道题就十分可做了，也就是选一条长度为 $m$ 链，使得链权尽量小。可以长链剖分 dp，但是我不是很会这种做法。但是这种形式不就是点分治板子吗！

对于当前分治中心 $g$，维护 $d_u$，表示到 $g$ 的长为 $u$ 的链的最小权。我们对于 $g$ 直接连接的所有 $v$，先递归计算答案，之后再递归统计。这样保证了不会在同一个子树内选择两次。

还有许多细节。例如初始化 $d_u$ 的方式，以及链式前向星代替邻接表等。期望复杂度 $\mathcal O(n\log n \log \dfrac{r}{eps})$。详细见代码。

```cpp
#include <ctime>
#include <vector>
#include <iostream>

using namespace std;

const int N = 2e5 + 10;
const double eps = 1e-3;

struct edge {
    int to, nxt;
} e[N << 1];
int head[N], tot;
void add (int u, int v) { e[++ tot] = {v, head[u]}; head[u] = tot; }

int n, m;
int a[N], b[N], sb, rt, dep[N], parr[N], siz[N], mxsiz[N];
bool used[N];
double val[N], ans, dis[N];

inline void getRoot (int u, int fa, int left) {
    siz[u] = 1; mxsiz[u] = 0;
    for (int i = head[u]; i; i = e[i].nxt) {
        int v = e[i].to;
        if (v == fa || used[v]) continue;
        getRoot (v, u, left); siz[u] += siz[v];
        mxsiz[u] = max (mxsiz[u], siz[v]);
    }
    mxsiz[u] = max (mxsiz[u], left - siz[u]);
    if (mxsiz[u] <= mxsiz[rt]) rt = u;
}

double codis[N];
int fat[N], mxdep;

inline void initia () {
    for (int i = 1; i <= n; i ++) used[i] = false, codis[i] = 1e18;
}

inline void check_dfs (int u, int fa, int dep) {
    mxdep = max (mxdep, dep);
    fat[dep] = u;
    dis[u] = dis[fa] + val[u];
    if (dep < m) ans = min (ans, codis[m - dep] + dis[u] - val[rt]);
    if (dep >= m) ans = min (ans, dis[u] - dis[ fat[dep - m] ] + val[ fat[dep - m] ]);
    if (ans <= eps) return ;
    for (int i = head[u]; i; i = e[i].nxt) {
        int v = e[i].to;
        if (!used[v] && fa != v) {
            check_dfs (v, u, dep + 1);
            if (ans <= eps) return ;
        }}
}

inline void dfs (int u, int fa, int add) {
    mxdep = max (mxdep, add);
    codis[add] = min (codis[add], dis[u]);
    for (int i = head[u]; i; i = e[i].nxt) {
        int v = e[i].to;
        if (used[v] || fa == v) continue;
        dfs (v, u, add + 1);
    }
}

inline void del () {
    for (int i = 0; i <= mxdep; i ++) codis[i] = 1e18;
}

inline void divide (int u) {
    mxdep = 0;
    used[u] = true; 
    dis[u] = val[u]; fat[0] = u;
    for (int i = head[u]; i; i = e[i].nxt) {
        int v = e[i].to;
        if (used[v]) continue;
        check_dfs (v, u, 1);
        if (ans <= eps) return ;
        dfs (v, u, 1);
        if (ans <= eps) return ;
    }
    del ();
    for (int i = head[u]; i; i = e[i].nxt) {
        int v = e[i].to;
        if (used[v]) continue; rt = 0;
        getRoot (v, u, siz[v]); 
        divide (rt);
        if (ans <= eps) return ;
    }
}

inline bool check (double len) {
    ans = 1e18; dis[0] = 0;
    for (int i = 1; i <= n; i ++) val[i] = a[i] * 1.0 - len * b[i];
    initia (); mxsiz[0] = 1e9; rt = 0;
    getRoot (1, 0, n);
    divide (rt); 
    return ans <= eps;
}

int main (void) {

    clock_t start = clock();

    scanf ("%d%d", &n, &m); 
    double l = eps, r = eps;
    for (int i = 1; i <= n; i ++) scanf ("%d", a + i), r = max (r, 1.0 * a[i]);
    for (int i = 1; i <= n; i ++) scanf ("%d", b + i);
    for (int i = 1, u, v; i < n; i ++) scanf ("%d%d", &u, &v), add (u, v), add (v, u);

    bool flag = false;
    while (r - l > eps) {
        double mid = (l + r) * 0.5;
        if (check (mid)) r = mid, flag = true;
        else             l = mid;
    }

    if (flag)
    printf ("%.2f\n", l);
    else
    puts ("-1"); 

    fprintf (stderr, "%.2fms\n", double (clock () - start) / CLOCKS_PER_SEC * 1000.0);

    return 0;
}
```
