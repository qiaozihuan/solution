## 题目大意

给出包含 $n$ 个位于左端的点 $L_i$ 和 $n$ 个位于右端的点 $R_i$ 的二分图，每条从 $L_i$ 出发的边到达的点 $R_j$，都满足 $j\ge i$，且从 $L_i$ 出发的边小于等于 $3$ 条且至少有一条。

现在你要删除一些边，使得满足对于所有题目给出的数对 $(L_i,L_j)$，都分别存在从 $L_i$ 和 $L_j$ 出发的边。并且满足所有位于右端的点都被连接。

题目给出了每个左端的点的权值 $m_i$，若 $d_i$ 为连接 $L_i$ 的边数，则你需最小化新图的 $\sum_{i=1}^nm_i^{d_i}$。

数据范围：$1\le n\le 18$。

## 思路

首先注意到 $n\le 18$，考虑 $2^n$ 级别时间复杂度的算法。

很容易想到状压 DP，我们枚举每个 $L_i$ 和 $R_i$ 的状态，若状态为 $0$ 则表示未被连接，否则就代表已被连接。

但是这样一共有 $2^{2n}$ 种状态，考虑优化。

我们维护 $n$ 层状态，第 $i$ 层表示 $L_1$ 到 $L_i$ 已被唯一确定，正在计算的是要保留哪些从 $L_{i+1}$ 出发的边。

很显然，因为只有 $L_{i+1}$ 到 $L_{n}$ 才有可能新连出一条边，而题目要求所有 $L_i$ 只能连接 $j\ge i$ 的 $R_j$，所以此时 $R_1$ 到 $R_i$ 都是被连接的。

因此我们不需要维护 $R_1$ 到 $R_i$ 的状态，它们恒为 $1$。

同时我们发现转移不需要用到 $L_{i+1}$ 到 $L_n$ 的状态，（因为它们还没有被固定），因此我们只需要维护 $L_1$ 到 $L_i$ 和 $R_{i+1}$ 到 $R_{n}$ 的状态即可。

由于要维护 $n\cdot 2^n$ 个状态，每个状态的转移需枚举每条边的使用情况，需计算 $2^3$ 次，时间复杂度为 $O(n\cdot 2^n)$。

## 代码

```cpp
#include<bits/stdc++.h>
using namespace std;

#define int long long
#define rep(i,a,b) for(int i = (a);i <= (b);++i)

const int INF = 3e18;
const int N = 20;
const int M = (1 << 19);
int T, n, dp[N][M], g[N][N], l[N][N], m[N];
vector<int> e[N];

// 低 i 位是 L_1..L_i 选择，高 n-i 位是 R_{i+1}..R_n 覆盖
// 处理 L_{i+1} 前，第 i 位是 R_{i+1} 覆盖；处理后切换为 L_{i+1} 选择
inline int check(int x, int s) {
    // 查 L_1..L_{x-1} 是否与 L_x 冲突，低 x-1 位是 L 选择
    rep (i, 1, x - 1) {
        if ((s & (1 << (i - 1))) && l[i][x]) return 0;
    }
    return 1;
}

signed main() {
    ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
    cin >> T;
    while (T--) {
        cin >> n;
        rep (i, 1, n) e[i].clear();
        rep (i, 1, n) {
            rep (j, 1, n) {
                char c; cin >> c;
                g[i][j] = c - '0';
                if (g[i][j]) e[i].emplace_back(j);
            }
        }
        rep (i, 1, n) {
            rep (j, 1, n) {
                char c; cin >> c;
                l[i][j] = c - '0';
            }
        }
        rep (i, 1, n) cin >> m[i];

        rep (i, 0, n) rep (s, 0, (1 << n) - 1) dp[i][s] = INF;
        dp[0][0] = 0;

        rep (i, 0, n - 1) {
            rep (s, 0, (1 << n) - 1) {
                if (dp[i][s] == INF) continue;
                int lim = e[i + 1].size();
                if (!check(i + 1, s)) lim = 0; // 冲突则只能不选
                rep (j, 0, (1 << lim) - 1) {
                    int w = 1, ns = s;
                    rep (idx, 0, lim - 1) {
                        int v = e[i + 1][idx];
                        if (j & (1 << idx)) {
                            w *= m[i + 1];
                            ns |= (1 << (v - 1)); // R_v 覆盖，v-1 >= i
                        }
                    }
                    // R_{i+1} 必须被覆盖（第 i 位，切换前是 R 覆盖）
                    if (!(ns & (1 << i))) continue;
                    // 切换第 i 位：从 R_{i+1} 覆盖 -> L_{i+1} 选择
                    if (j == 0) {
                        ns &= ~(1 << i); // 不选 L_{i+1}
                        w = 0;
                    } else {
                        ns |= (1 << i);  // 选了 L_{i+1}
                    }
                    dp[i + 1][ns] = min(dp[i + 1][ns], dp[i][s] + w);
                }
            }
        }

        int ans = INF;
        rep (s, 0, (1 << n) - 1) ans = min(ans, dp[n][s]);
        cout << (ans >= INF ? -1 : ans) << '\n';
    }
    return 0;
}

```
