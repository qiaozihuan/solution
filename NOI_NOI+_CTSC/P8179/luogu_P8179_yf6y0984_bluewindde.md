upd 2024-11-20：修复了笔误，添加了对决策点单调的证明。

---

设 $dp_{i, j}$ 表示考虑了前 $i$ 个轮胎，跑了 $j$ 圈的最小时间，$f_i(x)$ 表示第 $i$ 个轮胎跑前 $x$ 圈所用的时间之和。容易转移：

$$
dp_{i, j} =
\min
\begin{cases}
dp_{i - 1, j}, \\
dp_{i - 1, 0} + f_i(j), \\
\min\limits_{k = 1}^{j} dp_{i - 1, j - k} + f_i(k) + t. \\
\end{cases}$$

其中 $f_i(x)$ 可以 $O(1)$ 计算：

$$
\begin{align*}
f_i(x) &= \sum\limits_{j = 1}^x (a_i + b_i (j - 1)^2) \\
&= a_i \cdot x + b_i \sum\limits_{j = 1}^{x - 1} j^2 \\
\end{align*}
$$

后半段的级数用自然数平方和公式计算，于是得到时间复杂度 $O(nm^2)$ 的做法。

猜一手决策单调性，对于上述第三个转移，每次二分最优决策点 $k$，时间复杂度 $O(nm \log m)$。

继续优化，发现对于固定的 $i$，最优决策点 $k$ 关于 $j$ 单调，于是不用二分，时间复杂度 $O(nm)$，可以通过。

---

证明决策单调性。函数 $f_i$ 可以近似看作函数 $g_i = a_i \cdot x + \frac 1 6 x (x + 1) (2x + 1)$，当 $a > 0$ 时，它在正数域上单调增。显然当 $i$ 相同时 $dp_{i, j}$ 关于 $j$ 不降，因此它们之和有单调性。

证明决策点单调。$j$ 增加相当于在坐标系中将不降函数 $y = dp_{i - 1, x}$ 的图像向右平移，它与前述单调递增函数 $g_i$ 之和组成的函数的最小值点也不减。（可以画图感性理解）

---

代码

```cpp
#include <iostream>
#include <string.h>

#define int long long

using namespace std;

static inline int s2(int x) { return x * (x + 1) * (2 * x + 1) / 6; }

int n, m, t;
struct node {
    int a, b;
} a[505];

int dp[2][200005];

static inline int calc(int i, int j, int k) {
    return dp[(i - 1) & 1][j - k] + t + a[i].a * k + a[i].b * s2(k - 1);
}

static inline void solve() {
    cin >> n >> m >> t;
    for (int i = 1; i <= n; ++i)
        cin >> a[i].a >> a[i].b;
    memset(dp, 0x3f, sizeof dp);
    for (int i = 1; i <= n; ++i) {
        int ptr = 1;
        for (int j = 1; j <= m; ++j) {
            dp[i & 1][j] = min(dp[(i - 1) & 1][j], a[i].a * j + a[i].b * s2(j - 1));
            ptr = max(ptr, 1ll);
            while (ptr <= j && calc(i, j, ptr) < calc(i, j, ptr - 1))
                ++ptr;
            --ptr;
            dp[i & 1][j] = min(dp[i & 1][j], calc(i, j, ptr));
        }
    }
    cout << dp[n & 1][m] << endl;
}

signed main() {
    ios::sync_with_stdio(false);
    cin.tie(0);
    cout.tie(0);
    solve();
    cout.flush();
    return 0;
}
```
