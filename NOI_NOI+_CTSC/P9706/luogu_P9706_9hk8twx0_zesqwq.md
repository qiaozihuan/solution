乘风破浪点太长了，下文用幽默点代替。

我们对每个点 $i$ 考虑，对于它的幽默点 $y$，我们发现有两种情况：

想象将环删去，那么如果 $i, y$ 不在同一个子树上，那就很幽默了。

因为 $i$ 跳到环上的边都不用反转，环上的边也不用，因此对于一个子树，$\sum R(i, y)$ 是固定的，我们可以破环为链之后处理出他到链头距离，距离的前缀和，以及每个点子树中有多少个幽默点满足距离 $\ge k$，还有该信息的前缀和，处理出来之后问题还是好解决的。

同一个子树内部怎么做？


我们还是考虑 $\sum G(x, y) = \sum G(fa_x, y) + w(x, fa_x) \Delta_x$。

现在考虑如何计算 $\Delta_x$，我们发现一个点父亲的 **有贡献的** 幽默点一点是该节点 **有贡献的** 幽默点的子集，因为 $k \ge 1$ 且有贡献得存在 $f(i, y)$，因此 $\Delta_x = \Delta_{fa_x} + ?$。

恰好 $k$ 怎么算？我们发现 $k$ 级祖先有贡献但是 $k - 1$ 级祖先不该有，$k$ 级位置 $\text{tag}1$ 加，$k - 1$ 级位置 $\text{tag}2$ 减即可。

算的时候就是 $\text{tag}1_{fa_x} - \text{tag}2_x$。

$\ge k$ 怎么算？我们可以恰好 $k$ 做完后转变为子树和。

然后直接做就完了。

实现上记录了 $\sum dep$ 和 $siz$ 做树上差分。

$k$ 小要感恩出题人不需要你求 $k$ 级祖先，心怀感恩。

时间复杂度 $O(nk)$。

```cpp
const int N = 1e6 + 10;
#define int __int128
#define ll __int128
int n, k, fac[N], fa[N], st[N], top;
bool vis[N];
ll dep[N], len[N], f[N], dis[N], disx[N], disy[N], fx[N];
ll k1[N], k2[N], v3[N];
int siza[N], sizb[N];
vector<int> vec[N];
ll dfs(int u) {
    ll ans = dep[u] >= k ? len[u] : 0;
    for (int v : vec[u])
        if (!vis[v]) dep[v] = dep[u] + 1, len[v] = len[u] + fac[v], ans += dfs(v);
    return ans;
}
ll ans[N], res[N];
void dfsx(int u, ll val) {
    for (int v : vec[u]) if (!vis[v]) {
        res[v] = res[u] + fac[v] * val;
        dfsx(v, val);
    }
}
inline int kth(int u, int k) {
    while (k--) u = fa[u];
    return u;
}
void calc(int u) {
    if (dep[u] >= k) {
        ++siza[kth(u, k)];
        ++sizb[kth(u, k - 1)];
        k1[kth(u, k)] += len[u];
        k2[kth(u, k - 1)] += len[u];
    }
    for (int v : vec[u])
        if (!vis[v]) calc(v);
}
ll v2[N];
void at(int u) {
    for (int v : vec[u])
        if (!vis[v]) {
            at(v), k1[u] += k1[v], k2[u] += k2[v], siza[u] += siza[v], sizb[u] += sizb[v];
        }
}
void dp(int u) {
    if (!vis[u]) v2[u] += ((k1[fa[u]] - k2[u]) - (siza[fa[u]] - sizb[u]) * len[fa[u]]), v3[u] += v2[u] * fac[u], res[u] += v3[u];
    for (int v : vec[u]) if (!vis[v]) { v2[v] = v2[u], v3[v] = v3[u], dp(v); }
}
signed main() {
    read(n, k);
    for (int i = 1; i <= n; i++) {
        int u, v, w;
        read(u, v, w), fa[u] = v, vec[v].push_back(u), fac[u] = w;
    }
    int c = 1;
    while (!vis[fa[c]]) vis[c] = 1, c = fa[c];
    int pc = c;
    memset(vis, 0, sizeof(vis));
    for (; fa[c] != pc; c = fa[c]) vis[st[++top] = c] = 1;
    vis[st[++top] = c] = 1;
    ll sum = 0;
    for (int i = 1; i <= top; i++) sum += f[i] = dfs(st[i]);
    for (int i = 2; i <= top; i++) dis[i] = dis[i - 1] + fac[st[i - 1]];
    for (int i = 1; i <= top; i++) disx[i] = disx[i - 1] + dis[i], disy[i] = disy[i - 1] + dis[i] * f[i], fx[i] = fx[i - 1] + f[i];
    for (int i = 1; i <= top; i++) {
        res[st[i]] = (disy[top] - disy[i]) - (fx[top] - fx[i]) * (dis[i]);
        res[st[i]] += (dis[top] - dis[i] + fac[st[top]]) * fx[i - 1] + disy[i - 1];
        dfsx(st[i], fx[top] - f[i]);
    }
    for (int i = 1; i <= top; i++) {
        calc(st[i]), at(st[i]), dp(st[i]);
    }
    for (int i = 1; i <= n; i++) println(res[i]);
    return 0;
}
```
