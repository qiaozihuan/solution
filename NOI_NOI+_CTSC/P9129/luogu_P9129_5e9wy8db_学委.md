- 题意：给出 $1 \sim 9$ 数组 $a$，并给出 $A$ 和 $B$，和 $q$ 个询问，求 $l_i$ 到 $r_i$ 之间的数从左往右依次三选一操作（放到队首，放到队尾，忽略）有几种方案可以拼出 $A$ 到 $B$ 之间的数。

首先题意转化为求拼出的数小于等于 $A - 1$ 和小于等于 $B$ 的方案数，两个方案数相减得到答案。

接下来考虑如何拼出相邻的数字小于等于 $B$ 的数。显然长度小于 $B$ 的长度的方案均可行。下面考虑长度与 $B$ 一致的方案。

对每个询问，从 $a_{l_i}$ 开始取数，令 $f_{t, i, j}$ 表示取到第 $a_t$（可不取），拼成 $B_i \sim B_j$ 的方案数（这里将 $B$ 视为一个字符数组）。这是一个区间动态规划，$i$ 到 $j$ 可由 $i \sim j - 1$ 或 $i - 1 \sim j$ 转移而来。转移方程为：

$$\begin{aligned}
& f_{t, i, j} = f_{t, i, j} + f_{t - 1, i + 1, j}, \text{if } a_t = B_i \\
& f_{t, i, j} = f_{t, i, j} +  f_{t - 1, i, j - 1}, \text{if } a_t = B_j
\end{aligned}$$

当拼出第 $k$ 位小于 $B_k$ 的数，且第 $k$ 位之前与 $B$ 一致的数时，$k$ 之后的数可以任取。因此令 $g_{t, i, k, j}$ 表示取到 $a_t$，拼出 $B_i$ 到 $B_{k - 1}$，第 $k$ 位小于 $B_k$ 且第 $k + 1 \sim j$ 位任意取的方案数。转移方程如下：

$$\begin{aligned}
& g_{t, i, k, j} = g_{t, i, k, j} + C_{t - l_i}^{j - k} \times 2^{j - k} , \text{if } i = k \text{ and } a_t < B_i \\
& g_{t, i, k, j} = g_{t, i, k, j} + g_{t - 1, i + 1, k, j}, \text{if } i \neq k \text{ and } a_t = B_i \\
& g_{t, i, k, j} = g_{t, i, k, j} + f_{t - 1, i, j - 1}, \text{if } j = k \text{ and } a_t < B_j \\
& g_{t, i, k, j} = g_{t, i, k, j} + g_{t - 1, i, k, j - 1}, \text{if } j \neq k\\
\end{aligned}$$

最终答案为 $\sum_{k = 1}^{\textrm{len}(B)}g_{r_i, 1, k, \textrm{len(B)}} + f_{r_i, 1, \textrm{len}(B)}$. 需注意边界条件。

为避免对每一个询问做一次 dp，考虑将所有询问离线，按照左端点排序。同一左端点的询问只需做同一次 dp 即可。

复杂度 $O(n ^ 2 (\log_{10}B) ^ 3)$，常数较小，经测试可以在 0.5s 左右通过最大数据。

```cpp
#include <bits/stdc++.h>
using namespace std;

typedef long long ll;
const int N = 305;
const int Q = 5e4 + 5;
const int P = 1e9 + 7;

struct Que {
    int l, r;
    int id;
};

ll A, B;
int n, q;
int a[N];
Que que[Q];
int ans[Q];
int f[N][20][20];
int g[N][20][20][20];

int C[N][N];
int _2[N];

void calculate_and_contribute(ll key, int coff) {
    int q_ptr = 1;
    int sep[20], cnt = 0;
    {
        ll p = key;
        while (p) {
            sep[++cnt] = p % 10;
            p /= 10;
        }
        std::reverse(sep + 1, sep + cnt + 1);
    }

    for (int q_l = 1; q_l <= n; q_l++) {
        // 统计从 q_l 开始向右选牌的方案数
        // f[t, i, k, j] 选到 t （可以不选）拼成 key i 到 j 的方案数
        memset(f, 0, sizeof(f));
        memset(g, 0, sizeof(g));
        for (int t = q_l; t <= n; t++) {
            for (int len = 1; len <= cnt; len++) {
                for (int i = 1; i + len - 1 <= cnt; i++) {
                    int j = i + len - 1;
                    // 令 $f_{t, i, j}$ 表示取到第 $a_t$（可不取），拼成 $B_i \sim B_j$ 的方案数（这里将 $B$ 视为一个字符数组）。这是一个区间动态规划，$i$ 到 $j$ 可由 $i \sim j - 1$ 或 $i - 1 \sim j$ 转移而来。转移方程为：
                    (f[t][i][j] += f[t - 1][i][j]) %= P;
                    if (len == 1) { // i == j
                        if (a[t] == sep[i]) {
                            // 1 or 2 method
                            (f[t][i][j] += 2) %= P;
                        }
                    } else {
                        // 加前面 ( 1 method )
                        if (a[t] == sep[i]) {
                            (f[t][i][j] += f[t - 1][i + 1][j]) %= P;
                        }
                        // ( 2 method )
                        if (a[t] == sep[j]) {
                            (f[t][i][j] += f[t - 1][i][j - 1]) %= P;
                        }
                    }
                }
            }
        }
        for (int t = q_l; t <= n; t++) {
            for (int len = 1; len <= cnt; len++) {
                for (int i = 1; i + len - 1 <= cnt; i++) {
                    int j = i + len - 1;
                    for (int k = i; k <= j; k++) {
                        // 当拼出第 $k$ 位小于 $B_k$ 的数，且第 $k$ 位之前与 $B$ 一致的数时，$k$ 之后的数可以任取。因此令 $g_{t, i, k, j}$ 表示取到 $a_t$，拼出 $B_i$ 到 $B_{k - 1}$，第 $k$ 位小于 $B_k$ 且第 $k + 1 \sim j$ 位任意取的方案数。转移方程如下：
                        // 1 method, add to i
                        (g[t][i][k][j] += g[t - 1][i][k][j]) %= P;
                        if (i == k) {
                            if (a[t] < sep[i]) {
                                // [at as small] + all-rand way
                                int all_rand_ways = (ll)C[t - q_l][j - k] * _2[j - k] % P;
                                (g[t][i][k][j] += all_rand_ways) %= P;
                            }
                        } else {
                            // [a_t as eq] + something
                            if (a[t] == sep[i])
                                (g[t][i][k][j] += g[t - 1][i + 1][k][j]) %= P;
                        }
                        // 2 method, add to j
                        if (k == j) {
                            if (a[t] < sep[j]) {
                                // all-same way + [a_t as small]
                                int all_same_ways = i == j ? 1 : f[t - 1][i][j - 1];
                                (g[t][i][k][j] += all_same_ways) %= P;
                            }
                        } else {
                            // something + [a_t as rand]
                            (g[t][i][k][j] += g[t - 1][i][k][j - 1]) %= P;
                        }
                    }
                }
            }
        }
        // 最终答案为 $\sum_{k = 1}^{\textrm{len}(B)}g_{r_i, 1, k, \textrm{len(B)}} + f_{r_i, 1, \textrm{len}(B)}$. 需注意边界条件。

        // 为避免对每一个询问做一次 dp，考虑将所有询问离线，按照左端点排序。同一左端点的询问只需做同一次 dp 即可。
        while (que[q_ptr].l == q_l && q_ptr <= q) {
            // 显然长度小于 $B$ 的长度的方案均可行。
            int ran = que[q_ptr].r - q_l + 1;
            for (int len = 0; len <= cnt - 1; len++) {
                // 短 method
                ll short_method = (ll)coff * C[ran][len] % P * _2[len] % P;
                short_method = (short_method + P) % P;
                (ans[que[q_ptr].id] += short_method) %= P;
            }
            for (int k = 1; k <= cnt; k++) {
                ll eq_k_less_rand = (ll)coff * g[que[q_ptr].r][1][k][cnt] % P;
                eq_k_less_rand = (eq_k_less_rand + P) % P;
                (ans[que[q_ptr].id] += eq_k_less_rand) %= P;
            }
            ll eq_method = (ll)coff * f[que[q_ptr].r][1][cnt] % P;
            eq_method = (eq_method + P) % P;
            (ans[que[q_ptr].id] += eq_method) %= P;
            ++q_ptr;
        }
    }
}

int main() {
    scanf("%d%lld%lld", &n, &A, &B);
    for (int i = 1; i <= n; i++) {
        scanf("%d", &a[i]);
    }
    scanf("%d", &q);
    for (int i = 1; i <= q; i++) {
        scanf("%d%d", &que[i].l, &que[i].r);
        que[i].id = i;
    }
    sort(que + 1, que + q + 1, [](const Que& a, const Que& b) {
        if (a.l != b.l)
            return a.l < b.l;
        return a.r < b.r;
    });
    _2[0] = 1;
    for (int i = 1; i <= n; i++)
        _2[i] = _2[i - 1] * 2 % P;
    for (int i = 0; i <= n; i++) {
        for (int j = 0; j <= i; j++) {
            if (j == 0 || j == i || i == 0) {
                C[i][j] = 1;
                continue;
            }
            C[i][j] = (C[i - 1][j - 1] + C[i - 1][j]) % P;
        }
    }
    calculate_and_contribute(B, +1);
    if (A > 1)
        calculate_and_contribute(A - 1, -1);
    for (int i = 1; i <= q; i++) {
        printf("%d\n", ans[i]);
    }
    return 0;
}

```
