dp 套 dp。

首先显然考虑对兑奖串进行 dp。设当前填到了第 $i$ 位，则考虑设 $f_{i,0/1/2,S}$，其中 $0/1/2$ 表示目前连续填了 `NOI` 串中的前几位，$S$ 表示当前匹配奖章串的状态。

考虑如何表示状态。发现由于最长公共子序列不一定是奖章串中连续的一段，可能的状态数大概是 $2^K$ 种。注意到最长公共子序列是一个经典的 dp 问题，考虑设 $g_{i,j}$，显然有 $g_{i,j}=\max(g_{i-1,j},g_{i,j-1},(g_{i-1,j-1}+1)[s_i=t_j])$。

在原问题中，$s$ 的字符为依次加入的，则考虑去掉第一维，用新字符 $c$ 更新 $g$，则有：$g_{j}=\max(g'_{j},g_{j-1},(g'_{j-1}+1)[c=t_j])$，这里 $g'$ 表示更新前的状态。

很明显，如上的一个 $g$ 一一对应到一个匹配状态，但是直接把 $g$ 数组作为 $S$ 较麻烦。注意到一个重要事实 $0\le g_{i+1}-g_i\le 1$，所以可以将 $g$ 的差分数组作为 $S$，转移的时候枚举字符 $c$ 并将 $S$ 更新为新状态。

代码：

```cpp
#include <bits/stdc++.h>
#define ll long long
using namespace std;
const int N = 1e3 + 10, K = 15 + 10;
const int mod = 1e9 + 7;
int n, m, t[K];
char ts[K];
ll f[2][3][1 << 15];
int s[K];
int stat_trans(int k, int ch) {
    for (int i = 0; i < m; i++) s[i] = (k >> i & 1) + (i == 0 ? 0 : s[i - 1]);
    int sf = 0, ret = 0;
    for (int i = 0; i < m; i++) {
        int cur = max(s[i], sf);
        if (t[i] == ch) cur = max(cur, (i == 0 ? 0 : s[i - 1]) + 1);
        assert(cur - sf < 2);
        ret |= ((cur - sf) << i);
        sf = cur;
    }
    return ret;
}
int ans[K];
int main() {
    ios::sync_with_stdio(false);
    cin.tie(0), cout.tie(0);
    cin >> n >> m >> ts;
    for (int i = 0; i < m; i++) t[i] = (ts[i] == 'N' ? 0 : (ts[i] == 'O' ? 1 : 2));
    f[0][0][0] = 1;
    for (int i = 0; i < n; i++) {
        for (int j = 0; j < 3; j++) {
            for (int k = 0; k < (1 << m); k++) {
                f[i & 1 ^ 1][j][k] = 0;
            }
        }
        for (int j = 0; j < 3; j++) {
            for (int k = 0; k < (1 << m); k++) {
                if (!f[i & 1][j][k]) continue;
                for (int c = 0; c < (j == 2 ? 2 : 3); c++) {
                    (f[i & 1 ^ 1][(j == c ? j + 1 : (c == 0 ? 1 : 0))][stat_trans(k, c)] += f[i & 1][j][k]) %= mod;
                }
            }
        }
    }
    for (int i = 0; i < (1 << m); i++) {
        int pc = __builtin_popcount(i);
        (ans[pc] += (f[n & 1][0][i] + f[n & 1][1][i] + f[n & 1][2][i]) % mod) %= mod;
    }
    for (int i = 0; i <= m; i++) cout << ans[i] << '\n';
    return 0;
}
```
