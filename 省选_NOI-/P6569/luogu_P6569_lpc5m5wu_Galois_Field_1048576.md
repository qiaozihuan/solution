建立邻接矩阵 $\boldsymbol A \in \mathbb F_2^{n \times n}$。不难发现每一次操作相当于一次矩阵乘法，这样可以直接计算 $\boldsymbol A^{a} \boldsymbol f_0$。但这样会 TLE，注意到基域是 $\mathbb F_2$，考虑如下方法：
$$
\begin{aligned}
(\boldsymbol A \boldsymbol B)_{ij} &= \bigoplus_k a_{ik} \wedge b_{kj} \\
&= \bigoplus_k a_{ik} \wedge b^\top_{jk} \\
&= \bigoplus_k (a_i \wedge b^\top_j)_k,
\end{aligned}
$$
（$\land$ 表示 `bool` 值上的与，$\oplus$ 表示 `bool` 值上的异或。）使用 bitset 存储，可以 $O\left(\dfrac n \omega\right)$ 算出矩阵的某一项，这样算整个矩阵乘法就是 $O\left(\dfrac{n^3}{\omega}\right)$。所以回答 $q$ 次询问的复杂度为 $O\left(\dfrac{n^3 q \max a} \omega\right)$，大概在 $5 \times 10^7$ 量级。

```cpp
#include <bits/stdc++.h>
using namespace std;

using Mat = vector<bitset<128>>;
using Vec = bitset<128>;

Mat T(Mat A) {
    Mat B(128);
    for (int i = 0; i < 128; ++ i)
        for (int j = 0; j < 128; ++ j)
            B[j][i] = A[i][j];
    return B;
}

Mat Mul(Mat A, Mat B) {
    B = T(B);
    Mat C(128);
    for (int i = 0; i < 128; ++ i)
        for (int j = 0; j < 128; ++ j)
            C[i][j] = (A[i] & B[j]).count() % 2;
    return C;
}

vector<unsigned> MMul(Mat A, vector<unsigned> x) {
    vector<unsigned> ret(128);
    for (int i = 0; i < 128; ++ i)
        for (int k = 0; k < 128; ++ k)
            ret[i] ^= (unsigned)A[i][k] * x[k];
    return ret;
}

Mat QPOW(Mat A, int n) {
    if (n == 1) return A;
    Mat B = Mul(A, A);
    if (n % 2 == 0) return QPOW(B, n / 2);
    if (n % 2 == 1) return Mul(QPOW(B, n / 2), A);
}

int n, m, q; vector<unsigned> f0(128); 
Mat A(128);

int main() {
    cin >>n >> m >> q;
    for (int k = 1; k <= n; ++ k) cin >> f0[k];
    while (m --) {
        int u, v; cin >> u >> v;
        A[u][v] = A[v][u] = 1;
    }
    while (q --) {
        int a; cin >> a;
        cout << MMul(QPOW(A, a), f0)[1] << endl;
    }
}
```

changelog:
- 7.18 创建，交了两次审核 没通过，题解不要用英文标点/ll
