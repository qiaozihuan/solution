upd：修正了部分表述，使题解更严谨。

称当前记起的点构成的序列为「记忆序列」。

最优的追忆方式为：选择某个点进行「回想」，然后往下遍历子树中需要被记起来的点，到了一个 $x_i$ 之后，如果 $x_i$ 的子树中还有需要被记起来的儿子就继续向下递归，反之回溯，回溯的同时在「记忆序列」中删除当前点。如果只有一个儿子的子树中有一个点需要被记起来，那么就递归这个儿子同时在「记忆序列」中删除自己。

根据上述追忆方式，任何时刻下「记忆序列」构成若干条树链。为什么有若干条？因为当你递归儿子 $v$ 的同时删除 $u$ 时，$u$ 上面的点还有可能是在「记忆序列」里的，但是「记忆序列」中的点都被同一条大树链所覆盖的。

根据上面的追忆方式 DP。设 $f_{u,i}$ 为考虑以 $u$ 为根的子树，端点为 $u$ 的「记忆序列」长度至多为 $i$ 的最少时间。特别地，当 $i = 0$ 时，我们认为点 $u$ 没有被记起过。

枚举儿子 $v$，转移柿子如下：

- 儿子继承父亲的链，并且不删除父亲，前提是 $i \ne 0$：$f_{u,i} \leftarrow f_{v,i-1} + t_v$。
- 儿子不继承父亲的链：$f_{u,i} \leftarrow f_{v,k} + r_v$。
- 儿子继承父亲的链，并且删除父亲，这个转移只能被一个儿子执行：$f_{u,i} \leftarrow f_{v,i} + t_v$。

具体 DP 过程中，不妨先不做最后一个转移，最后的 $f_{u,i}$ 统一加上 $\min_v f_{v,i} + t_v - \min\{f_{v,i-1} + t_v,f_{v,k} + r_v\}$ 即可。

时间复杂度 $O(nk)$。

:::success[CODE]
```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;
const int maxn = 1e+5 + 5, inf = 1e17;
int T, n, m, k;
int f[maxn][11], fa[maxn], a[maxn], mn[maxn][11];
int sz[maxn];
struct E {
    int to, w;
};
vector<E> v[maxn];
void dfs(int p) {
    for (int i = 0; i <= k; i++) f[p][i] = mn[p][i] = 0;
    for (E i : v[p]) {
        dfs(i.to);
        f[p][0] += min(f[i.to][0], f[i.to][k] + a[i.to]);
        for (int j = 1; j <= k; j++) {
            int res = min({f[i.to][0], f[i.to][j - 1] + i.w, f[i.to][k] + a[i.to]});
            f[p][j] += res;
            mn[p][j] = min(mn[p][j], f[i.to][j] + i.w - res);
        }
    }
    if (sz[p]) f[p][0] = inf;
    for (int i = 2; i <= k; i++) f[p][i] += mn[p][i];
}
inline void GOGOGO() {
    cin >> n >> m >> k;
    int rt = 0;
    for (int i = 0; i <= n; i++) {
        v[i].clear();
        sz[i] = 0;
    }
    for (int i = 1; i <= n; i++) cin >> fa[i];
    for (int i = 1; i <= n; i++) cin >> a[i];
    for (int i = 1; i <= n; i++) {
        int x;
        cin >> x;
        v[fa[i]].push_back({i, x});
    }
    for (int i = 1; i <= m; i++) {
        int x;
        cin >> x;
        sz[x] = 1;
    }
    dfs(0);
    cout << f[0][0] << '\n';
}
signed main() {
    ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
    cin >> T;
    while (T--) GOGOGO();
    return 0;
}
```

:::

欢迎找错，欢迎 hack。
