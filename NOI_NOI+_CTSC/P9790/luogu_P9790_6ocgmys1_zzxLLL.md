
简单 DDP。

---

先考虑链上怎么做。

设 $f_{i, j}$ 表示前 $i$ 个旗子能达到的最大美观度，其中末尾有 $j$ 个旗子一定要举起来。转移方程显然：

$$f_{i, 0} = \max(f_{i - 1, 0}, f_{i - 1, 1}, f_{i - 1, 2}, f_{i - 1, 3})$$

$$f_{i, 1} = f_{i - 1, 0} + a_i$$

$$f_{i, 2} = f_{i - 1, 1} + a_i$$

$$f_{i, 3} = f_{i - 1, 2} + a_i$$

因为带修所以考虑 DDP。写成 $\max(+)$ 的广义矩阵乘法：

$$
\begin{bmatrix}
f_{i, 0} & f_{i, 1} & f_{i, 2} & f_{i, 3}
\end{bmatrix}
\begin{bmatrix}
0 & a_{i + 1} & -\inf & -\inf \\
0 & -\inf & a_{i + 1} & -\inf \\
0 & -\inf & -\inf & a_{i + 1} \\
0 & -\inf & -\inf & -\inf
\end{bmatrix}
=\begin{bmatrix}
f_{i + 1, 0} & f_{i + 1, 1} & f_{i + 1, 2} & f_{i + 1, 3}
\end{bmatrix}$$

对于链的情况，答案就是 $\max(f_{n, 0}, f_{n, 1}, f_{n, 2}, f_{n, 3})$。

对于环，直接断环为链，将 $a_1, a_2, \cdots, a_n$ 复制到 $a_{n + 1}, a_{n + 2}, \cdots, a_{2n}$。

显然 $a_n, a_1, a_2, a_3$ 中有一个必然不选，所以求出 $[1, n - 1], [2, n], [3, n + 1], [4, n + 2]$ 四个区间的矩阵乘积取 $\max$ 即可。

```cpp
#include<cstdio>
#include<cstring>
#include<algorithm>
const long long M = 1e5 + 10;
const long long inf = 1e16;

struct Matrix {
    long long a[4][4];
    Matrix() {
        for (long long i = 0; i < 4; i++)
            for (long long j = 0; j < 4; j++) a[i][j] = -inf;
    }
    const long long *operator[](long long x)const {
        return a[x];
    }
};

Matrix operator*(const Matrix A, const Matrix B) {
    Matrix C;
    for (long long i = 0; i < 4; i++)
        for (long long j = 0; j < 4; j++)
            for (long long k = 0; k < 4; k++)
                C.a[i][j] = std::max(C.a[i][j], A.a[i][k] + B.a[k][j]);
    return C;
}

long long n, q, a[M];

struct node {
    long long l, r;
    Matrix A;
}tr[M << 2];

void pushup(long long k) {
    tr[k].A = tr[k << 1].A * tr[k << 1 | 1].A;
}

void build(long long k, long long l, long long r) {
    tr[k].l = l, tr[k].r = r;
    if (l == r) {
        for (long long i = 0; i < 4; i++)
            for (long long j = 0; j < 4; j++) tr[k].A.a[i][j] = -inf;
        for (long long i = 0; i < 4; i++) tr[k].A.a[i][0] = 0;
        for (long long i = 1; i < 4; i++) tr[k].A.a[i - 1][i] = a[l];
        return;
    }
    long long mid = (l + r) >> 1;
    build(k << 1, l, mid);
    build(k << 1 | 1, mid + 1, r);
    pushup(k);
}

void modify(long long k, long long p, long long v) {
    if (tr[k].l == tr[k].r) {
        for (long long i = 0; i < 4; i++)
            for (long long j = 0; j < 4; j++) tr[k].A.a[i][j] = -inf;
        for (long long i = 0; i < 4; i++) tr[k].A.a[i][0] = 0;
        for (long long i = 1; i < 4; i++) tr[k].A.a[i - 1][i] = v;
        return;
    }
    long long mid = (tr[k].l + tr[k].r) >> 1;
    if (p <= mid) modify(k << 1, p, v);
    else modify(k << 1 | 1, p, v);
    pushup(k);
}

Matrix query(int k, int l, int r) {
    if (l <= tr[k].l && tr[k].r <= r) return tr[k].A;
    int mid = (tr[k].l + tr[k].r) >> 1;
    if (r <= mid) return query(k << 1, l, r);
    else if (l > mid) return query(k << 1 | 1, l, r);
    return query(k << 1, l, r) * query(k << 1 | 1, l, r);
}

Matrix K;
void print() {
    long long ans = 0;
    Matrix A = K * query(1, 1, n - 1);
    ans = std::max(ans, std::max(A[0][0], std::max(A[0][1], std::max(A[0][2], A[0][3]))));
    A = K * query(1, 2, n);
    ans = std::max(ans, std::max(A[0][0], std::max(A[0][1], std::max(A[0][2], A[0][3]))));
    A = K * query(1, 3, n + 1);
    ans = std::max(ans, std::max(A[0][0], std::max(A[0][1], std::max(A[0][2], A[0][3]))));
    A = K * query(1, 4, n + 2);
    ans = std::max(ans, std::max(A[0][0], std::max(A[0][1], std::max(A[0][2], A[0][3]))));
    printf("%lld\n", ans);
}

int main() {
    K.a[0][0] = 0;

    scanf("%lld", &n);
    for (long long i = 1; i <= n; i++) scanf("%lld", &a[i]);
    for (long long i = n + 1; i <= 2 * n; i++) a[i] = a[i - n];
    build(1, 1, 2 * n);
    print();

    scanf("%lld", &q);
    for (long long i = 1, x, y; q; q--) {
        scanf("%lld%lld", &x, &y);
        modify(1, x, y), modify(1, x + n, y);
        print();
    }
    return 0;
}
```
