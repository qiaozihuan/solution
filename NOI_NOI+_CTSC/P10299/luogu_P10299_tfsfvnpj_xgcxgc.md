首先令每个元素减去整体平均值，则变为求连通块总和为 $0$ 最大数量。

考虑只有在某一列出现拐点时的状态有用，因此对于每一列总共可以分类成 $4$ 种状态。

- $\text{oo}$：这一列两行处在同一个连通块，且该连通块还有可能继续延申；
- $\text{xo}$：这一列第二行所处的连通块结束，第一行所处的连通块还有可能继续延申；
- $\text{ox}$：这一列第一行所处的连通块结束，第二行所处的连通块还有可能继续延申；
- $\text{xx}$：这一列两行涉及到的连通块同时结束；

不妨设 $f_{\text{oo}/\text{xo}/\text{ox}/\text{xx}}[i]$ 分别表示这四种状态在第 $i$ 列时所能划分的最大连通块数。

设 $S_{o,i}$ 表示每行前缀和，令：
$$
s_{o,i} \;\; \gets \;\;
\begin{cases} 
    S_{0,i}, & o = 0 \\[1mm]
    -\,S_{1,i}, & o = 1
\end{cases} 
\quad \text{for } 1 \le i \le n
$$
则我们讨论 $4 \times 4$ 种转移组合有如下转移式：
$$
\begin{aligned}
f_{\text{oo}}[i] 
    &\;\gets\; 
    \max_{1 \le j \le i-1} 
    \Big\{ 
        f_{\text{ox}}[j],\; f_{\text{xo}}[j],\; f_{\text{xx}}[j] 
    \Big\} \\[1mm]

f_{\text{xo}}[i] 
    &\;\gets\; 
    \max \Bigg\{ 
        \max_{\substack{1 \le j \le i-1 \\[1mm] s_{0, i} = s_{0, j}}} 
            \Big\{ f_{\text{oo}}[j],\; f_{\text{xo}}[j],\; f_{\text{xx}}[j] \Big\},\;
        \max_{\substack{1 \le j \le i-1\\[1mm] s_{0, i} = s_{1, j}}} 
            \Big\{ f_{\text{ox}}[j],\; f_{\text{oo}}[j] \Big\}
    \Bigg\} + 1 \\[1mm]

f_{\text{ox}}[i] 
    &\;\gets\; 
    \max \Bigg\{ 
        \max_{\substack{1 \le j \le i-1\\[1mm] s_{1, i} = s_{1, j}}} 
            \Big\{ f_{\text{oo}}[j],\; f_{\text{ox}}[j],\; f_{\text{xx}}[j] \Big\},\;
        \max_{\substack{1 \le j \le i-1\\[1mm] s_{1, i} = s_{0, j}}} 
            \Big\{ f_{\text{xo}}[j],\; f_{\text{oo}}[j] \Big\}
    \Bigg\} + 1 \\[1mm]

f_{\text{xx}}[i] 
    &\;\gets\; 
    \begin{cases} 
        \max \Big\{ f_{\text{xo}}[i],\; f_{\text{ox}}[i],\; f_{\text{oo}}[i] \Big\} + 1, & 
            \text{if } s_{0, i} = s_{1, j} \\[1mm]
        0, & \text{otherwise}
    \end{cases}
\end{aligned}
$$
那么即可在 $O(n \log n)$ 的时间复杂度内解决本题。
```cpp
#include <bits/stdc++.h>

using LL = long long;

int main() {
    std::ios::sync_with_stdio(false);
    std::cin.tie(nullptr);
    std::cout.tie(nullptr);
    int n; std::cin >> n;
    std::vector<std::vector<LL>> a(2, std::vector<LL>(n));
    LL sum = 0;
    for (int i = 0; i < 2; ++i) {
        for (int j = 0; j < n; ++j) {
            std::cin >> a[i][j];
            sum += a[i][j];
        }
    }
    for (int i = 0; i < n; ++i) {
        a[0][i] = 2LL * n * a[0][i] - sum;
        a[1][i] = sum - 2LL * n * a[1][i];
        if (i) {
            a[0][i] += a[0][i - 1];
            a[1][i] += a[1][i - 1];
        }
    }
    std::map<LL, int> g[2];
    g[0][0] = g[1][0] = 1;
    int ans = 0;
    for (int i = 0; i < n; ++i) {
        int oo = ans;
        int xo = g[0][a[0][i]];
        int ox = g[1][a[1][i]];
        int mx = std::max({oo, xo, ox});
        int xx = a[0][i] == a[1][i] ? mx + 1 : 0;
        ans = std::max(mx, xx);
        g[0][a[0][i]] = std::max(g[0][a[0][i]], std::max({oo, xo, xx}) + 1);
        g[0][a[1][i]] = std::max(g[0][a[1][i]], std::max(ox, oo) + 1);
        g[1][a[1][i]] = std::max(g[1][a[1][i]], std::max({oo, ox, xx}) + 1);
        g[1][a[0][i]] = std::max(g[1][a[0][i]], std::max(xo, oo) + 1);
    }
    std::cout << ans << '\n';
    return 0;
}
```
