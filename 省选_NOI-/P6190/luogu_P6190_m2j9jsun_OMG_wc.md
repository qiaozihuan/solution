 首先用 Floyd 算法求出两两之间最短路，然后在 $m$ 条边中枚举一条边修改，得到一个矩阵 $M$ 。其中 $M_{i,j}$ 表示从 $i$ 出发到 $j$ 最多修改 $1$ 次道路费用的最短路。

重新定义矩阵乘法 $C=A\times B$ 为 $C_{i,j}=\min\limits_k\{A_{i,k}+B_{k,j}\}$，在这种定义下，$M\times M$ 就是任意点到任意点最多修改两次道路费用的最短路。那么答案显而易见，求出 $M^k$ 即可。因为该运算满足结合律，所以可以用快速幂优化。

总时间复杂度为 $O(n^3+n^2m+n^3\log k)$。

代码如下：

```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long LL;
const LL INF = 1e18;

int sz;
struct Mat {
    LL a[100][100];
    Mat operator*(const Mat &T) const {
        Mat res;
        for (int i = 0; i < sz; i++) {
            for (int j = 0; j < sz; j++) {
                res.a[i][j] = INF;
                for (int k = 0; k < sz; k++) {
                    res.a[i][j] = min(res.a[i][j], a[i][k] + T.a[k][j]);
                }
            }
        }
        return res;
    }
    Mat operator^(LL n) const {
        Mat res, x = *this;
        for (int i = 0; i < sz; i++)
            for (int j = 0; j < sz; j++) res.a[i][j] = i == j ? 0 : INF;
        while (n) {
            if (n & 1) res = res * x;
            x = x * x;
            n >>= 1;
        }
        return res;
    }
};


LL a[100][100];
struct Edge {
    int u, v, w;
} b[2505];
int main() {
    int n, m, kk;
    scanf("%d%d%d", &n, &m, &kk);
    sz = n;
    for (int i = 0; i < n; i++)
        for (int j = 0; j < n; j++)
            a[i][j] = i == j ? 0 : INF;
    for (int i = 0; i < m; i++) {
        int u, v, w;
        scanf("%d%d%d", &u, &v, &w);
        u--;
        v--;
        b[i] = {u, v, w};
        a[u][v] = w;
    }
    for (int k = 0; k < n; k++) {
        for (int i = 0; i < n; i++) {
            for (int j = 0; j < n; j++) {
                a[i][j] = min(a[i][j], a[i][k] + a[k][j]);
            }
        }
    }
    if (kk == 0) return printf("%lld\n", a[0][n - 1]), 0;
    Mat T;
    for (int i = 0; i < n; i++) {
        for (int j = 0; j < n; j++) {
            T.a[i][j] = a[i][j];  // 至多修改一条边
            for (int k = 0; k < m; k++) {
                T.a[i][j] = min(T.a[i][j], a[i][b[k].u] - b[k].w + a[b[k].v][j]);
            }
        }
    }
    T = T ^ kk;
    printf("%lld\n", T.a[0][n - 1]);
    return 0;
}
```
