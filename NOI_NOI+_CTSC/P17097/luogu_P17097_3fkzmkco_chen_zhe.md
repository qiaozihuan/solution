### 思路

设初始棋盘共有 $m$ 个空格。把之后选格子的过程看成一个随机排列：先随机生成这 $m$ 个空格的排列，然后双方依次按照排列顺序落子。

因此，排列中的前 $K=\lceil m/2\rceil$ 个位置会被放入白棋，剩余位置会被放入黑棋。任意一个大小为 $K$ 的空格集合成为白棋位置的概率都相同，因为每个集合恰好对应 $K!(m-K)!$ 个排列。

游戏实际会在某一方首次连通时结束，但这不会影响答案。可以在某一方获胜后继续按照已经生成的随机排列填满棋盘，因为已经形成的连接不会被后续落子破坏。另一方面，一个全部填满的 Hex 棋盘恰好满足以下两种情况之一：

- 白棋连接顶边和底边；
- 黑棋连接左边和右边。

所以，实际游戏的胜者就是把棋盘填满后的胜者。问题转化为：

> 从 $m$ 个空格中等概率选择恰好 $K$ 个填入白棋，其余填入黑棋，求最终白棋上下连通的方案比例。

直接枚举集合需要 $\binom{m}{K}$ 的时间，而 $m$ 最大为 $64$，无法接受。由于棋盘宽度只有 $8$，可以从上到下、从左到右依次处理格子，并用轮廓线 DP 维护白棋的连通情况。

处理到某个位置时，轮廓线在每一列恰好保留一个已经处理过的格子。对于轮廓线上的每个位置，记录：

- $0$：该位置不是白棋；
- $1$：该位置所在的白色连通块已经与顶边相连；
- 大于 $1$ 的编号：其他白色连通块。

同一个连通块的所有位置编号相同。编号本身没有意义，因此每次转移后，都按照连通块第一次在轮廓线上出现的顺序重新编号。这样，连通关系相同的状态会被合并。

额外记录已经把多少个初始空格填成了白棋。设 `dp[state][k]` 表示处理完当前前缀后，轮廓线状态为 `state`，且恰有 $k$ 个初始空格被填成白棋的方案数。

按照题目棋盘的坐标方向，处理位置 $(i,j)$ 时，已经处理过且可能与它相邻的格子有三个：

- 左边的 $(i,j-1)$；
- 左上方的 $(i-1,j)$；
- 右上方的 $(i-1,j+1)$。

如果当前位置放黑棋，就把轮廓线上第 $j$ 列清零。如果当前位置放白棋，就合并这三个位置对应的所有白色连通块；若当前位置在第一行，或者合并的某个连通块编号为 $1$，合并后的连通块也编号为 $1$。

对于初始为 `W` 或 `B` 的位置，转移是唯一的；对于初始为空的位置，分别进行放白棋和放黑棋两种转移，其中放白棋时令 $k$ 增加 $1$。

所有格子处理完毕后，轮廓线正好是棋盘的最后一行。此时状态中出现编号 $1$，当且仅当某个底边白格与顶边连通。因此，把这些状态的 `dp[state][K]` 相加，就得到白方获胜的补全方案数。

所有状态的 `dp[state][K]` 之和就是全部合法补全方案数，也就是 $\binom{m}{K}$。于是白方概率为“白方获胜方案数除以总方案数”，黑方概率为其补集。

上述 DP 不会遗漏方案，因为每个空格都分别枚举了最终填白和填黑两种可能；也不会重复计算，因为每个最终棋盘对应唯一的一系列逐格转移。轮廓线保存了所有仍有可能与未处理区域相连的白色连通块，因此忘掉已经离开轮廓线的连通块不会影响后续对上下连通的判断。

### 复杂度分析

设 $S$ 为宽度为 $n$ 时可能出现的规范化轮廓线状态数。

每个格子的每个状态至多产生两个转移。构造新状态需要 $O(n)$ 的时间，转移方案计数需要枚举至多 $m$ 个白棋数量，因此时间复杂度为 $O(n^2S(n+m))$，空间复杂度为 $O(Sm)$。

本题中 $n\le 8$、$m\le 64$，轮廓线状态数很小，可以通过。

最大方案数不超过 $\binom{64}{32}\approx 1.83\times 10^{18}$，可以使用 `unsigned long long` 保存。

### 参考代码

```cpp
#include <bits/stdc++.h>
using namespace std;

using ull = unsigned long long;
using Cnt = array<ull, 33>;

int n;

// 1 表示与顶边连通，其他连通块按首次出现顺序重新编号。
ull norm(array<int, 8> a) {
    int id[16] = {}, tot = 2;
    ull s = 0;
    for (int i = 0; i < n; ++i) {
        if (a[i] > 1) {
            if (!id[a[i]]) id[a[i]] = tot++;
            a[i] = id[a[i]];
        }
        s |= ull(a[i]) << (i * 4);
    }
    return s;
}

array<int, 8> decode(ull s) {
    array<int, 8> a{};
    for (int i = 0; i < n; ++i)
        a[i] = (s >> (i * 4)) & 15;
    return a;
}

ull putB(ull s, int c) {
    auto a = decode(s);
    a[c] = 0;
    return norm(a);
}

ull putW(ull s, int r, int c) {
    auto a = decode(s);
    int adj[3] = {
        a[c],
        c ? a[c - 1] : 0,
        c + 1 < n ? a[c + 1] : 0
    };

    bool top = (r == 0);
    int lab = 0;
    for (int x : adj) {
        if (x == 1) top = true;
        else if (x > 1 && !lab) lab = x;
    }
    if (top) lab = 1;
    else if (!lab) lab = 15; // 新连通块的临时编号。

    for (int x : adj) {
        if (!x || x == lab) continue;
        for (int i = 0; i < n; ++i)
            if (a[i] == x) a[i] = lab;
    }
    a[c] = lab;
    return norm(a);
}

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int T;
    cin >> T;
    cout << fixed << setprecision(6);

    while (T--) {
        cin >> n;
        vector<string> s(n, string(n, '.'));
        int m = 0;
        for (int i = 0; i < n; ++i) {
            for (int j = 0; j < n; ++j) {
                cin >> s[i][j];
                m += s[i][j] == '.';
            }
        }

        int need = (m + 1) / 2;
        unordered_map<ull, Cnt> dp, ndp;
        dp.reserve(20000);
        dp[0][0] = 1;

        for (int i = 0; i < n; ++i) {
            for (int j = 0; j < n; ++j) {
                ndp.clear();
                ndp.reserve(dp.size() * 2 + 10);
                for (const auto &[st, f] : dp) {
                    if (s[i][j] != 'W') {
                        ull ns = putB(st, j);
                        auto &to = ndp[ns];
                        for (int k = 0; k <= need; ++k)
                            to[k] += f[k];
                    }
                    if (s[i][j] != 'B') {
                        ull ns = putW(st, i, j);
                        auto &to = ndp[ns];
                        int d = s[i][j] == '.';
                        for (int k = 0; k + d <= need; ++k)
                            to[k + d] += f[k];
                    }
                }
                dp.swap(ndp);
            }
        }

        ull win = 0, sum = 0;
        for (const auto &[st, f] : dp) {
            sum += f[need];
            bool ok = false;
            for (int i = 0; i < n; ++i)
                if (((st >> (i * 4)) & 15) == 1) ok = true;
            if (ok) win += f[need];
        }

        long double ans = (long double)win / sum;
        cout << "White " << ans << " Black " << 1 - ans << '\n';
    }
    return 0;
}
```
