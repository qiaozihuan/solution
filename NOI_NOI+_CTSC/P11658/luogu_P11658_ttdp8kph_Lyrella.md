# 简要题意

有一个序列 $A,A_i\in[0,2^k)$，其中 $A_i$ 在值域内随机取值。你需要给出一个 01 序列 $H$，满足不存在 $i\neq j,A_i\oplus A_{i-1}=A_j\oplus A_{j-1},H_{i}=H_{i-1}=H_j=H_{j-1}=0$，求任意给出一个 $H$ 合法的概率。

# 题解

首先可以发现如果对序列做一次差分没有任何影响，于是将条件改成 $A_i=A_j$，所以如果 $H$ 中有连续的 0 就需要满足 $A$ 不同，否则就随便填，我们可以设 $f_i$ 表示序列中有 i 个连续两个 0 的方案数，于是答案就为：

$$
\sum_{i=0}^{n-1}f_i\left(2^k\right)^{\underline{i}}\left(2^k\right)^{n-i}
$$

考虑 dp 求 $f_i$。设 $g_{i,j,0/1}$ 表示填了前 $i$ 个位置，有 $j$ 个连续的 0 且第 $i$ 个位置填 0/1 的方案数。简单 dp 有：

$$
\begin{aligned}
g_{i,j,0}&=g_{i-1,j-1,0}+g_{i-1,j,1}\\
g_{i,j,1}&=g_{i-1,j,0}+g_{i-1,j,1}
\end{aligned}
$$

但是这样是 $O(n^2)$ 的，然后这里有一个 trick：看到数对相乘就往向量和矩阵上面想。于是考虑生成函数，设 $G_{i,0/1}=\sum\limits_jg_{i,j,0/1}x^j$，然后把转移写成矩阵形式：

$$
\begin{bmatrix}
G_{i,0}\\G_{i,1}
\end{bmatrix}
=
\begin{bmatrix}
x&1\\1&1
\end{bmatrix}
^{n-1}
\begin{bmatrix}
1\\1
\end{bmatrix}
$$

这个时候直接 NTT 套矩阵快速幂是 $O(n\log^2n)$，显然爆炸，于是考虑优化。因为是生成函数，所以我们不关心 $x$ 的取值。若我们通过 $O(n)$ 次矩阵快速幂求出若干点值然后再 $O(n\log n)$ 快速插值就可以保证复杂度。$x$ 的选取和 NTT 原理相同，我们直接取单位根即可。

# 代码

```cpp
signed main(){
    n = rd(), k = rd();
    lim_init(n << 1); init(lim); rev_init();
    rt = qmi(3, (p - 1) / lim);
    for(int i = 0, cur = 1; i < lim; ++i, cur = Mul(cur, rt)){
        mat A(2, 2), B(2, 1); A[0][0] = cur, A[0][1] = A[1][0] = A[1][1] = 1;
        B[0][0] = B[1][0] = 1;
        A = qmi(A, n - 1) * B; f[i] = Add(A[0][0], A[1][0]);
    }
    // cout << lim << endl;
    // for(int i = 0; i < lim; ++i)printf("F[%d] = %d\n", i, f[i]);
    NTT(f, 0); for(int i = 0; i < lim; ++i)f[i] = Mul(f[i], inum[lim]);
    // cout << lim << endl;
    // for(int i = 0; i < lim; ++i)printf("F[%d] = %d\n", i, f[i]);
    for(int i = 0, s = 1, cur = qmi(2, k); i < n; ++i, s = Mul(s, cur--))
        ans = Add(ans, Mul(f[i], Mul(s, qmi(qmi(2, k), n - i))));
    cout << Mul(ans, Inv(qmi(qmi(2, k), n)));
    return 0;
}
```
