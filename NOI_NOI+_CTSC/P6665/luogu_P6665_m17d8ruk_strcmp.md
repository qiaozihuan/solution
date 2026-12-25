看到题目就感觉很怪啊。

对于某棵树来说，这个操作第一次操作完根结点就没了，就分成很多棵子树了，这些树之间又是相对独立的。
而博弈问题基本要利用 SG 函数。SG 定理告诉我们，因为树之间独立，整个游戏的 SG 值就是这些树自己的 SG 值的 nim 和，也就是全部异或起来的值。

发现这题上 SG 函数值好像没有什么强性质，能不能直接计算一棵树的 SG？

对于一棵以 $u$ 为根的子树，如果删 $u$ 那就是各个子树 SG 值的 nim 和，如果删 $v \in \text{subtree}(u)$ 那就是把 $u \leadsto v$ 的路径删了后的剩下子树的 SG 值的 nim 和。

根据 SG 函数的定义，把这堆 nim 和的 mex 跑出来就是 SG 值。

mex 还能怎么维护，肯定只能考虑 01-trie 或者权值线段树了（这俩在值域 $[0,\,2^k - 1]$ 的时候本质就是一个东西）。

考虑直接维护对于每个 $v$，删除 $\text{root} \leadsto v$ 路径后的 SG nim 和。

发现这是可以维护的。具体来说，枚举 $v \in \text{son}(u)$，则对于 $v$ 子树的影响就是对 $\text{subtree}(v)$ 里面存放的 SG nim 和全部异或上 $\text{son}(u) \backslash v$ 这堆儿子的 SG nim 和。

用个 $\text{sum}$ 存下总和，异或消去 $v$ 的 SG 和，再打标记就能维护好了，01-trie 可以支持全局异或某个数 $k$。

我们的操作需要支持：

- 01-trie 合并，毕竟我们要维护子树 01-trie。

- 对某棵 01-trie 全局异或 $k$，查询 mex。

所有信息都可以在 $\Theta(n \log n)$ 的时空复杂度内维护好，使用垃圾回收并且按重链轻链操作的顺序合并，可以做到 $\Theta(n)$ 的空间，当然在这题上没有必要。

使用 $[0,\,2^k - 1]$ 的权值线段树代替 01-trie，可以利用平时写线段树的习惯来写，代码很容易编写。

```cpp
#include <bits/stdc++.h>
#define X first
#define Y second
#define rep(i, a, b) for (int i = a; i <= b; i++)
#define per(i, a, b) for (int i = a; i >= b; i--)
#define pb push_back
using namespace std;
typedef long long int ll;
using pii = pair<int, int>;
using ull = unsigned long long int;
using vec = vector<int>;
constexpr int maxn = 2e5 + 10, mx = (1 << 17) - 1, mod = 1e9 + 7;
struct Node { int l, r, v, tg; } t[maxn * 31]; int rt[maxn], vis[maxn], cnt = 0, sg[maxn], T, n, m; vector<int> g[maxn];
#define ls(x) (t[x].l)
#define rs(x) (t[x].r)
#define val(x) (t[x].v)
#define tg(x) (t[x].tg)
#define mid (l + r >> 1)
inline void up(int x) { val(x) = val(ls(x)) + val(rs(x)); }
inline void down(int x, int l, int r) {
    if (tg(x)) {
        if (tg(x) << 1 & r - l + 1) swap(ls(x), rs(x));
        tg(ls(x)) ^= tg(x), tg(rs(x)) ^= tg(x), tg(x) = 0;
    }
}
void mdf(int& x, int k, int l = 0, int r = mx) {
    if (!x) x = ++cnt; if (l == r) return val(x) = 1, void(); down(x, l, r);
    k <= mid ? mdf(ls(x), k, l, mid) : mdf(rs(x), k, mid + 1, r); up(x);
}
void mg(int& x, int& y, int l = 0, int r = mx) {
    if (!x || !y) return x |= y, void();
    else if (l == r) return; down(x, l, r), down(y, l, r);
    mg(ls(x), ls(y), l, mid), mg(rs(x), rs(y), mid + 1, r), up(x);
}
int mex(int& x, int l = 0, int r = mx) {
    if (!x || l == r) return l; down(x, l, r);
    return val(ls(x)) != mid - l + 1 ? mex(ls(x), l, mid) : mex(rs(x), mid + 1, r);
}
int dfs(int u, int f) {
    int sum = 0; vis[u] = 1;
    for (int v : g[u]) if (v != f) sum ^= dfs(v, u);
    for (int v : g[u]) if (v != f) tg(rt[v]) ^= sum ^ sg[v], mg(rt[u], rt[v]); 
    mdf(rt[u], sum);
    return sg[u] = mex(rt[u]);
}
int main() {
    scanf("%d", &T);
    while (T--) {
        scanf("%d%d", &n, &m); int ans = 0;
        for (int i = 1, u, v; i <= m; i++) scanf("%d%d", &u, &v), g[u].pb(v), g[v].pb(u);
        rep(i, 1, n) if (!vis[i]) ans ^= dfs(i, 0);
        puts(ans ? "Alice" : "Bob");
        rep(i, 1, n) sg[i] = rt[i] = vis[i] = 0, g[i].clear();
        rep(i, 1, cnt) ls(i) = rs(i) = tg(i) = val(i) = 0; cnt = 0;
    }
    return 0;
}
```
