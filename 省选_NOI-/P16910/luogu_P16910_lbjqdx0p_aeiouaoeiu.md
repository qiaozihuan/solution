直接 dp 是困难的，因为无法描述 $B$ 中的内容。求和，考虑枚举 $x$，计算 $a_x$ 能被加进 $C$ 中的方案数。

下文设 $\text{suf}_i=\sum_{k = i}^m\text{popcount}(o_k)$，表示第 $i\sim m$ 次操作一共会产生多少种情况。

这个方案数可以拆成两部分，一个是直接 $A\to C$，一个是 $A\to B\to C$。先处理 $A\to C$ 部分，设 $f_{i, j}$ 表示已经完成前 $i$ 个操作，$A$ 顶端是 $a_j$ 的方案数，考虑第 $i+1$ 次操作是什么，转移是简单的。

- 操作 $1$：$f_{i,j}\to f_{i+1, j+1}$，这时若 $j = x$，$a_x$ 可以直接乘上 $f_{i, j}\times \text{suf}_{i+2}$ 加到答案里，表示 $a_x$ 通过 $A\to C$ 路径进入 $C$ 的贡献。
- 操作 $2$：$f_{i,j}\to f_{i+1, j+1}$。
- 操作 $3$：$f_{i,j}\to f_{i+1, j}$。

接下来处理 $A\to B\to C$，设 $g_{i,j,k}$ 表示已经完成前 $i$ 个操作，$A$ 顶端是 $a_j$，对 $a_x$ 而言，它在 $B$ 中还有 $k$ 个数压在它上面的方案数。

$g$ 的初值可以在计算 $f$ 时顺便统计，对操作 $2$ 转移中 $j=x$ 的情况，有 $f_{i,j}\to g_{i+1,j+1,0}$。

依旧考虑下一次操作是什么，$g$ 的转移是类似的。

由于整个 $g$ 的 dp 是 $\Omicron(n^2m)$ 的，目前复杂度是 $\Omicron(n^3m)$ 的，考虑优化。

进一步观察，发现枚举 $x$ 是不必要的，具体如下。

对 $f$ 的转移，显然与 $x$ 没什么关系，$j=x$ 加入答案的情况可以直接对所有 $j$ 这么做。

对 $g$ 的转移，发现其本质上就是追踪了 $B$ 中某个特定位置，与 $a_x$ 的值没什么关系，于是可以将所有 $x$ 得到的 $g$ 合并到一起做，将初值改为 $f_{i,j}\times a_j\to g_{i+1,j+1,0}$，对所有 $j$ 这么做，然后对 $g$ 转移就可以了。

这样复杂度就是 $\Omicron(n^2m)$ 的了。

:::info[code]
```cpp
#include <bits/stdc++.h>
#define pb emplace_back
#define mp make_pair
using namespace std;
typedef long long ll;
const int maxn = 207, ee = 1e9, p = 998244353;
int n, m, a[maxn], o[maxn << 1], suf[maxn << 1];
int f[maxn << 1][maxn], g[maxn << 1][maxn][maxn], ans;
void ups(int &a, int b) {
    a = (a + b >= p) ? (a + b - p) : (a + b);
}
int solve(void) {
    cin >> n >> m;
    for (int i = 1; i <= n; i++) cin >> a[i];
    for (int i = 1; i <= m; i++) {
        cin >> o[i];
        suf[i] = __builtin_popcount(o[i]);
    }
    suf[m + 1] = 1;
    for (int i = m; i >= 1; i--) suf[i] = suf[i + 1] * 1ll * suf[i] % p;
    ans = 0;
    memset(f, 0, sizeof(f));
    memset(g, 0, sizeof(g));
    f[0][1] = 1;
    for (int i = 0; i < m; i++) {
        for (int j = 1; j <= n + 1; j++) {
            if (!f[i][j]) continue;
            for (int k = 0; k <= 2; k++) {
                if (!(o[i + 1] >> k & 1)) continue;
                if (k == 0) {
                    if (j != n + 1) ups(ans, f[i][j] * 1ll * a[j] % p * suf[i + 2] % p);
                    ups(f[i + 1][min(j + 1, n + 1)], f[i][j]);
                } else if (k == 1) {
                    if (j != n + 1) ups(g[i + 1][j + 1][0], f[i][j] * 1ll * a[j] % p);
                    ups(f[i + 1][min(j + 1, n + 1)], f[i][j]);
                } else if (k == 2){
                    ups(f[i + 1][j], f[i][j]);
                }
            }
        }
    }
    for (int i = 1; i < m; i++) {
        for (int j = 1; j <= n + 1; j++) {
            for (int k = 0; k < n; k++) {
                if (!g[i][j][k]) continue;
                for (int op = 0; op <= 2; op++) {
                    if (!(o[i + 1] >> op & 1)) continue;
                    if (op == 0) {
                        ups(g[i + 1][min(j + 1, n + 1)][k], g[i][j][k]);
                    } else if (op == 1) {
                        if (j != n + 1) ups(g[i + 1][j + 1][k + 1], g[i][j][k]);
                        else ups(g[i + 1][j][k], g[i][j][k]);
                    } else if (op == 2) {
                        if (k == 0) ups(ans, g[i][j][k] * 1ll * suf[i + 2] % p);
                        else ups(g[i + 1][j][k - 1], g[i][j][k]);
                    }
                }
            }
        }
    }
    return ans;
}
int main(void) {
    //freopen("data.in", "r", stdin);
    //freopen("data.out", "w", stdout);
    ios::sync_with_stdio(0), cin.tie(0);

    int T, c;
    cin >> T >> c;
    for (; T--; ) {
        cout << solve() << "\n";
    }

    return 0;
}
```
:::
