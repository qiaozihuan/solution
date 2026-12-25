该题解使用 ChatGPT 生成，已经通过测试数据评测验证

# 题意简述

在 $a\times b$ 的方格里铺恰好 $N$ 块草皮。每块草皮的左边和下边都要紧接边界或另一块草皮，且所有右边和上边均没有草皮的方格到左下角距离相同。求合法铺法数，对 $10^9+7$ 取模。

# 思路

只要知道每列铺了多高，就能恢复整个球场。因为每块草皮下面都要有支撑，同一列的草皮从底部连续向上铺。每块草皮左边也要有支撑，所以非空列从最左边开始，且高度从左向右不增。反过来，这样的列高就足以满足相邻条件。我们把相邻等高的列视为一段。每段中只有最右列的最高格右边、上边都没有草皮，因此距离限制只需检查这些格子。行列都从 $1$ 开始编号，同一曼哈顿距离等价于行列编号的和固定，记这个和为 $d+1$。

先计算一张暂时不限制场地长宽的表。设 $F(d,m)$ 是右上角满足上述条件且恰好使用 $m$ 格的铺法数。$F(d,0)=1$，因为剩余部分为空只有一种填法。若第一段有 $k$ 列，这一段最后一列的最高格编号之和为 $d+1$，其高度便是 $d+1-k$。移去这段，剩余图形左移 $k$ 格后，每个待检查格的列号都减少了 $k$，成为参数为 $d-k$ 的子问题。反过来，子问题的任意非空图形最高为 $d-k$，低于首段，因此接回去时两段不会合并。于是对于 $m>0$，枚举 $1\le k\le d$，在 $c=k(d+1-k)\le m$ 时累加 $F(d-k,m-c)$。参数为 $0$ 时只能铺空图形。

有了这张表，场地的长宽限制只需检查整个图形的最高处与最右侧。若图形只有一段，它就是一个矩形，可以直接检查面积与长宽。否则，设首段宽为 $u$、高为 $h=d+1-u$，最右一段的高度为 $v$。最右段的最高格列号是整个图形的宽度，所以总宽为 $w=d+1-v$。于是边界要求恰好是 $h\le b$、$w\le a$，而首末两段不同则要求 $w>u$。一旦选定这些尺寸，左端整个 $u\times h$ 的矩形和右边剩余的 $(w-u)\times v$ 底边矩形都必须铺满，共占 $uh+(w-u)v$ 格。

剩下能变化的部分位于这两个矩形都没有覆盖到的右上方。把它左移 $u$ 格、下移 $v$ 格，得到参数为 $d-u-v$ 的子问题。其最大高度和宽度均至多为 $d-u-v$，所以平移回去后，最高处至多为 $d-u=h-1$，最右列至多为 $d-v=w-1$。这样首段仍是最左的最高一段，末段也仍有至少一列高恰为 $v$。如果剩余部分为空，则恰好只有这两段。由此给定 $(d,u,v)$ 后，可以直接用 $F(d-u-v,N-uh-(w-u)v)$ 计数。图形可以唯一确定 $d$ 与这两个端部尺寸，因而不会重复计数。

实现时，$d$ 只需取到 $\min(N,a+b-1)$。这是因为首段面积 $k(d+1-k)$ 至少为 $d$，而行列编号和至多为 $a+b$。同样，也只需枚举满足 $k(d+1-k)\le N$ 的 $k$。乘积关于 $k$ 和 $d+1-k$ 对称，并随较小的一端增大而增大，所以从两端向中间枚举，首次超出 $N$ 后就能停止。枚举首段宽 $u$ 和末段高 $v$ 时可以使用同一组候选，因为首段矩形面积与最下方整条横带的面积也各自不超过 $N$。代码只存正面积状态，且 $F(d,m)$ 从 $m=d$ 开始存储。首段转移时，空的右侧单独加一，非空右侧以连续数组区间累加。

# 复杂度分析

对于固定的 $d$，令 $j=\min(k,d+1-k)$，则 $k(d+1-k)\ge j(d+1)/2$，因此候选数为 $O(\min(d,N/d))$。把所有 $d$ 的候选数相加，得到 $O(N\log N)$。每个候选最多转移 $N$ 个面积，动态规划耗时 $O(N^2\log N)$。计数时枚举候选对，次数是各候选数的平方和。以 $\sqrt N$ 为界分两段求和，得到 $O(N^{3/2})$。总时间复杂度为 $O(N^2\log N)$，额外空间复杂度为 $O(N^2)$。

# 参考代码

固定最远格子的行列编号和、按首段转移的做法参考了官方题包中的 `ac2.cpp`。 [NCPC 2024 官方归档](https://nordic.icpc.io/ncpc2024/)

```cpp
#include <algorithm>
#include <iostream>
#include <vector>
using namespace std;

constexpr int MOD = 1000000007;

void add(int &x, int y) {
    x += y;
    if (x >= MOD) x -= MOD;
}

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n, a, b;
    cin >> n >> a >> b;
    if (n > a * b) {
        cout << 0 << '\n';
        return 0;
    }

    int maxD = min(n, a + b - 1);
    vector<vector<int>> cuts(maxD + 1), f(maxD + 1);
    for (int d = 1; d <= maxD; ++d) {
        for (int k = 1; k <= (d + 1) / 2; ++k) {
            int other = d + 1 - k;
            if (k * other > n) break;
            cuts[d].push_back(k);
            if (other != k) cuts[d].push_back(other);
        }

        // 正面积至少为 d，故 f[d][m-d] 对应面积 m。
        f[d].resize(n - d + 1);
        for (int k : cuts[d]) {
            int area = k * (d + 1 - k);
            add(f[d][area - d], 1);  // 右侧为空。
            if (k == d) continue;

            const auto &from = f[d - k];
            int shift = area - k;
            int limit = static_cast<int>(f[d].size()) - shift;
            for (int i = 0; i < limit; ++i) {
                add(f[d][i + shift], from[i]);
            }
        }
    }

    auto ways = [&](int d, int m) {
        if (m == 0) return 1;
        if (d == 0 || m < d) return 0;
        return f[d][m - d];
    };

    int ans = 0;
    for (int d = 1; d <= maxD; ++d) {
        for (int u : cuts[d]) {
            int h = d + 1 - u;
            if (h > b) continue;
            if (u <= a && u * h == n) add(ans, 1);

            for (int v : cuts[d]) {
                int w = d + 1 - v;
                if (w > a || w <= u) continue;

                // 固定左端等高列与底部整条横带，剩余形状向西南平移。
                int used = u * h + (w - u) * v;
                if (used <= n) add(ans, ways(d - u - v, n - used));
            }
        }
    }
    cout << ans << '\n';
    return 0;
}
```
