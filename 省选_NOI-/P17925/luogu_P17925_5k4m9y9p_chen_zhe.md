该题解使用 ChatGPT 生成，已经通过测试数据评测验证

# 题意简述

在 $n\times m$ 的网格中分配三种语言。每种语言占据的格子都要非空且四连通。标记为 `1` 的格子只能有一种语言，标记为 `2` 的格子要有两种或三种语言。输出任意合法分配，或报告无解。

# 思路

只有一行或一列时，从一端往另一端扫描。每种语言的区域只能是一段非空区间，因此每种语言只会开始一次。第一格至少需要一个区间开始。此后每次从 `1` 进入 `2`，都得开启至少一个新区间，因为前一格只有一种语言。如果第一格就是 `2`，它还要多开启至少一个区间。这样每一段连续的 `2` 都额外占用至少一个起点，而三种语言一共只有三个起点，所以至多有两段 `2`。

这个限制也足以构造答案。有一段 `2` 时，让 A 贯穿整条线，B、C 都占这段。有两段时，A 仍贯穿整条线，B、C 各占其中一段。完全没有 `2` 时，只剩下把整条线切成三个非空区间的要求，所以长度至少为 $3$ 才有解。

两边长度都至少为 $2$ 时，可以把 `2` 留到最后处理。先把每格分给恰好一种语言，并让每格都至少有一个异色邻居。构造完这张基础图后，对每个 `2` 选择一个异色邻居，将它在基础图中的语言添到当前格。新增的每格都和该语言原来的连通块直接相邻，所以无论同时添加多少格，三种语言仍然各自连通。

为构造基础图，先转置到 $n\le m$，把最后一行留给 A。将上方矩形从外向内逐圈染色。当前一圈的顶行除最右格外涂 B，右上角和其余边界涂 C。下一圈交换 B 和 C，继续同样操作。剩下的矩形始终比高多至少一列，因而只剩一行时也能把最右格与其余部分染成两种颜色。

每一圈里，两种颜色分别连成一段。外圈顶行的同色段最右格正下方是内圈的右上角，外圈左侧也贴着内圈第一行的左端。交换颜色恰好使这两对相邻格各自同色，两种语言就都能连到下一圈。这样 B、C 各自连通。A 独占最后一行，因此也连通。

还需要确认每格都有异色邻居。顶行的同色段两端能接触本圈的另一种颜色，中间的格子向下接触内圈的顶行。如果当前只有两行，中间格子向下接触本圈底边。只剩一行时，顶行的同色段可以向上找外圈的顶行，或者在最外圈仅有一行时向下找 A。对同一圈的另一种颜色，右上角与顶行同色段相邻，底边接着外一圈异色的底边或 A。右边其余格向内可碰到内圈右边。左边第一个格向上碰到顶行，余下各格向内碰到内圈左边。最后，A 的每格向上都有 B 或 C。基础图满足要求，逐格给 `2` 补语言即可。

构造思路参考 Nils Gustafsson 的 NCPC 2020 官方解析。[官方归档](https://nordic.icpc.io/ncpc2020/)

# 复杂度分析

每个格子只参加一次基础染色和常数次邻接检查。时间复杂度为 $O(nm)$，空间复杂度为 $O(nm)$。

# 参考代码

```cpp
#include <bits/stdc++.h>
using namespace std;

// 一维情形中，每种语言占据一个区间。
bool solveLine(const string& a, vector<int>& mask) {
    int n = a.size();
    int blocks = 0;
    for (int i = 0; i < n; ++i) {
        if (a[i] == '2' && (i == 0 || a[i - 1] == '1')) ++blocks;
    }
    if (blocks > 2 || (blocks == 0 && n < 3)) return false;
    fill(mask.begin(), mask.end(), 1);
    if (blocks == 0) {
        mask[n - 2] = 2;
        mask[n - 1] = 4;
    } else {
        int id = 0;
        for (int i = 0; i < n; ++i) {
            if (a[i] == '1') continue;
            if (i == 0 || a[i - 1] == '1') ++id;
            mask[i] |= (blocks == 1 ? 6 : 1 << id);
        }
    }
    return true;
}

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n, m;
    cin >> n >> m;
    vector<string> a(n);
    for (string& row : a) cin >> row;

    bool transposed = n > m;
    if (transposed) {
        vector<string> t(m, string(n, '1'));
        for (int i = 0; i < n; ++i) {
            for (int j = 0; j < m; ++j) t[j][i] = a[i][j];
        }
        a.swap(t);
        swap(n, m);
    }

    vector<vector<int>> mask(n, vector<int>(m));
    if (n == 1) {
        if (!solveLine(a[0], mask[0])) {
            cout << "impossible\n";
            return 0;
        }
    } else {
        vector<vector<int>> base(n, vector<int>(m, 0));
        // A 占最底行，上方由 B、C 交替向内包边。
        int top = 0, bottom = n - 2, left = 0, right = m - 1;
        int rowColor = 1, borderColor = 2;
        while (top <= bottom) {
            for (int j = left; j < right; ++j) base[top][j] = rowColor;
            base[top][right] = borderColor;
            if (top < bottom) {
                for (int j = left; j <= right; ++j) base[bottom][j] = borderColor;
                for (int i = top + 1; i < bottom; ++i) {
                    base[i][left] = base[i][right] = borderColor;
                }
            }
            ++top;
            --bottom;
            ++left;
            --right;
            swap(rowColor, borderColor);
        }

        const int dr[] = {-1, 0, 1, 0};
        const int dc[] = {0, 1, 0, -1};
        for (int i = 0; i < n; ++i) {
            for (int j = 0; j < m; ++j) {
                mask[i][j] = 1 << base[i][j];
                if (a[i][j] == '1') continue;
                for (int d = 0; d < 4; ++d) {
                    int r = i + dr[d], c = j + dc[d];
                    if (r < 0 || r >= n || c < 0 || c >= m) continue;
                    if (base[r][c] == base[i][j]) continue;
                    mask[i][j] |= 1 << base[r][c];
                    break;
                }
            }
        }
    }

    int rows = transposed ? m : n;
    int cols = transposed ? n : m;
    for (int id = 0; id < 3; ++id) {
        for (int i = 0; i < rows; ++i) {
            for (int j = 0; j < cols; ++j) {
                int cell = transposed ? mask[j][i] : mask[i][j];
                cout << ((cell & (1 << id)) ? char('A' + id) : '.');
            }
            cout << '\n';
        }
    }
}
```
