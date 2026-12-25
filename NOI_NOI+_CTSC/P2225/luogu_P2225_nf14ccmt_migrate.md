本题可以做到 $O(\frac{n^3}{w})$。

根据乘法的运算规则，你会发现 $\{-1,1\}$ 在乘法下构成的群与 $\{0,1\}$ 在异或下构成的群是同构的，于是转化为 01 矩阵的异或问题，即计数 $a_{i,j}\oplus a_{i-1,j}\oplus a_{i,j-1}\oplus a_{i+1,j}\oplus a_{i,j+1}=0$ 的方案数。

考虑忽略旋转与翻转的限制怎么做。我们显然可以暴力高斯消元做到 $O(n^6)$。我们发现很多的方程其实都是无效的，因为只要确定了第一行就可以递推出整个矩阵了。将每个 $a_{i,j}$ 表示为若干个 $a_{1,k}$ 异或的结果。考虑递推，我们令 $a_{1,k}$ 在 $a_{i,j}$ 中的系数为 $dp_{i,j,k}$，有转移 $dp_{i,j,k}:=dp_{i-1,j-1,k}\oplus dp_{i-1,j,k}\oplus dp_{i-1,j+1,k}\oplus dp_{i-2,j,k}$。为方便判断可以增添一个虚拟的 $n+1$ 行，当 $n+1$ 行均为 $0$ 时满足条件。`bitset` 优化做到 $O(\frac{n^3}{w})$。 

考虑使用 Burnside 引理去重，我们有 $8$ 种置换。对于每个置换限制了 $a_{1,i}=a_{x,y}$，即 $a_{1,i}\oplus a_{x,y}=0$。将 $a_{x,y}$ 展开得到 $a_{1,i}\oplus\bigoplus\limits_{j=1}^n dp_{x,y,j}a_{1,j}=0$。即对于 $j=i$ 系数是 $dp_{x,y,j}$ 取反，否则是 $dp_{x,y,j}$。

每次置换下一共有 $2n$ 个方程和 $n$ 个变量，用高斯消元计算自由元解决。时间复杂度 $O(\frac{n^3}{w})$。
::::info[代码]
```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;

using i32 = int32_t;
using i64 = int64_t;
using ui32 = uint32_t;
using ui64 = uint64_t;

namespace strdp {
    const int N = 30;
    int n, m;
    bitset<N + 5> a[N * 2 + 5];
    bitset<N + 5> dp[N + 5][N + 5];
    int gauss() {
        int rk = 0;
        for (int i = 1; i <= n; i++) {
            int t;
            for (t = rk + 1; t <= m; t++) {
                if (a[t][i]) break;
            }
            if (t > m) continue;
            swap(a[++rk], a[t]);
            for (int j = 1; j <= m; j++) {
                if (j != rk && a[j][i]) a[j] ^= a[rk];
            }
        }
        return n - rk;        
    }
    int p[N * N + 5];
    void initperm(int op) {
        for (int i = 1; i <= n; i++) {
            for (int j = 1; j <= n; j++) {
                int ni, nj;
                if (op == 1) ni = i, nj = j;
                if (op == 2) ni = j, nj = n - i + 1;
                if (op == 3) ni = n - i + 1, nj = n - j + 1;
                if (op == 4) ni = n - j + 1, nj = i;
                if (op == 5) ni = i, nj = n - j + 1;
                if (op == 6) ni = n - i + 1, nj = j;
                if (op == 7) ni = j, nj = i;
                if (op == 8) ni = n - j + 1, nj = n - i + 1;
                p[(i - 1) * n + j] = (ni - 1) * n + nj;
            }
        }
    }
    void main() { 
        cin >> n;
        for (int i = 1; i <= n; i++) dp[1][i][i] = 1;
        for (int i = 2; i <= n + 1; i++) {
            for (int j = 1; j <= n; j++) {
                dp[i][j] = dp[i - 1][j] ^ dp[i - 2][j] ^ dp[i - 1][j - 1] ^ dp[i - 1][j + 1];
            }
        }
        int res = 0;
        for (int op = 1; op <= 8; op++) {
            initperm(op);
            memset(a, 0, sizeof a);
            m = 0;
            for (int i = 1; i <= n; i++) a[++m] = dp[n + 1][i];
            for (int i = 1; i <= n; i++) {
                int x = (p[i] - 1) / n + 1;
                int y = (p[i] - 1) % n + 1;
                a[++m] = dp[x][y];
                a[m].flip(i);
            }            
            res += 1ll << gauss();
        }        
        cout << res / 8 << "\n";
    }
}

i32 main() {

    int t = 1;
    // cin >> t;

    while (t--) strdp::main();
    return 0;
}
```
::::
