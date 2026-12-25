# Re：从部分分开始的写题生活
从部分分开始慢慢推正解！

## Subtask 1

考虑 $n \le 10^5$ 的部分分。

我们设 $f_{i,0/1/2/3/4}$ 分别表示考虑到第 $i$ 列，状态分别是第 $i$ 列上面的方块缺一个，第 $i$ 列下面的方块缺一个，第 $i$ 列刚好补齐，第 $i$ 列补齐且第 $i + 1$ 列上面的方块凸出来一个，第 $i$ 列补齐且第 $i + 1$ 列下面的方块凸出来一个。这里“凸出来一个”均不考虑预先填好的方块。

当第 $i$ 列没有预先铺方块时，状态转移方程为：
$$
f_{i,0} = f_{i-1,2} + f_{i-1,4}\\
f_{i,1} = f_{i-1,2} + f_{i-1,3}\\
f_{i,2} = f_{i-1,0} + f_{i-1,1} + f_{i-1,2} + f_{i-1,3} + f_{i-1,4}\\
f_{i,3} = f_{i-1,2}\\
f_{i,4} = f_{i-1,2}
$$
当第 $i$ 列上面的方块被预先铺好，但下面的方块没有被预先铺好时，状态转移方程为：
$$
f_{i,0} = f_{i-1,2}\\
f_{i,2} = f_{i-1,2} + f_{i-1,3}
$$
当第 $i$ 列下面的方块被预先铺好，但上面的方块没有被预先铺好时，状态转移方程为：
$$
f_{i,1} = f_{i-1,2}\\
f_{i,2} = f_{i-1,2} + f_{i-1,4}
$$
当第 $i$ 列上面下面的方块都被预先铺好时，状态转移方程为：
$$
f_{i,2} = f_{i-1,2}
$$

时间复杂度 $O(n + m)$。
::::success[这一部分的代码]
```cpp
#include<bits/stdc++.h>
#define int long long
#define void inline void
using namespace std;
const int maxn = 1e+5 + 5, mod = 1e+9 + 7;
int n, m;
int f[maxn][5];//上凹，下凹，平，上凸，下凸
bool a[maxn][2];
signed main() {
    ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
    cin >> n >> m;
    for (int i = 1; i <= m; i++) {
        int x, y;
        cin >> x >> y;
        a[y][x - 1] = 1;
    }
    f[0][2] = 1;
    for (int i = 1; i <= n; i++) {
        if (a[i][0] == 0 && a[i][1] == 0) {
            f[i][0] = (f[i - 1][2] + f[i - 1][4]) % mod;
            f[i][1] = (f[i - 1][2] + f[i - 1][3]) % mod;
            f[i][2] = (f[i - 1][0] + f[i - 1][1] + f[i - 1][2] + f[i - 1][3] + f[i - 1][4]) % mod;
            f[i][3] = f[i - 1][2];
            f[i][4] = f[i - 1][2];
        } else if (a[i][0] == 0) {
            f[i][0] = f[i - 1][2];
            f[i][2] = (f[i - 1][2] + f[i - 1][3]) % mod;
        } else if (a[i][1] == 0) {
            f[i][1] = f[i - 1][2];
            f[i][2] = (f[i - 1][2] + f[i - 1][4]) % mod;
        } else {
            f[i][2] = f[i - 1][2];
        }
    }
    cout << f[n][2];
    return 0;
}
```

::::
## Subtask 2
我们考虑 $m = 0$ 的部分分。可以发现上面的 dp 柿子可以使用矩阵快速幂优化。

转移矩阵为：
$$
A = 
\begin{bmatrix}
0 & 0 & 1 & 0 & 1 \\
0 & 0 & 1 & 1 & 0 \\
1 & 1 & 1 & 1 & 1 \\
0 & 0 & 1 & 0 & 0 \\
0 & 0 & 1 & 0 & 0
\end{bmatrix}
$$

令初始矩阵：
$$
B = \begin{bmatrix}
f_{0,0} \\
f_{0,1} \\
f_{0,2} \\
f_{0,3} \\
f_{0,4}
\end{bmatrix}
$$
又有：
$$
A \times \begin{bmatrix}
f_{i - 1,0} \\
f_{i - 1,1} \\
f_{i - 1,2} \\
f_{i - 1,3} \\
f_{i - 1,4}
\end{bmatrix} = \begin{bmatrix}
f_{i,0} \\
f_{i,1} \\
f_{i,2} \\
f_{i,3} \\
f_{i,4}
\end{bmatrix}
$$

因此做 $A^n \times B$ 即可。

时间复杂度 $O(\log n + m)$。
::::success[这一部分的代码]
```cpp
#include<bits/stdc++.h>
#define int long long
#define void inline void
using namespace std;
const int maxn = 1e+5 + 5, mod = 1e+9 + 7;
int n, m;
int f[maxn][5];//上凹，下凹，平，上凸，下凸
bool a[maxn][2];
struct V {
    int a[5][5];
    V () {
        memset(a, 0, sizeof(a));
    }
    void reset() {
        for (int i = 0; i <= 4; i++) {
            a[i][i] = 1;
        }
    }
    void print() {
        for (int i = 0; i <= 4; i++) {
            for (int j = 0; j <= 4; j++) {
                cout << a[i][j] << ' ';
            }
            cout << '\n';
        }
    }
} A, B;
inline V operator * (V x, V y) {
    V res;
    for (int i = 0; i <= 4; i++) {
        for (int k = 0; k <= 4; k++) {
            for (int j = 0; j <= 4; j++) {
                res.a[i][j] = (res.a[i][j] + x.a[i][k] * y.a[k][j] % mod) % mod;
            }
        }
    }
    return res;
}
inline V qpow(V x, int y) {
    V res;
    res.reset();
    while (y) {
        if (y & 1) res = res * x;
        x = x * x;
        y >>= 1;
    }
    return res;
}
signed main() {
    ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
    cin >> n >> m;
    for (int i = 1; i <= m; i++) {
        int x, y;
        cin >> x >> y;
        a[y][x - 1] = 1;
    }
    f[0][2] = 1;
    if (m == 0) {
        A.a[0][2] = A.a[0][4] = 1;
        A.a[1][2] = A.a[1][3] = 1;
        A.a[2][0] = A.a[2][1] = A.a[2][2] = A.a[2][3] = A.a[2][4] = 1;
        A.a[3][2] = 1;
        A.a[4][2] = 1;
        B.a[2][0] = 1;
        A = qpow(A, n);
        A = A * B;
        cout << A.a[2][0] << '\n';
        return 0;
    }
    // A.print();
    for (int i = 1; i <= n; i++) {
        if (a[i][0] == 0 && a[i][1] == 0) {
            f[i][0] = (f[i - 1][2] + f[i - 1][4]) % mod;
            f[i][1] = (f[i - 1][2] + f[i - 1][3]) % mod;
            f[i][2] = (f[i - 1][0] + f[i - 1][1] + f[i - 1][2] + f[i - 1][3] + f[i - 1][4]) % mod;
            f[i][3] = f[i - 1][2];
            f[i][4] = f[i - 1][2];
        } else if (a[i][0] == 0) {
            f[i][0] = f[i - 1][2];
            f[i][2] = (f[i - 1][2] + f[i - 1][3]) % mod;
        } else if (a[i][1] == 0) {
            f[i][1] = f[i - 1][2];
            f[i][2] = (f[i - 1][2] + f[i - 1][4]) % mod;
        } else {
            f[i][2] = f[i - 1][2];
        }
    }
    cout << f[n][2];
    return 0;
}
```

::::
## 两份代码拼一起
考虑正解。

让我们把两个 Subtask 有机结合起来！

我们定义被预先填好了的列为关键列，则关键列的数量不超过 $m$。

所以，在关键列与关键列之间的列的转移我们可以使用第二个 Subtask 的矩阵快速幂，关键列的转移我们直接使用第一个 Subtask 中的暴力转移。

时间复杂度 $O(\log n + m \log m)$。多带个 $\log$ 是因为预先填好的方块（即关键列）需要排序。

::::success[CODE]
```cpp
#include<bits/stdc++.h>
#include<bits/extc++.h>
#define int long long
#define void inline void
using namespace std;
using namespace __gnu_pbds;
const int maxn = 1e+5 + 5, mod = 1e+9 + 7;
int n, m, atot;
int f[maxn][5];//上凹，下凹，平，上凸，下凸
int a[maxn];
gp_hash_table<int, bool> vis1, vis2;
struct V {
    int a[5][5];
    V () {
        memset(a, 0, sizeof(a));
    }
    void reset() {
        for (int i = 0; i <= 4; i++) {
            a[i][i] = 1;
        }
    }
} A, B, C;
inline V operator * (V x, V y) {
    V res;
    for (int i = 0; i <= 4; i++) {
        for (int k = 0; k <= 4; k++) {
            for (int j = 0; j <= 4; j++) {
                res.a[i][j] = (res.a[i][j] + x.a[i][k] * y.a[k][j] % mod) % mod;
            }
        }
    }
    return res;
}
inline V qpow(V x, int y) {
    V res;
    res.reset();
    while (y) {
        if (y & 1) res = res * x;
        x = x * x;
        y >>= 1;
    }
    return res;
}
signed main() {
    ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
    cin >> n >> m;
    for (int i = 1; i <= m; i++) {
        int x, y;
        cin >> x >> y;
        a[++atot] = y;
        if (x == 1) vis1[y] = 1;
        if (x == 2) vis2[y] = 1;
    }
    sort(a + 1, a + atot + 1);
    atot = unique(a + 1, a + atot + 1) - a - 1;
    A.a[0][2] = A.a[0][4] = 1;
    A.a[1][2] = A.a[1][3] = 1;
    A.a[2][0] = A.a[2][1] = A.a[2][2] = A.a[2][3] = A.a[2][4] = 1;
    A.a[3][2] = 1;
    A.a[4][2] = 1;
    B.a[2][0] = 1;
    for (int i = 1; i <= atot; i++) {
        C = qpow(A, a[i] - a[i - 1] - 1) * B;
        for (int j = 0; j <= 4; j++) f[i - 1][j] = C.a[j][0];
        if (vis1[a[i]] == 0) {
            f[i][0] = f[i - 1][2];
            f[i][2] = (f[i - 1][2] + f[i - 1][3]) % mod;
        } else if (vis2[a[i]] == 0) {
            f[i][1] = f[i - 1][2];
            f[i][2] = (f[i - 1][2] + f[i - 1][4]) % mod;
        } else f[i][2] = f[i - 1][2];
        for (int j = 0; j <= 4; j++) B.a[j][0] = f[i][j];
    }
    C = qpow(A, n - a[atot]) * B;
    cout << C.a[2][0];   
    return 0;
}
```

::::
