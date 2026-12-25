这题需要用一个神奇的 trick，暂且将其称为树上期望差分。

### 思路

树上差分，设 $d_i$ 为 $(i,fa_i)$ 的差分权值的期望，假设现在已经得到所有 $d_i$，考虑求出答案。

答案由 $d_i$ 进行一系列转移得到，该转移为：

$$d_i=\sum_{j=i+1}^n d_j\times\frac{1}{r_j-l_j+1}[l_j\le i\le r_j]$$

即枚举 $i$ 的子节点 $j$，按公式计算期望。

现在考虑如何求得 $d_i$。

对于一次询问 $(u,v,w)$，假设 $k=\operatorname{LCA}(u,v)$，需要做的便是更新 $d_u\gets d_u+w,d_v\gets d_v+w,d_k\gets d_k-2w$。而对于随机的树，$d_k$ 加的权值需要乘上 $k=\operatorname{LCA}(u,v)$ 的概率。

令 $g_k$ 为 $k=\operatorname{LCA}(u,v)$ 的概率。

首先设 $f_{i,j}$ 为 $i$ 是 $j$ 祖先的概率，$k$ 是 $u,v$ 共同祖先的概率为 $f_{k,u}\times f_{k,v}$

然后需要容斥掉那些以 $k$ 为祖先的节点作为 LCA 的概率。

$$g_k=f_{k,u}\times f_{k,v}-\sum_{i=k+1}^n {f_{k,i}}^2\times g_i$$

上式中 $f_{k,i}$ 要平方，因为减去的概率中需要包含路径 $k\to u,k\to v$ 均经过 $k$ 的概率，即 $f_{k,i}\times f_{i,u}\times f_{k,i}\times f_{i,v}$，而 $g_i$ 中恰好包含了 $f_{i,u}\times f_{i,v}$，故剩下一个 ${f_{k,i}}^2$ 需要计算。

更新 $d_u\gets d_u+w,d_v\gets d_v+w,\forall k\in[1,n]:d_k\gets d_k-2w\times g_k$ 即可。

复杂度为 $O(n^2m)$ 考虑优化。

发现 $g$ 的容斥式是相同的，只是每次初始值不同，故将 $g$ 每次的容斥初始值乘上 $2w$ 并加起来，最终统一做一遍容斥。

因为所有 $g_k$ 乘上的数相同，故不影响转移正确性。

最后还剩下一个 $f_{i,j}$ 要计算，考虑枚举 $k$ 为 $j$ 的父节点，从上往下更新：

$$f_{i,j}=\frac{\sum_{k=l_j}^{r_j}f_{i,k}}{r_j-l_j+1}$$

前缀和优化即可。

### 代码

```cpp
#include <bits/stdc++.h>
#define MOD 998244353
using namespace std;
long long mod(long long x) {
    return x % MOD;
}
pair<long long, long long> exgcd(long long a, long long b) {
    if (!b)
        return {1, 0};
    pair<long long, long long> t = exgcd(b, a % b);
    long long x = t.first, y = t.second;
    return {y, mod(mod(x - a / b * y) + MOD)};
}
int n, m, fl[5005], fr[5005];
long long s[5005], g[5005], tmp[5005], ans[5005], f[5005][5005];
int main() {
    cin >> n;
    for (int i = 1; i <= n; i++)
        f[i][i] = 1;
    for (int i = 2; i <= n; i++) {
        cin >> fl[i] >> fr[i];
        tmp[i] = exgcd(fr[i] - fl[i] + 1, MOD).first;
        for (int j = fl[i]; j <= fr[i]; j++)
            f[j][i] = tmp[i];
    }
    for (int i = 1; i <= n; i++) {
        for (int j = 1; j <= n; j++)
            s[j] = 0;
        s[i] = 1;
        for (int j = i + 1; j <= n; j++) {
            f[i][j] = mod((s[fr[j]] - s[fl[j] - 1]) * tmp[j]);
            s[j] = mod(s[j - 1] + f[i][j]);
        }
    }
    cin >> m;
    while (m--) {
        int x, y;
        long long w;
        cin >> x >> y >> w;
        ans[x] = mod(ans[x] + w);
        ans[y] = mod(ans[y] + w);
        for (int i = n; i >= 1; i--)
            g[i] = mod(g[i] + mod(f[i][x] * f[i][y]) * 2 * w);
    }
    for (int i = n; i >= 1; i--)
        for (int j = i + 1; j <= n; j++)
            g[i] = mod(mod(g[i] - mod(f[i][j] * f[i][j]) * g[j]) + MOD);
    for (int i = 1; i <= n; i++)
        ans[i] = mod(ans[i] - g[i] + MOD);
    for (int i = n; i >= 1; i--)
        for (int j = i + 1; j <= n; j++)
            if (i >= fl[j] && i <= fr[j])
                ans[i] = mod(ans[i] + ans[j] * tmp[j]);
    for (int i = 2; i <= n; i++)
        cout << ans[i] << ' ';
    return 0;
}
```

- - -

以上是小时候贺的题解，不保证不是瞎扯，现在自己也看不懂。以下是写于 2026.6.22 的正确题解：

- - -

注意到 $u,v$ 对 $(x,fa_x)$ 有贡献当且仅当其中一个在 $x$ 子树内一个在子树外，可变为 $u,v$ 分别在子树内的贡献和减去两倍的 $u,v$ 均在子树内的贡献和。

前者容易计算，考虑后者，钦定求 LCA 的唯一操作：每次令较大者跳到父亲。

于是设 $g_{i,j}$ 表示所有点对跳到 $i,j$ 的贡献和，转移形如区间加，差分维护即可。

```cpp
int n, f[N], h[N], d[N], fl[N], fr[N], inv[N], g[N][N], d1[N][N];
inline void add(int l, int r, int w) {
    ADD(d[r], w);
    ADD(d[l - 1], mod - w);
}
inline void add1(int l, int r, int y, int w) {
    ADD(d1[r][y], w);
    ADD(d1[l - 1][y], mod - w);
}
inline void upd(int x, int y) {
    ADD(d[y], d[y + 1]);
    ADD(d1[x][y], d1[x + 1][y]);
    ADD(g[x][y], Mod(d[y] + d1[x][y]));
}
int main() {
    ios::sync_with_stdio(0);
    cin.tie(0);
    cin >> n;
    for (int i = 2; i <= n; i++)
        cin >> fl[i] >> fr[i], inv[i] = qpow(fr[i] - fl[i] + 1, mod - 2);
    int m;
    cin >> m;
    while (m--) {
        int u, v, w;
        cin >> u >> v >> w, w %= mod;
        ADD(f[u], w), ADD(f[v], w);
        ADD(g[u][v], w);
    }
    for (int i = n; i >= 2; i--) {
        ADD(d[i], d[i + 1]), ADD(f[i], d[i]);
        add(fl[i], fr[i], Mul(f[i], inv[i]));
    }
    for (int i = n; i >= 1; i--) {
        memset(d, 0, n + 1 << 2);
        for (int j = n; j > i; j--)
            upd(i, j), add(fl[j], fr[j], Mul(g[i][j], inv[j]));
        upd(i, i), h[i] = g[i][i];
        for (int j = i - 1; j >= 1; j--)
            upd(i, j), add1(fl[i], fr[i], j, Mul(g[i][j], inv[i]));
    }
    memset(d, 0, n + 1 << 2);
    for (int i = n; i >= 2; i--) {
        ADD(d[i], d[i + 1]), ADD(h[i], d[i]);
        add(fl[i], fr[i], Mul(h[i], inv[i]));
    }
    for (int i = 2; i <= n; i++)
        cout << Mod(f[i] + Mod(Mod(mod - h[i]) << 1)) << ' ';

    return 0;
}
```
