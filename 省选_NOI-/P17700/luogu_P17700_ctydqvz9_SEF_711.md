### 题意

要给一个 $n$ 行 $m$ 列的网格染色，要求染色路径连续且能遍历所有网格，且不经过已染色的网格。问有多少种方案。

### 思路

首先，我们先看向数据范围，$n, m \le 10^6, T \le 10^5$，我们会发现连 `dp` 都不一定能在规定时间通过，所以考虑推公式。

我们观察染色过程可知，染色操作只能将一块矩形区域不断地向外扩大。
证明也很好证，反证法：如果中间出现断层或非矩形扩展，最后会遇到类似“贪吃蛇咬到自己尾巴”的死局，不符合。
那么染完一个矩阵以后，最后一个点一定在四个角上。

那我们就可以将最开始 $1 \times 1$ 的矩形不断染色扩充为 $n \times m$ 的矩形。
那我们扩展的步数就是向下扩展的 $(n - 1)$ 行加上向右扩展的 $(m - 1)$ 列等于 $(n + m - 2)$ 次。
而我们要在这 $(n + m - 2)$ 步选择 $(n - 1)$ 步作为行拓展，那么方案数为 $C_{n + m - 2}^{n - 1}$。
由于答案在四个角上，所以要乘 $4$。

**注意**：要特判掉 $n = 1$ 或 $m = 1$ 的情况，因为当只有一行或一列时，矩阵会退化成线段，所以只有 $2$ 种方案。

### 代码

```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;

constexpr int kN = 2e6 + 5, Mod = 1e9 + 7;

int n, m;
int fac1[kN], fac2[kN];

int quickly_pow(int a, int b) {
    int res = 1;
    while (b > 0) {
        if (b % 2 == 1) res = res * a % Mod;
        a = a * a % Mod, b /= 2;
    }
    return res;
}

void init() {
    fac1[0] = fac2[0] = 1;
    for (int i = 1; i < kN; i++) fac1[i] = fac1[i - 1] * i % Mod;

    fac2[kN - 1] = quickly_pow(fac1[kN - 1], Mod - 2);
    for (int i = kN - 2; i >= 0; i--) fac2[i] = fac2[i + 1] * (i + 1) % Mod;
}

int calc(int x, int y) {
    return fac1[x] * fac2[y] % Mod * fac2[x - y] % Mod;
}

void solve() {
    cin >> n >> m;
    cout << (n == 1 || m == 1 ? 2 : 4 * calc(n + m - 2, n - 1) % Mod) << "\n";
}

signed main() {
    ios::sync_with_stdio(0);
    cin.tie(0), cout.tie(0);

    init();

    int T;
    cin >> T;
    while (T--) solve();

    return 0;
}
```
