# 思路解析
当天城市 $x$ 的魔法值由 $1$ 天前某些城市的魔法值异或得到，$1$ 天前城市 $x$ 的魔法值由 $2$ 天前的某些城市的魔法值异或得到。由此，可以合并得到当天城市 $x$ 的魔法值由 $2$ 天前哪些城市异或得到，单次合并时间复杂度 $O(n^2)$。应用倍增思想，可以推出每个城市当天魔法值与 $1,2,4,8,16,...$ 等 $2^i$ 天前所有城市魔法值的关系。

使用 $01$ 矩阵维护上述信息。令 $f[k][i][j]$ 为 $0/1$ 代表当天城市 $i$ 的魔法值 需要/不需要 异或上 $2^k$ 天前的城市 $j$ 的魔法值。这一步可以用类似矩阵快速幂的方式完成。

单倍矩阵倍增递推 $O(n^3)$，总共进行 $O(\log a)$ 次，若对每组询问分别跑一遍矩阵倍增，则总时间复杂度为 $O(qn^3 \log a)$。显然不能通过此题。

人类的智慧：注意到只需要 $1$ 号城市的魔法值，因此可以预处理出每个相隔 $2^i$ 天的矩阵，对每组询问的天数进行二进制拆分（再次倍增），只依次合并 $1$ 号城市在 $f$ 矩阵中的对应的那一行即可。

时间复杂度 $O(n^3 \log a + qn^2 \log a)$。

# 代码实现

```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;
const int N = 1e2 + 10, lgN = 35;
int n, m, q, f[N], a[N];
namespace fast_read_write {
inline int read() {
    int x = 0, f = 1;
    char ch = getchar();
    while (ch < '0' || ch > '9') {  //! isdigit(ch)
        if (ch == '-')
            f = -1;
        ch = getchar();
    }
    while (ch >= '0' && ch <= '9')  // isdigit(ch)
        x = (x << 3) + (x << 1) + (ch ^ 48), ch = getchar();
    return x * f;
}
inline void write(int x) {
    if (x < 0)
        putchar('-'), x = -x;
    if (x > 9)
        write(x / 10);
    putchar(x % 10 + '0');
    return;
}
}  // namespace fast_read_write
using namespace fast_read_write;
namespace MATRIX {
struct Matrix {
    int NN, MM, arr[N][N];
    Matrix() {
        NN = MM = 0;
        memset(arr, 0, sizeof(arr));
    }
    inline void build() {
        for (int i = 1; i <= NN; i++) {
            arr[i][i] = 1;
        }
    }
    Matrix operator*(const Matrix& brr) {
        Matrix crr;
        crr.NN = NN, crr.MM = brr.MM;
        for (int i = 1; i <= NN; i++) {
            for (int j = 1; j <= brr.MM; j++) {
                crr.arr[i][j] = 0;
                for (int k = 1; k <= MM; k++) {
                    crr.arr[i][j] ^= (arr[i][k] * brr.arr[k][j]);
                }
            }
        }
        return crr;
    }
};
}  // namespace MATRIX
using namespace MATRIX;
Matrix lg[lgN];
inline void input() {
    cin >> n >> m >> q;
    for (int i = 1; i <= n; i++) {
        cin >> f[i];
    }
    for (int i = 1; i <= m; i++) {
        int u, v;
        cin >> u >> v;
        lg[0].arr[u][v] = lg[0].arr[v][u] = 1;
    }
    return;
}
// 预处理矩阵的2^i次幂
inline void init() {
    lg[0].NN = lg[0].MM = n;
    for (int i = 1; i < 32; i++) {
        lg[i] = lg[i - 1] * lg[i - 1];
    }
    return;
}
inline void solve() {
    for (int i = 1; i <= q; i++) {
        Matrix ans;
        ans.NN = 1, ans.MM = n;
        cin >> a[i];
        for (int j = 1; j <= n; j++) {
            ans.arr[1][j] = f[j];
        }
        for (int j = 0; j < 32; j++) {
            if ((a[i] >> j) & 1) {
                ans = ans * lg[j];
            }
        }
        cout << ans.arr[1][1] << '\n';
    }
    return;
}
signed main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    cout.tie(nullptr);
    input();
    init();
    solve();
    return 0;
}
```
