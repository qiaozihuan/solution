妙妙 counting 题喵。

先求解第一小问，即最少步数。手玩样例发现，我们的策略大概是选定一条链不动，每次通过操作将这条链长度 $+1$。那么为了最小化操作次数，一定选择的是树上的最长链即直径。不妨设直径上结点个数为 $d$ 那么第一问答案即 $n-d$。

:::info[关于第一问答案的证明]

先考虑证明 $n-d$ 为答案的下界，发现一次操作至多将一个子树内结点深度 $+1$，也即至多将选定链的长度增加 $1$，所以操作次数肯定不小于 $n-d$。

再考虑证明能取到这个下界。若当前整棵树还未构成链，那么肯定在直径上还挂着别的子树，不妨记为 $v$，其挂在直径上的点 $u$，我们选择 $u,v$ 进行操作，将 $u$ 后面一段直径接到 $v$ 上，就能使得链长 $+1$，所以我们每次操作都可以使链长 $+1$ 自然能取到这个下界。

:::

接下来求解第二小问，下文中提到的操作方案均是能使操作次数最小的方案，$u\to v$ 表示 $u$ 到 $v$ 的简单路径，$T_{u,v}$ 表示 $u$ 到 $v$ 简单路径上的点。

根据上面的分析，我们需要选定直径进行操作才能使操作次数最小，接着，不难发现选定不同直径得到的操作方案肯定不同，故总方案数即各个直径的方案数之和。所以第二问的答案即：

$$\sum_{u\to v为直径} f(u,v)$$

其中 $f(u,v)$ 即选定 $u\to v$ 这条直径的操作方案数。

考虑求解 $f(u,v)$。刻画操作的本质，一次操作选定 $x,y(f_x=f_y=z)$，把 $x$ 接到 $y$ 上使链长 $+1$。
相当于把链上 $z\to x$ 这部分中间插入 $y$ 变成 $z\to y\to x$。发现为了使得操作次数最小，每一步的限制只有每个结点在其祖先后插入到链中。

随机想到，对挂在直径上的子树同时做拓扑排序。显然，按拓扑序操作一定是合法的。

那么问题就变为了计数挂在直径上子树的拓扑序个数。树的拓扑序个数显然有经典结论：$\frac{n!}{\prod sz_i}$。所以可以得到：

$$f(u,v)=\frac{(n-d)!}{\prod_{i\notin T_{u,v}} sz_i}$$

代回原式有：

$$ans=\sum_{u\to v为直径} \frac{(n-d)!}{\prod_{i\notin T_{u,v}} sz_i}\\

=\frac{(n-d)!}{\prod_{i=1}^n sz_i}\sum_{u\to v为直径}  \prod_{i\in T_{u,v}}sz_i $$

然后预处理从 $1$ 到 $u$ 路径上所有点的 $sz_u$ 乘积即可做到 $O(n^2)$。


写个代码发现你错爆了，为啥呢？考虑直径其实是从根到某个儿子子树里的最长链，拼上到另一个儿子子树里的次长链。

而根的其他儿子在插入直径时就有两种选择了，可以选择插到最长链还是次长链里，所以答案还要乘上 $2^{s-2}$ 其中 $s$ 为根结点儿子个数。

接下来考虑优化复杂度，原 $O(n^2)$ 复杂度的瓶颈在于枚举 $(u,v)$，不难想到拿出真正有机会构成直径的点，然后枚举 $u$ 利用前缀和整体算 $v$ 的贡献即可。容易做到线性复杂度。具体细节可以看代码，注意特判 $s=1$ 等 corner case。

:::success[Code]
```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
#define int ll
const int mod = 998244353;
const int N = 5e5 + 7;
int n, pw[N], dep[N], sz[N], dis[N], top[N], mxd[N], inv[N];
vector<int> e[N];
vector<int> T, F[N];
inline void dfs1(int u, int topf)
{
    sz[u] = 1, top[u] = topf;
    for (auto v : e[u])
        dep[v] = dep[u] + 1, dfs1(v, topf), sz[u] += sz[v];
}
inline void dfs2(int u)
{
    for (auto v : e[u])
        dis[v] = dis[u] * sz[v] % mod, dfs2(v);
}
inline void solve()
{
    cin >> n;
    T = {};
    for (int i = 1; i <= n; i++)
        e[i] = {};
    for (int i = 2; i <= n; i++)
    {
        int f;
        cin >> f;
        e[f].push_back(i);
        if (f == 1)
            T.push_back(i);
    }
    int len = T.size();
    for (int i = 0; i < len; i++)
        dep[T[i]] = 2, dfs1(T[i], i + 1);
    sz[1] = n, dep[1] = 1, dis[1] = n, dfs2(1);
    for (int i = 0; i <= len; i++)
        mxd[i] = 0, F[i] = {};
    for (int i = 2; i <= n; i++)
        mxd[top[i]] = max(mxd[top[i]], dep[i]);
    for (int i = 2; i <= n; i++)
        if (dep[i] == mxd[top[i]])
            F[top[i]].push_back(i);
    int mul = 1, res = 0, sum = 0;
    for (int i = 1; i <= n; i++)
        mul = mul * inv[sz[i]] % mod;
    if (len == 1) // 1只有一个儿子
    {
        cout << n - mxd[1] << " ";
        res = 0;
        for (int i = 1; i <= n - mxd[1]; i++)
            mul = mul * i % mod;
        for (auto x : F[1])
            (res += dis[x]) %= mod;
        cout << res * mul % mod << "\n";
        return;
    }
    int mx = 0, cnt = 0, mxx = 0;
    for (int i = 1; i <= len; i++)
        mx = max(mx, mxd[i]);
    for (int i = 1; i <= len; i++)
        if (mx == mxd[i])
            cnt++;
    if (cnt == 1) // 最大深度只有一个
    {
        for (int i = 1; i <= len; i++)
            if (mxd[i] < mx)
                mxx = max(mxx, mxd[i]);
        cout << n - mxx - mx + 1 << " ";
        for (int i = 1; i <= n - mxx - mx + 1; i++)
            mul = mul * i % mod;
        mul = mul * pw[len - 2] % mod * inv[n] % mod;
        for (int i = 1; i <= len; i++)
            if (mxd[i] == mxx)
                for (auto x : F[i])
                    (res += dis[x]) %= mod;
        mul = mul * res % mod;
        res = 0;
        for (int i = 1; i <= len; i++)
            if (mxd[i] == mx)
                for (auto x : F[i])
                    (res += dis[x]) %= mod;
        cout << res * mul % mod << "\n";
        return;
    }
    cout << n - 2 * mx + 1 << " ";
    for (int i = 1; i <= n - 2 * mx + 1; i++)
        mul = mul * i % mod;
    mul = mul * pw[len - 2] % mod * inv[n] % mod;
    for (int i = 1; i <= len; i++)
        if (mxd[i] == mx)
        {
            for (auto x : F[i])
                (res += sum * dis[x] % mod) %= mod;
            for (auto x : F[i])
                (sum += dis[x]) %= mod;
        }
    cout << res * mul % mod << "\n";
}
signed main()
{
    ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
    inv[1] = 1;
    for (int i = 2; i < N; i++)
        inv[i] = inv[mod % i] * (mod - mod / i) % mod;
    pw[0] = 1;
    for (int i = 1; i < N; i++)
        pw[i] = pw[i - 1] * 2 % mod;
    int T;
    cin >> T;
    while (T--)
        solve();
}
```
:::
