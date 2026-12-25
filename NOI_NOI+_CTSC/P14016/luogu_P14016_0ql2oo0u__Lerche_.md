好像 dmy 集训时 jly 讲过这个题，可以在 $O(n^2)$ 的时间复杂度求出所有“满足第 $k$ 位为 $v$ 的拓扑序个数”问题的答案，但之前没有听懂，看到题后又想了一下，大概搞懂了。

对于一颗树，可以将一颗子树插入后求出其拓扑序，即对于两颗以 $u,v$ 为根节点的树，其子树大小为 $s_u,s_v$，拓扑序个数分别是 $f_u,f_v$，则将 $v$ 加入到 $u$ 的子树，即可得到 $f_{u}'\gets f_u\binom{s_u+s_v-1}{s_v}f_v$。

考虑设 $g_{u,i}$ 表示 $u$ 在第 $i$ 位的拓扑序个数，枚举 $u$ 的儿子 $v$，并试图从 $g_{u,i}\to g_{v,j},j>i$。

考虑先撤销掉 $g_{u,i}$ 中 $v$ 子树的影响（我们希望规定 $v$ 在拓扑序的位置，但是原本的计数方法并没有约束，所以要先撤销掉）。然后再加上第 $j$ 位为 $v$ 的约束。第一步中 $v$ 子树拓扑序位置的选择范围是 $[i+1,n]$，第二步确定 $v$ 的位置后，$v$ 子树（不含 $v$）的选择范围是 $[j+1,n]$，转移式写出来即为：

$$g_{v,j}\gets \dfrac{g_{u,i}}{\binom{n-i}{s_v}f_v}\times \binom{n-j}{s_v-1}f_v$$

注意到 $f_v$ 其实在分子分母上被消掉了，所以只需要求 $f_1$ 去初始化 $g_{1,1}$，求 $f$ 就是很简单的。把转移式写出来：

$$g_{v,j}=\binom{n-j}{s_v-1}\sum_{i=1}^{j-1}g_{u,i}\binom{n-i}{s_v}^{-1}$$

式子后面的合式可以先枚举 $v$，然后得到 $u$ 前缀和预处理的，最终 dp 就做到了 $O(n^2)$。

```cpp
#include <bits/stdc++.h>
using namespace std;
const int N = 5005;
const int mod = 998244353;
typedef long long ll;
int n, f[N], siz[N];
ll fac[N], inv[N], dp[N][N];
ll ksm(ll a, ll b) {
    ll ans = 1;
    while (b) {
        if (b & 1) {
            ans = (ans * a) % mod;
        }
        a = (a * a) % mod;
        b >>= 1;
    }
    return ans;
}
ll C(ll n, ll m) {
    return fac[n] * inv[m] % mod * inv[n - m] % mod;
}
ll invC(ll n, ll m) {
    return inv[n] * fac[m] % mod * fac[n - m] % mod;
}
int main() {
    scanf("%d", &n);
    siz[1] = 1;
    for (int i = 2; i <= n; i++) {
        scanf("%d", f + i);
        siz[i] = 1;
    }
    for (int i = n; i >= 2; i--) {
        siz[f[i]] += siz[i];
    }
    fac[0] = inv[0] = 1;
    dp[1][1] = 1;
    for (int i = 1; i <= n; i++) {
        fac[i] = fac[i - 1] * i % mod;
        inv[i] = ksm(fac[i], mod - 2);
        (dp[1][1] *= ksm(siz[i], mod - 2)) %= mod;
    }
    (dp[1][1] *= fac[n]) %= mod;
    for (int v = 2; v <= n; v++) {
        int u = f[v];
        ll sum = 0;
        for (int j = 1; j <= n - siz[v] + 1; j++) {
            dp[v][j] = (sum * C(n - j, siz[v] - 1)) % mod;
            (sum += dp[u][j] * invC(n - j, siz[v])) %= mod;
        }
    }
    for (int i = 1; i <= n; i++) {
        printf("%lld ", dp[i][i]);
    }
    return 0;
}
```
