## 前言
~~dp 难的永远不是代码而是思路~~。
## 题解
做这种计数类的 dp 题我们一定要想好如何刻画问题，如何**不重不漏的计数**是难点。本题就具有这样的特点，因为两个相同的元素就可以忽视中间所有元素，所以我最开始想的是类似于每次中间随便选，然后每次确定一个最外区间的方式进行 dp 转移，但是却可能出现**区间套区间**，**区间与区间相交**的情况。

这便是题眼，细想一下，区间重叠的话我们选**最外层**的区间肯定最优，相交的情况是不合法的。可能直接推出如何计数很困难，那么我们可以先做**弱化版本**：如何判断一个序列是合法的。根据我们刚才得出的性质，即 $\exists j \in [1, i - 1]$, $f_{j - 1} = 1，a_j = a_i$。

根据这个判定，我们可以进一步思考如何将判定放进状态中，帮我判断当前序列状态，于是我们可以设 $f_{i, j, {0/1}}$ 表示当前填了 $i$ 个数，有 $j$ 种元素满足**以它前面一位结尾的序列**是合法的，当前序列是不合法或者合法的。

我们可以考虑下面一个数填哪一种，于是转移就顺理成章：
$$
f_{i, j, 0} \times j \rightarrow f_{i + 1, j, 1}
$$
$$
f_{i, j, 0} \times (m - j) \rightarrow f_{i + 1, j, 0}
$$
$$
f_{i, j, 1} \times j \rightarrow f_{i + 1, j, 1}
$$
$$
f_{i, j, 1} \times (m - j) \rightarrow f_{i + 1, j + 1, 0}
$$

## 时间复杂度
$O(n ^ 2)$
## Code
```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;
const int N = 3010, P = 1e9 + 7;
int n, m, f[N][N][2];
int ans;

signed main()
{
    ios::sync_with_stdio(0);
    cin.tie(0), cout.tie(0);
    cin >> n >> m;
    f[0][0][1] = 1;
    for (int i = 0; i < n; i ++ )
        for (int j = 0; j <= i; j ++ )
        {
            int v0 = f[i][j][0], v1 = f[i][j][1];
            f[i + 1][j][1] = (f[i + 1][j][1] + v0 * j % P) % P;
            f[i + 1][j][0] = (f[i + 1][j][0] + v0 * (m - j) % P) % P;
            f[i + 1][j][1] = (f[i + 1][j][1] + v1 * j % P) % P;
            f[i + 1][j + 1][0] = (f[i + 1][j + 1][0] + v1 * (m - j) % P) % P;
        }
    for (int i = 0; i <= n; i ++ ) ans = (ans + f[n][i][1]) % P;
    cout << ans;
    return 0;
}

```
