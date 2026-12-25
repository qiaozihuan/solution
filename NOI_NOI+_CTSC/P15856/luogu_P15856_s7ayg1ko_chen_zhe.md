### 思路

将去程反向后，去程和回程就对应两条有区分的、从左上角走到右下角的最短路径。为了统一处理街区内部的道路，把每个街区细分成 $2\times2$ 的网格。使用从 $0$ 开始的坐标，展开后的地图有 $R=2n-1$ 行、$C=2m-1$ 列：偶数行上的水平道路、偶数列上的竖直道路始终存在，其余道路是否存在取决于所在街区的输入。原有道路上增加的中点不影响方案数。由于沿地图边界可以走出一条曼哈顿距离长度的路径，最短路径一定只向右、向下移动。

让两个人分别沿这两条路径同步行走。每走一步，行列坐标之和都会增加 $1$，因此走了 $t$ 步后，只需要知道两个人的行坐标，就能确定他们的位置。设 $f_t(x,y)$ 表示两个人分别位于 $(x,t-x)$、$(y,t-y)$，且此前没有共用道路的方案数。每条道路连接的两层是固定的，所以两个人如果共用某条道路，一定会在同一步使用它。这样，转移时只需检查本次移动是否共用道路，不必记录此前走过哪些边。

对当前第 $t$ 层，令 $r_x$ 表示能否从左侧进入 $(x,t-x)$，$d_x$ 表示能否从上侧进入该位置，二者均为 $0$ 或 $1$。当 $x<y$ 时，两个人到达的位置不同，本次移动不可能共用道路，可以枚举两个人分别从哪个方向到达。为了方便后续压位，固定 $x$，先处理第一个人的移动，再处理第二个人的移动：

$$
\begin{aligned}
g_y
&=r_xf_{t-1}(x,y)+d_xf_{t-1}(x-1,y),\\
f_t(x,y)
&=r_yg_y+d_yg_{y-1}\qquad(x<y).
\end{aligned}
$$

所有运算对 $1000$ 取模，越界状态视为 $0$。当 $x=y$ 时，两个人到达同一个路口，必须一个从左侧进入、另一个从上侧进入。交换两个人的身份后，方案数不变，即 $f_t(x,y)=f_t(y,x)$，所以对角线的转移为

$$
f_t(x,x)=2r_xd_xf_{t-1}(x-1,x).
$$

利用对称性，我们只保存 $x\le y$ 的状态。当 $x<y$ 时，转移涉及的上一层状态也都满足第一个行坐标不大于第二个行坐标，因此可以直接使用这部分存储。这里仍然统计有区分的两条路径，只是省去了另一半相等的状态。初始化 $f_0(0,0)=1$，最终答案为 $f_{R+C-2}(R-1,R-1)$，不需要额外乘 $2$。上述转移枚举了两个行走方向的所有组合，并且恰好排除了共用道路的情况，因此能够不重不漏地统计答案。

接下来优化转移的常数。每个状态对 $1000$ 取模后小于 $1000$，可以用一个 `unsigned long long` 保存连续的 $5$ 个状态，每个状态占 $12$ 位，共使用低 $60$ 位。前面的两步转移每次都只需要将两个数相加，最大结果为 $1998$，不会向相邻的 $12$ 位字段进位。因此，一次整数加法就能同时完成 $5$ 个状态的加法。

还需要同时完成这 $5$ 个数的取模。对于某个字段中的数 $v$，有 $0\le v\le1998$，因此 $v\ge1000$ 当且仅当 $v+1048\ge2048$。给每个字段加上 $1048$ 后，检查该字段从低到高编号为 $11$ 的二进制位，就能判断是否需要减去 $1000$。代码中，`ADD` 的每个字段都是 $1048$，`HIGH` 的每个字段都是 $2048$。于是 `(v + ADD) & HIGH` 提取了五个判断结果，再右移 $11$ 位、乘以 $1000$，就得到了每个字段需要减去的数。整个过程中，字段内的数始终小于 $4096$，加法不会跨字段进位，减法也不会跨字段借位。

实现转移时，用道路是否存在生成掩码：对应道路存在时，该字段的 $12$ 位全部为 $1$，否则全部为 $0$。先通过掩码和加法同时算出五个 $g_y$，再将结果左移 $12$ 位，并从上一个整数补入其最后一个字段，就能取得对应的 $g_{y-1}$。随后完成第二步转移。对角线使用单独的公式覆盖，并清除 $y<x$ 的字段。按步数滚动数组即可，不需要保存所有层。

为了减少状态数，读入后可以先转置地图，使 $n\le m$。若 $n=m=1$，起终点相同，只有空路径这一种方案；若恰有一个维度为 $1$，去程和回程必然共用道路，答案为 $0$。

### 复杂度分析

转置后，设 $R=2\min(n,m)-1$、$C=2\max(n,m)-1$。

共有 $O(R+C)$ 层，每层至多计算 $O(R\lceil R/5\rceil)$ 组压位状态。由于 $R\le C$，时间复杂度为

$$
O\left(RC\left\lceil\frac R5\right\rceil\right).
$$

存储地图以及两层压位状态，空间复杂度为

$$
O\left(nm+R\left\lceil\frac R5\right\rceil\right).
$$

这里每组固定处理 $5$ 个状态，因此按通常的渐进记法，时间复杂度仍为 $O(nm\min(n,m))$，空间复杂度为 $O(nm+\min(n,m)^2)$。压位优化降低了实际运行中的常数。

### 参考代码

```cpp
#include <bits/stdc++.h>
using namespace std;
using ull = unsigned long long;

const int MOD = 1000, B = 5, S = 12;
const ull MASK = (1ULL << S) - 1, ALL = (1ULL << (B * S)) - 1;
ull high, add;

// 每个字段中的数均小于 2000，同时对五个字段取模。
inline ull mod(ull v) {
    ull flag = (v + add) & high;
    return v - (flag >> 11) * MOD;
}

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n, m;
    cin >> n >> m;
    vector<vector<int>> a(n - 1, vector<int>(m - 1));
    for (auto &row : a)
        for (int &v : row) cin >> v;
    if (n == 1 || m == 1) {
        cout << (n == 1 && m == 1 ? 1 : 0) << '\n';
        return 0;
    }
    if (n > m) {
        vector<vector<int>> b(m - 1, vector<int>(n - 1));
        for (int i = 0; i < n - 1; ++i)
            for (int j = 0; j < m - 1; ++j) b[j][i] = a[i][j];
        a.swap(b);
        swap(n, m);
    }
    for (int k = 0; k < B; ++k) {
        high |= 2048ULL << (k * S);
        add |= 1048ULL << (k * S);
    }

    int R = 2 * n - 1, C = 2 * m - 1, K = (R + B - 1) / B;
    vector<vector<ull>> dp(R, vector<ull>(K)), ndp = dp;
    vector<int> r(R), d(R);     // 是否可以从左侧、上侧进入。
    vector<ull> mr(K), md(K);   // 对应的压位掩码。
    dp[0][0] = 1;
    for (int t = 1; t <= R + C - 2; ++t) {
        int lo = max(0, t - C + 1), hi = min(R - 1, t);
        fill(mr.begin(), mr.end(), 0);
        fill(md.begin(), md.end(), 0);
        for (int x = lo; x <= hi; ++x) {
            int y = t - x;
            r[x] = y > 0 && (x % 2 == 0 || a[x / 2][(y - 1) / 2]);
            d[x] = x > 0 && (y % 2 == 0 || a[(x - 1) / 2][y / 2]);
            if (r[x]) mr[x / B] |= MASK << (x % B * S);
            if (d[x]) md[x / B] |= MASK << (x % B * S);
        }
        for (int x = lo; x <= hi; ++x) {
            ull rx = r[x] ? ALL : 0, dx = d[x] ? ALL : 0;
            const auto &row = dp[x];
            const auto &up = dp[max(0, x - 1)];
            ull last = 0;
            for (int j = x / B; j <= hi / B; ++j) {
                ull v = mod((row[j] & rx) + (up[j] & dx));
                // 左移一个字段，并补入上一组的最后一个字段。
                ull w = (v << S) | (last >> ((B - 1) * S));
                ndp[x][j] = mod((v & mr[j]) + (w & md[j]));
                last = v;
            }
            // 同一个路口只能从不同的两条边进入。
            int diag = 0, s = x % B * S;
            if (r[x] && d[x]) diag = 2 * ((up[x / B] >> s) & MASK) % MOD;
            // 清除对角线及其左侧字段，再写入正确的对角线状态。
            ull keep = ALL ^ ((1ULL << (s + S)) - 1);
            ndp[x][x / B] = (ndp[x][x / B] & keep) | (ull(diag) << s);
        }
        dp.swap(ndp);
    }
    int x = R - 1;
    cout << ((dp[x][x / B] >> (x % B * S)) & MASK) << '\n';
    return 0;
}
```
