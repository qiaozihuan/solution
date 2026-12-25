> 无可奈何花落去，似曾相识燕归来

设 $f_i$ 表示断了 $i$ 条边后刚好凋零的概率，发现不好去重。

考虑容斥，设 $g_i$ 表示断了 $i$ 条边后已经凋零的概率，则 $f_i = g_i - \sum_{j=0}^{i-1} f_j$，这是可以递推的。

然后就要求 $g$，考虑树上 DP，概率可以换成方案数，只要求方案数就行了。

设 $dp_{u,i,k}$ 表示考虑 $u$ 的子树，共断了 $i$ 条边，$u$ 和子节点有 $k$ 条连边且凋零了的方案数，显然 $k\le 2$。

转移有：
* 不断开：$dp_{u,i,k}\times(dp_{v,j,0} + dp_{v,j,1}) + dp_{u,i + j,k + 1} \to dp_{u,i + j,k + 1}$。

* 断开：$dp_{u,i,k} \times (dp_{v,j,0} + dp_{v,j,1} + dp_{v,j,2}) + dp_{u,i + j + 1,k} \to dp_{u,i + j + 1,k}$。
- - -
那如何得到答案呢？

随机断边相当于将断边顺序随机排列，总排列数为 $(n-1)!$，则 $\displaystyle g_i = \sum_{k=0}^2 \frac{dp_{1,i,k}i!(n-i-1)!} {(i-1)!}$。

然后用递推式得到 $f$，将期望套上去得 $\displaystyle E(T) = \sum_{i=0}^{n-1} f_i\times i$。
```cpp
#include<bits/stdc++.h>
#define int long long

using namespace std;

const int N = 5e3 + 10;
const int P = 985661441;
int n, siz[N], dp[N][N][3], dpc[N][3];
int f[N], g[N], fact[N], inv[N], ans;
vector<int> e[N];

int qpow(int x, int y) {
    int res = 1;
    for(; y; x = x * x % P, y >>= 1)
        if(y & 1) res = res * x % P;
    return res;
}

void dfs(int u, int fa) {
    dp[u][0][0] = 1;
    for(int v : e[u]) {
        if(v == fa) continue;
        dfs(v, u);
        for(int i = 0; i <= siz[u]; i++) {
            for(int k = 0; k <= 2; k++) {
                dpc[i][k] = dp[u][i][k];
                dp[u][i][k] = 0;
            }
        }
        for(int i = 0; i <= siz[u]; i++)
            for(int j = 0; j <= siz[v]; j++) 
                for(int k = 0; k <= 2; k++) {
                    int tmp1 = (dp[v][j][0] + dp[v][j][1]) % P;
                    int tmp2 = (dp[v][j][0] + dp[v][j][1] + dp[v][j][2]) % P;
                    if(k < 2) (dp[u][i + j][k + 1] += dpc[i][k] * tmp1 % P) %= P;
                    (dp[u][i + j + 1][k] += dpc[i][k] * tmp2 % P) %= P;
                }
        siz[u] += siz[v];
    } siz[u]++;
}

signed main(void) {
    ios::sync_with_stdio(0);
    cin.tie(0), cout.tie(0);
    cin >> n;
    for(int i = 2; i <= n; i++) {
        int fa; cin >> fa;
        e[fa].push_back(i);
        e[i].push_back(fa);
    } dfs(1, 0);
    inv[0] = fact[0] = 1;
    for(int i = 1; i <= n; i++) {
        fact[i] = fact[i - 1] * i % P;
        inv[i] = qpow(fact[i], P - 2);
    }
    for(int i = 0, s = 0; i < n; i++) {
        g[i] = (dp[1][i][0] + dp[1][i][1] + dp[1][i][2]) % P;
        g[i] = g[i] * fact[i] % P * fact[n - i - 1] % P;
        f[i] = (P + g[i] - s) % P;
        (ans += f[i] * i % P) %= P;
        (s += f[i]) %= P;
    } 
    if(g[0] > 0) cout << 0;
    else cout << ans * inv[n - 1] % P;
}
```
