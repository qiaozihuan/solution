首先边权为 $1$ 的情况很简单，只需要用一个超级源点连一下奇度点，跑欧拉回路就可以了。由于保证有解，所以**所有点连到的 $1$ 边个数都是奇数**。

然而有两种边权，其实也不是很难，把每个点拆成两个放在两边，左边的图只连 $1$ 边，右边的图只连 $2$ 边。由于欧拉回路的性质，我们可以做到最后两个图中每个点的出入度差值不超过 $1$。分类讨论：

- 当 $2$ 边的个数为奇数时，右边的图会给该点贡献 $\pm 2$，由于最终我们要求绝对值恰好为 $1$，所以左边的图要与右边的图的贡献匹配，应该贡献 $\mp 1$。即**左边正的匹配右边负的，右边正的匹配左边负的**，用一条连接两个图中同源点（由一个点拆分而来）限制这个关系即可。
- 当 $2$ 边的个数为偶数时，右边的图不做贡献，最终只需要把左边的点连给超级源点即可。

最后直接跑板子就完了，不需要任何对板子的魔改。

```cpp
#include <bits/stdc++.h>
#define rep(i, l, r) for (int i = l; i <= r; ++i)
#define drep(i, r, l) for (int i = r; i >= l; --i)
#define FASTIO ios::sync_with_stdio(false), cin.tie(0), cout.tie(0)
#define eb emplace_back
#define fi first
#define se second
using namespace std;
const int N = 4e6+5;
int deg[N], he[N], ver[N<<1], ne[N<<1], tot = 1;
inline void adde(int u, int v) { ver[++tot] = v, ne[tot] = he[u], he[u] = tot; ++deg[v]; }
#define add(u, v) (adde(u, v), adde(v, u))
int res[N], n, m;
bool vis[N];
void dfs(int x) {
    for (int &i = he[x]; i; i = ne[i]) {
        if (vis[i >> 1]) continue;
        vis[i >> 1] = 1, res[i >> 1] = i & 1;
        dfs(ver[i]);
    }
}
signed main() {
    FASTIO;
    cin >> n >> m;
    rep(i, 1, m) {
        int u, v, w;
        cin >> u >> v >> w;
        w ^ 1 ? add(u+n, v+n) : add(u, v);
    }
    rep(i, 1, n) deg[i + n] & 1 ? add(i, i+n) : add(0, i);
    rep(i, 0, (n << 1)) dfs(i);
    rep(i, 1, m) cout << res[i];
    return 0;
}
```
