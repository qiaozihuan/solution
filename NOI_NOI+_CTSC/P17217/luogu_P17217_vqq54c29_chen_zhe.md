困难主要来自异或系数。由于所有下标均不超过 $9$，只会用到二进制的第 $0$ 至第 $3$ 位。定义

$$
\chi_b(x)=(-1)^{\operatorname{bit}_b(x)},
$$

其中 $\operatorname{bit}_b(x)$ 表示 $x$ 的第 $b$ 个二进制位。

考虑 $i_1,\ldots,i_5$ 异或结果的第 $b$ 位。这个二进制位等于五个对应二进制位的奇偶校验。若这一位为 $0$，则 $\prod_{k=1}^5\chi_b(i_k)=1$；若这一位为 $1$，则乘积为 $-1$。因此异或结果的第 $b$ 位可以写成

$$
\frac{1-\prod_{k=1}^5\chi_b(i_k)}2.
$$

于是整个异或值满足

$$
i_1\mathbin{\mathrm{xor}}\cdots\mathbin{\mathrm{xor}}i_5
=
\frac12\sum_{b=0}^3 2^b
\left(1-\prod_{k=1}^5\chi_b(i_k)\right).
$$

接下来处理指数部分。令

$$
s_k=
\begin{cases}
1,&k=1,3,5,\\
-1,&k=2,4.
\end{cases}
$$

则输入数组中的指数可以拆成五个一维因子的乘积：

$$
e^{\mathrm{i}(i_1-i_2+i_3-i_4+i_5)\alpha}
=
\prod_{k=1}^5 e^{\mathrm{i}s_ki_k\alpha}.
$$

将异或的按位展开式代入 $a$，可以得到

$$
a[i_1][i_2][i_3][i_4][i_5]
=
\frac12\sum_{b=0}^3 2^b
\left(
\prod_{k=1}^5e^{\mathrm{i}s_ki_k\alpha}
-
\prod_{k=1}^5
\left(\chi_b(i_k)e^{\mathrm{i}s_ki_k\alpha}\right)
\right).
$$

这一步将原来的五维数组表示成了少量可分离数组之和。所谓可分离，是指数组值可以写成五个只与各自下标有关的一维函数的乘积。

对于每个维度 $k$，预处理下面两类一维 DFT：

$$
F_{k,-1}(j)
=
\sum_{i=0}^{n_k-1}
e^{\mathrm{i}s_ki\alpha}
e^{-2\pi\mathrm{i}ij/n_k},
$$

以及对每个二进制位 $b$，

$$
F_{k,b}(j)
=
\sum_{i=0}^{n_k-1}
\chi_b(i)e^{\mathrm{i}s_ki\alpha}
e^{-2\pi\mathrm{i}ij/n_k}.
$$

如果一个五维数组能够写成 $\prod_{k=1}^5g_k(i_k)$，那么它的五维 DFT 为

$$
\begin{aligned}
&\sum_{i_1=0}^{n_1-1}\cdots\sum_{i_5=0}^{n_5-1}
\prod_{k=1}^5
\left(g_k(i_k)e^{-2\pi\mathrm{i}i_kj_k/n_k}\right)\\
={}&
\prod_{k=1}^5
\left(
\sum_{i_k=0}^{n_k-1}
g_k(i_k)e^{-2\pi\mathrm{i}i_kj_k/n_k}
\right).
\end{aligned}
$$

等号成立是因为每个因子只依赖自己的下标，五重求和可以分别拆开。因此，任意频率点 $(j_1,\ldots,j_5)$ 上的答案可以直接写成

$$
A[j_1][j_2][j_3][j_4][j_5]
=
\frac12\sum_{b=0}^3 2^b
\left(
\prod_{k=1}^5F_{k,-1}(j_k)
-
\prod_{k=1}^5F_{k,b}(j_k)
\right).
$$

这样，每个频率点只需要计算常数个复数乘积，不再需要枚举原数组中的全部位置。枚举所有 $N$ 个频率点，累加上述复数实部的绝对值，最后除以 $N\sqrt N$ 即可。

实现时使用 `long double` 和 `complex<long double>` 减小误差。由于所有下标都是整数，$e^{\mathrm{i}\alpha i}$ 只与 $\alpha$ 对 $2\pi$ 取模后的结果有关，因此可以先用 `remainderl` 约化 $\alpha$，避免直接计算过大的三角函数参数。

### 复杂度分析

记 $N=n_1n_2n_3n_4n_5$，二进制位数 $B=4$。

预处理一维 DFT 的时间复杂度为 $O\left(B\sum_{k=1}^5n_k^2\right)$，枚举所有频率点的时间复杂度为 $O(5BN)$。由于 $B=4$、维数固定为 $5$，总时间复杂度可以写成

$$
O\left(N+\sum_{k=1}^5n_k^2\right).
$$

只需保存各维度的一维 DFT，空间复杂度为

$$
O\left(\sum_{k=1}^5n_k\right).
$$

### 参考代码

```cpp
#include <bits/stdc++.h>
using namespace std;

using ld = long double;
using cd = complex<ld>;

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    const ld PI = acosl(-1.0L);

    int T;
    cin >> T;

    while (T--) {
        int n[5];
        ld alpha;

        for (int &x : n) {
            cin >> x;
        }
        cin >> alpha;

        // e^(i * alpha * x) 只与 alpha 模 2pi 后的值有关。
        alpha = remainderl(alpha, 2.0L * PI);

        // f[k][0][j] 表示不带二进制位符号的一维 DFT。
        // f[k][b + 1][j] 表示带有 (-1)^bit_b(i) 的一维 DFT。
        vector<cd> f[5][5];

        for (int k = 0; k < 5; ++k) {
            for (int t = 0; t < 5; ++t) {
                f[k][t].assign(n[k], cd(0, 0));
            }

            ld sgn = (k % 2 == 0 ? 1.0L : -1.0L);

            for (int j = 0; j < n[k]; ++j) {
                for (int i = 0; i < n[k]; ++i) {
                    ld angle =
                        sgn * alpha * i
                        - 2.0L * PI * i * j / n[k];

                    cd z(cosl(angle), sinl(angle));

                    f[k][0][j] += z;

                    for (int b = 0; b < 4; ++b) {
                        if ((i >> b) & 1) {
                            f[k][b + 1][j] -= z;
                        } else {
                            f[k][b + 1][j] += z;
                        }
                    }
                }
            }
        }

        int N = 1;
        for (int x : n) {
            N *= x;
        }

        ld sum = 0;

        // 用混合进制把 id 解码为 (j_1, ..., j_5)。
        for (int id = 0; id < N; ++id) {
            int cur = id;

            cd base(1, 0);
            cd prod[4] = {
                cd(1, 0), cd(1, 0),
                cd(1, 0), cd(1, 0)
            };

            for (int k = 0; k < 5; ++k) {
                int j = cur % n[k];
                cur /= n[k];

                base *= f[k][0][j];

                for (int b = 0; b < 4; ++b) {
                    prod[b] *= f[k][b + 1][j];
                }
            }

            cd A(0, 0);

            for (int b = 0; b < 4; ++b) {
                A += ld(1 << b) / 2.0L * (base - prod[b]);
            }

            sum += fabsl(A.real());
        }

        ld answer = sum / (ld(N) * sqrtl(ld(N)));
        cout << fixed << setprecision(6) << answer << '\n';
    }

    return 0;
}
```
