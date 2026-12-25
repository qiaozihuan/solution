### 思路

设最开始选出的数排序后为

$$
a_1<a_2<\cdots<a_n,
$$

并令

$$
d_1=a_1,\qquad d_i=a_i-a_{i-1}\quad(2\le i\le n).
$$

每个 $d_i$ 都是正整数，而且 $\sum d_i=a_n\le m$。反过来，每个满足 $d_i\ge1$、$\sum d_i\le m$ 的差分序列也唯一对应一个 $n$ 元子集。因此，随机选取子集等价于在所有这样的正整数序列中等概率选取一个。

这样的序列数量为 $\binom mn$。也可以在末尾补一个非负整数 $d_{n+1}=m-\sum_{i=1}^n d_i$，再用插板法得到这个结论。

将 $d_1,\ldots,d_n$ 排序为

$$
y_1\le y_2\le\cdots\le y_n.
$$

题目要求的第 $k$ 项就是

$$
Z_k=\sum_{i=1}^k y_i.
$$

直接研究第 $k$ 小值不方便，可以按每一层的高度分别计算。对正整数 $y$ 有

$$
y=\sum_{h\ge1}[y\ge h],
$$

其中方括号表示条件成立时取 $1$，否则取 $0$。因此

$$
Z_k=\sum_{h\ge1}\#\{i\le k:y_i\ge h\}.
$$

记

$$
N_h=\#\{i:d_i\ge h\}.
$$

共有 $n-N_h$ 个差分小于 $h$，它们在排序后一定占据最前面的位置。因此，前 $k$ 小的差分中至少为 $h$ 的数有

$$
\max(0,k-(n-N_h))=(N_h-(n-k))_+
$$

个，其中 $(x)_+=\max(x,0)$。于是

$$
\mathbb E[Z_k]
=\sum_{h\ge1}\mathbb E[(N_h-(n-k))_+].
$$

现在问题变成计算 $N_h$ 的分布。直接求完整分布比较麻烦，但计算它的二项矩很容易。

任取 $r$ 个差分，要求它们都至少为 $h$。从这 $r$ 个差分中分别减去 $h-1$ 后，仍然是在统计 $n$ 个正整数，并且它们的总和不超过

$$
m-r(h-1).
$$

因此，固定这 $r$ 个下标时，合法差分序列数量为

$$
\binom{m-r(h-1)}n.
$$

另一方面，对一个已经确定的差分序列，可以从不少于 $h$ 的 $N_h$ 个差分中选出 $\binom{N_h}{r}$ 组下标。交换这两种计数顺序可得

$$
\mathbb E\binom{N_h}{r}
=
\binom nr
\frac{\binom{m-r(h-1)}n}{\binom mn}.
$$

还需要把 $(N_h-(n-k))_+$ 写成 $\binom{N_h}{r}$ 的线性组合。令

$$
c=n-k.
$$

当 $c=0$ 时，

$$
(N_h-c)_+=N_h=\binom{N_h}{1}.
$$

当 $c\ge1$ 时，二项式反演给出

$$
(N_h-c)_+
=
\sum_{r=c+1}^{n}
(-1)^{r-c-1}
\binom{r-2}{c-1}
\binom{N_h}{r}.
$$

这个式子也可以从 Newton 展开得到。令 $f(s)=(s-c)_+$，则 $f(0),f(1),\ldots,f(c)$ 都是 $0$；它在 $0$ 处的第 $r$ 阶前向差分为

$$
\Delta^r f(0)
=
(-1)^{r-c-1}\binom{r-2}{c-1},
\qquad r\ge c+1.
$$

代入 Newton 展开

$$
f(s)=\sum_{r=0}^s\Delta^r f(0)\binom sr
$$

即可得到上述恒等式。

把二项矩代入期望，并交换 $h,r$ 两层求和。令 $q=h-1$，对每个 $r$ 预处理

$$
T_r=
\sum_{q=0}^{\lfloor(m-n)/r\rfloor}
\binom{m-rq}{n}.
$$

求和上界来自 $m-rq\ge n$；如果上面的数小于 $n$，对应的组合数就是 $0$。

对于第 $k$ 个答案，仍令 $c=n-k$。当 $c\ge1$ 时，期望的分子为

$$
P_k=
\sum_{r=c+1}^{n}
(-1)^{r-c-1}
\binom{r-2}{c-1}
\binom nr
T_r.
$$

当 $c=0$，也就是 $k=n$ 时，有

$$
P_n=nT_1.
$$

最终答案为

$$
\mathbb E[Z_k]=\frac{P_k}{\binom mn}.
$$

组合数 $\binom vn$ 可以从 $\binom nn=1$ 开始，用递推式

$$
\binom vn
=
\binom{v-1}n\frac v{v-n}
$$

依次计算。

最后的公式含有交错求和。虽然最终答案不大，但中间项可能远大于答案，使用普通 `double`，甚至 `long double`，都会在 $n=50$ 时损失较多有效数字。代码使用 GNU C++17 支持的 `__float128` 完成组合数计算与交错求和，最后再转成 `long double` 输出。

上述推导中的每一步都是等价计数：正整数差分序列与原子集一一对应；按高度求和准确表示前 $k$ 小差分之和；二项矩统计所有至少为 $h$ 的下标集合；二项式反演准确还原 $(N_h-(n-k))_+$。因此最终公式给出的就是题目要求的期望。

### 复杂度分析

预处理所有 $\binom vn$ 需要 $O(m)$ 时间。

计算所有 $T_r$ 的项数为

$$
\sum_{r=1}^n
O\left(\frac mr+1\right)
=
O(m\log n+n).
$$

计算全部 $P_k$ 需要 $O(n^2)$ 时间。

因此，总时间复杂度为

$$
O(m\log n+n^2),
$$

空间复杂度为 $O(m+n^2)$。

# 参考代码

```cpp
#include <bits/stdc++.h>
using namespace std;
using ull = unsigned long long;
using f128 = __float128;

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n, m;
    cin >> n >> m;

    ull c[51][51]{};
    for (int i = 0; i <= n; ++i) {
        c[i][0] = c[i][i] = 1;
        for (int j = 1; j < i; ++j)
            c[i][j] = c[i - 1][j - 1] + c[i - 1][j];
    }

    vector<f128> binom(m + 1), sum(n + 1);
    binom[n] = 1;
    for (int i = n + 1; i <= m; ++i)
        binom[i] = binom[i - 1] * i / (i - n);

    for (int r = 1; r <= n; ++r)
        for (int v = m; v >= n; v -= r)
            sum[r] += binom[v];

    f128 den = binom[m];
    cout << fixed << setprecision(10);
    for (int k = 1; k <= n; ++k) {
        int q = n - k;
        f128 num = 0;

        if (q == 0) {
            num = sum[1] * n;
        } else {
            for (int r = q + 1; r <= n; ++r) {
                f128 cur = sum[r] * c[r - 2][q - 1] * c[n][r];
                if ((r - q - 1) & 1) num -= cur;
                else num += cur;
            }
        }
        cout << (long double)(num / den) << '\n';
    }
    return 0;
}
```
