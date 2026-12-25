## P6841 题解
[原题链接](https://www.luogu.com.cn/problem/P6841)。给出 26 个小写字母两两之间的权值（$1\le w\le 5$），并定义一个字符串的权值为所有相邻两个字符之间的权值和（单个字符为 0），求所有权值小于 $n$ 的非空字符串的个数（$n\le10^9$）。答案对 $10^9+7$ 取模。
### 思路
权值上界很大，但是边权和字符种数很小，直接考虑矩阵优化 dp。

定义 $dp_{i,j}$ 表示值为 $i$ 且以第 $j$ 个单词结尾的数量，则有转移方程：
$$dp_{i,j}=\sum_{k=1}^{26}dp_{i-e_{j,k},k}$$
用矩阵乘法优化（以下所有转移矩阵都略去 $j$）：
$$\begin{bmatrix}
b_1&b_2&b_3&b_4&b_5\\
1&0&0&0&0\\
0&1&0&0&0\\
0&0&1&0&0\\
0&0&0&1&0
\end{bmatrix}\times
\begin{bmatrix}
dp_{i-1}\\dp_{i-2}\\dp_{i-3}\\dp_{i-4}\\dp_{i-5}
\end{bmatrix}=
\begin{bmatrix}
dp_i\\dp_{i-1}\\dp_{i-2}\\dp_{i-3}\\dp_{i-4}
\end{bmatrix}$$
其中 $b_i=[e==i]$，即边权权值对应的 $b_i$ 值为 $1$，其余为 $0$。

但是我们要求的是 $dp$ 中所有元素的和 $sum$，将其加入矩阵：
$$\begin{bmatrix}
1&1&0&0&0&0\\
0&b_1&b_2&b_3&b_4&b_5\\
0&1&0&0&0&0\\
0&0&1&0&0&0\\
0&0&0&1&0&0\\
0&0&0&0&1&0
\end{bmatrix}\times
\begin{bmatrix}
sum_{i-1}\\dp_i\\dp_{i-1}\\dp_{i-2}\\dp_{i-3}\\dp_{i-4}
\end{bmatrix}=
\begin{bmatrix}
sum_i\\dp_{i+1}\\dp_i\\dp_{i-1}\\dp_{i-2}\\dp_{i-3}
\end{bmatrix}$$
$i=-1$ 时，有初始矩阵【$dp_{i+1}$ 为 $1$ 其余都为 $0$】。

时间复杂度 $O(m^3\log n)$，其中 $m$ 为转移矩阵大小 $5\times26+1=131$，完全能过。

### 代码
封装一下更好看~（码风略抽象勿喷）
```cpp
#include<bits/stdc++.h>
using namespace std;
constexpr int M = 5 * 26 + 1, mod = 1e9 + 7;
void smod(int &x) {while(x >= mod) x -= mod;} // 小常数取模~
class matrix {
    int n = 0, m = 0;
    int a[M][M] = {};
    public:
    matrix(const int n = 0, const int m = 0): n(n), m(m) {}
    int* operator[](const int i) {return a[i];}
    const int* operator[](const int i) const {return a[i];}
    matrix operator*(const matrix o) const {
        matrix res(n, o.m);
        for(int i = 0; i < n; ++i) for(int k = 0; k < m; ++k)
            for(int j = 0; j < o.m; ++j)
                smod(res[i][j] += 1LL * a[i][k] * o[k][j] % mod);
        return res;
    }
};
int g[26][26];
matrix it(M, 1), b(M, M);
matrix pow(int e) {
    matrix res(M, M);
    for(int i = 0; i < M; ++i) res[i][i] = 1;
    while(e) {
        if(e & 1) res = res * b;
        b = b * b;
        e >>= 1;
    }
    return res;
}
int main() {
    ios::sync_with_stdio(false), cin.tie(nullptr), cout.tie(nullptr);
    int n, t; cin >>n >>t;
    while(t--) {
        char u, v; int w; cin >>u >>v >>w;
        u -= 'a', v -= 'a', g[(int)u][(int)v] = g[(int)v][(int)u] = --w; // 边权减一方便放到转移矩阵上
    }
    // sum_i 与 sum_{i-1} 的关系
    b[0][0] = 1;
    // sum_i 与 dp_{i-1} 的关系
    for(int i = 1; i < M; i += 5) b[0][i] = 1;
    // dp_i 与 dp_{i-1} 的关系
    for(int i = 1; i < M; i += 5) b[i + 1][i] =
        b[i + 2][i + 1] = b[i + 3][i + 2] = b[i + 4][i + 3] = 1;
    // 各条边对应的关系
    for(int i = 1, x = 0; i < M; i += 5, ++x)
        for(int j = 1, y = 0; j < M; j += 5, ++y)
            b[i][j + g[x][y]] = b[j][i + g[y][x]] = 1;
    for(int i = 1; i < M; i += 5) it[i][0] = 1;
    cout <<(pow(n + 1) * it)[0][0] <<'\n';
    return 0;
}
```
