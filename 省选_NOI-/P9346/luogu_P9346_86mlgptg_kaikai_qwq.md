无可奈何花落去，似曾相识燕归来。

> 给定一棵 $n$ 个结点的树，初始时所有边都未断开。每天在所有未断开的边中均匀随机选择一条断开。当每个结点的度数均不超过 $2$ 时，称这朵花凋零，求期望凋零时间。

### 思路

首先，每个点度数不超过 $2$，等价于将这棵树分成若干条链。

设 $f_i$ 表示第一次称为凋零状态的答案，最终答案为：

随机断边相当于随机排列，总排列数为 $(n - 1)!$。

设 $T$ 为凋零时间，那么：

$$
P(T = i) = \frac{f_i}{((n - 1)!)}
$$

套上期望：

$$
E[T] = \sum_{i = 1}^{n - 1} i\times P(T = i) = \sum_{i = 1}^{n - 1} \frac{f_i}{(n - 1)!}\times i
$$

得到最终答案为：
 
$$
\sum_{i = 1}^{n - 1} \frac{f_i\times i}{(n - 1)!}
$$

我们考虑容斥一下，设 $dp_i$ 表示称为凋零状态的答案，可以得出：

$$
f_i = dp_i - \sum_{j = 1}^{i - 1} f_j
$$

接下来考虑怎么求 $dp$。

设 $g_{u, i, k}$ 表示 $u$ 的子树，断掉了 $i$ 条边，此时第 $u$ 个点度数为 $k(k\le 2)$ 的方案数。

那么 $dp_i = \sum_{k = 0}^2 g_{1, i, k}$。

设当前已经合并到儿子 $v$，儿子 $v$ 子树断了 $j$ 条边（那么合并后断边数为 $i + j$），对于边 $(u, v)$ 有两种情况：

- 不断开，此时 $u, v$ 度数均增加 $1$。由于 $u$ 度数不超过 $2$，所以 $v$ 度数只能是 $0/1$，方案数为：

$$
g_{u, i + j + 1, k + 1}\to g_{u, i + j + 1, k + 1} + g_{u, i, k}\times (g_{v, j, 0} + g_{v, j, 1})
$$

- 断开，此时 $u, v$ 度数不变，所以 $v$ 度数任意，方案数为：

$$
g_{u, i + j, k}\to g_{u, i + j, k} + g_{u, i, k}\times (g_{v, j, 0} + g_{v, j, 1} + g_{v, j, 2})
$$

初始化 $g_{u, 0, 0} = 1$。

复杂度和正常树形背包一样 $O(n^2)$。

### 代码

```cpp
#include <bits/stdc++.h>
#define ll long long
using namespace std;
const int mod = 985661441;
const int MAXN = 5010;
int n;
vector <int> G[MAXN];
int g[MAXN][MAXN][3];
int t[MAXN][3];
int fact[MAXN], inv[MAXN];
int f[MAXN], dp[MAXN];
int siz[MAXN];
int qpow(int a, int b) {
    int ans = 1;
    while (b) {
        if (b & 1) ans = 1ll * ans * a % mod;
        a = 1ll * a * a % mod;
        b >>= 1;
    }
    return ans;
}
void dfs(int u, int fa) {
    g[u][0][0] = 1;
    siz[u] = 1;
    for (auto v : G[u]) {
        if (v == fa) continue;
        dfs(v, u);
        for (int j = 0; j <= n; j++) {
            for (int k = 0; k < 3; k++) t[j][k] = g[u][j][k];
            g[u][j][0] = g[u][j][1] = g[u][j][2] = 0;
        }
        int qwq = siz[u];
        siz[u] += siz[v];
        for (int i = 0; i <= qwq; i++) {
            for (int j = 0; j <= siz[v]; j++) {
                int sum = ((ll)g[v][j][0] + g[v][j][1] + g[v][j][2]) % mod;
                for (int k = 0; k < 3; k++) {
                    if (t[i][k] == 0) continue;
                    if (k + 1 < 3) {
                        int val = (ll)(g[v][j][0] + g[v][j][1]) % mod;
                        g[u][i + j][k + 1] = (ll)(g[u][i + j][k + 1] + 1ll * t[i][k] * val % mod) % mod;
                    }
                    g[u][i + j + 1][k] = (ll)(g[u][i + j + 1][k] + 1ll * t[i][k] * sum % mod) % mod;
                }
            }
        }
    }
}
signed main() {
    ios::sync_with_stdio(0);
    cin.tie(0), cout.tie(0);
    cin >> n;
    for (int i = 2; i <= n; i++) {
        int ffa;
        cin >> ffa;
        G[ffa].push_back(i);
        G[i].push_back(ffa);
    }
    dfs(1, 0);
    for (int i = 0; i <= n; i++) 
        f[i] = (ll)((ll)g[1][i][0] + g[1][i][1] + g[1][i][2]) % mod;
    if (f[0] > 0) {
        cout <<  "0\n";
        return 0;
    }
    fact[0] = 1;
    for (int i = 1; i <= n; i++) {
        fact[i] = 1ll * fact[i - 1] * i % mod;
        inv[i] = qpow(fact[i], mod - 2);
    }
    int ans = 0;
    for (int i = 1; i < n; i++) {
        int qwq = 1ll * f[i] * fact[i] % mod * fact[n - i - 1] % mod;
        for (int j = 1; j < i; j++) qwq = (ll)(qwq - dp[j] % mod + mod) % mod;
        dp[i] = qwq;
        ans = (ll)(ans + 1ll * i * dp[i] % mod) % mod;
    }
    cout << 1ll * ans * inv[n - 1] % mod;
    return 0;
}
```
