注意到后面释放的对前面的没有影响。

如果能预处理出最大的 $l_i$，$[l_i,\,i]$ 满足 $a_i$ 在经过区间内的操作后被释放。那么整个问题就变成了一个平凡的二维偏序问题。

其实想到这里差不多就结束了，但个人感觉第一步反而是最不容易想到的一步。

好，现在问题就是如何搞出来这个 $l_i$。

一个暴力的想法是：暴力升序枚举 $i$，如果 $i$ 直接指向 $1$ 那么 $l_i \leftarrow i$，否则 $l_i$ 是 $i$ 所指向的所有结点的 $l_i$ 最大值。

注意到如果一个度数很大的结点出现多次，那它就炸了。

这时候就引导我们考虑根号分治了。

对于一个结点 $u$，如果其出度 $\le S$ 则暴力参与计算。

如果出度 $> S$，则跳过。在之前每算出来一个点就暴力更新这个点对出度 $> S$ 的点的贡献。

$n,\,m,\,k,\,q$ 大致同阶。时间复杂度 $\Theta(nS + \frac{n^2}{S} + n \log n)$，平衡后得到 $\Theta(n \sqrt n)$。

```cpp
#include <bits/stdc++.h>
#define X first
#define Y second
#define rep(i, a, b) for (int i = a; i <= b; i++)
#define per(i, a, b) for (int i = a; i >= b; i--)
#define pb push_back
using namespace std;
typedef long long int ll;
using ull = unsigned long long int;
using pii = pair<int, int>;
const int maxn = 4e5 + 10, mod = 1e9 + 7, S = 447;
int n, m, k, Q, c[maxn], ans[maxn], L[maxn], orz[maxn], a[maxn], t[maxn], p[maxn], e[maxn]; vector<pii> q[maxn]; vector<int> g[maxn], b[maxn];
inline void add(int x, int d) { while (x <= k) c[x] += d, x += x & -x; }
inline int qry(int x) { int s = 0; while (x) s += c[x], x -= x & -x; return s; }
int main() {
    scanf("%*d%d%d%d%d", &n, &m, &k, &Q);
    for (int i = 1, u, v; i <= m; i++) scanf("%d%d", &u, &v), g[u].pb(v), orz[u] |= (v == 1);
    rep(u, 1, n) if (g[u].size() > S) for (int v : g[u]) b[v].pb(u);
    rep(i, 1, k) {
        scanf("%d", &a[i]); int u = a[i];
        if (orz[u]) L[i] = p[a[i]] = i;
        else {
            if (g[u].size() <= S) for (int v : g[u]) L[i] = max(L[i], p[v]);
            else L[i] = t[u]; p[a[i]] = L[i];
        }
        for (int v : b[u]) t[v] = max(t[v], L[i]);
    }
    for (int i = 1, l, r; i <= Q; i++) scanf("%d%d", &l, &r), q[r].pb({ l, i }); int cnt = 0;
    rep(i, 1, k) {
        if (e[a[i]]) add(e[a[i]], -1), --cnt;
        if (L[i]) add(e[a[i]] = L[i], 1), ++cnt;
        for (pii x : q[i]) ans[x.Y] = n - 1 - cnt + qry(x.X - 1);
    }
    rep(i, 1, Q) printf("%d\n", ans[i]);
    return 0;
}
```
