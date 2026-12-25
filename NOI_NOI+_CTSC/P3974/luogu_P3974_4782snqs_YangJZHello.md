# 题意
有一个 $n$ 行 $m$ 列的网格图，图上的任意位置 $(i,j)$ 有一个权值 $a_{ij}$，从左上角出发，只能往右或下走。当经过某个位置时，若该位置的权值大于零，则权值减一。问至少要走几次才可以使所有权值归零。

# 数据范围
$1\leq n,m\leq1000,0\leq a_{ij}\leq10^6$。

# 思路
由于只能往右或下走，容易想到权值不为零的位置（可重复）可以组成严格偏序集，那么总共走的次数即为该偏序集的最小链覆盖数，由 Dilworth 定理可知，所求即为偏序集的宽度（最长反链长度，如果没听说过的话可以移步[这里](https://oi-wiki.org/math/order-theory/#dilworth-%E5%AE%9A%E7%90%86%E4%B8%8E-mirsky-%E5%AE%9A%E7%90%86)）。

考虑 DP，设 $f_{i,j}$ 表示从 $(i,j)$ 到 $(1,m)$ 这个子网格上的最长反链长度。对于某个位置 $(i,j)$，由于与 $(i-1,j),(i,j+1)$ 连通，而与 $(i-1,j+1)$ 不连通，可以列出状态转移方程：
$$
f_{i,j}=\max(f_{i-1,j},f_{i,j+1},f_{i-1,j+1}+a_{ij})
$$
边界：
$$
f_{1,m}=a_{1,m}\\
f_{0,y}=f_{x,m+1}=0
$$
则答案为 $f_{n,1}$。时间复杂度为 $\mathcal O(mn)$。

# 参考代码
```cpp
#include <iostream>
#include <cstring>
#include <cmath>

#define il inline
#define st static
#define re register
#define rep(i, s, t) for(re int i=s; i<=t; ++i)
#define arep(i, s, t) for(re int i=s; i>=t; --i)

const int MAXN=1e3+3;

int n, m;
long long a[MAXN][MAXN], f_m[MAXN][MAXN];

long long f(re int x, re int y) {
    return (x<=0||y>m)?
        0:
        (f_m[x][y]?
            f_m[x][y]:
            f_m[x][y]=std::max(std::max(f(x-1, y), f(x, y+1)), f(x-1, y+1)+a[x][y])
        );
    }

il void sol() {
    std::memset(f_m, 0, sizeof(f_m));
    std::cin >> n >> m;
    rep(i, 1, n) rep(j, 1, m) std::cin >> a[i][j];
    f_m[1][m] = a[1][m];
    return std::cout << f(n, 1) << '\n', void();
}

int main() {
    std::ios::sync_with_stdio(false);
    std::cin.tie(nullptr);

    re int t; std::cin >> t;
    while(t--) sol();

    return 0;
}
```
