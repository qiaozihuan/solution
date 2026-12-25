先考虑判定一个 $n$ 是否可行。

显然每个奇数都是独立的。我们可以将 $n$ 拆成若干个子游戏，每个游戏都可以表示为 $x, x \times 2, \dots, x \times 2^{\lfloor\log_2 \frac{n}{x}\rfloor}$ 的形式。显然这个子游戏的 $\text{SG}$ 只和 $k = \lfloor \log_2\frac{n}{x}\rfloor$ 有关。

经打表可以发现 $\text{SG}(k) = \bigoplus_{i=0}^k i$。

于是整个游戏的 $\text{SG}$ 就是：

$$
\begin{aligned}
\sum_{i=0} \bigoplus_{j=0}^{\lfloor\log_2\frac{n}{2i + 1}\rfloor}j\\
\end{aligned}
$$

交换求和号，一个 $j$ 被异或的次数为（经化简）：

$$
\left\lfloor\frac{n + 2^j}{2^{j + 1}}\right\rfloor
$$

显然我们只关心其 ${} \bmod 2$ 的结果。发现它 ${}\bmod 2$ 的值 $= n$ 的 $2^j$ 位与 $2^{j + 1}$ 位的异或和。也就是，将 $n$ 写成二进制之后，所有相邻不同的位的异或和。$n$ 的时候后手赢当且仅当异或和为 $0$。

来分析一下答案的上界。若 $n \le 2^{2^k}$，易得至少有 $2^{2^k - k}$ 个 $n$ 可以成为答案。因此取 $k = 6$，$n$ 正好 fit `unsigned long long`。

我们将位分类，第 $2^{k - 1} \dots (2^k - 1)$ 位为一组。那么每一组选出的数量的奇偶性取决于更高位的结果。

然后就是二分后数位 dp 了。枚举第一位在哪一组分离。若在第 $2^{k - 1} + r$ 位分离，则后续有 $2^{2^{k - 1} + r - k}$ 种选数的方案。

模拟该过程即 $O(\log^2 k)$。

:::success[代码]{open}
```cpp
#include <iostream>
using namespace std;

using ull = unsigned long long;

ull k;

ull calc(ull n)
{
    ull res = 0, cs = 0;
    for (int i = 6; i; i--)
    {
        for (int j = (1 << i) - 1; j > (1 << (i - 1)); j--)
        {
            if ((n >> j) & 1)
            {
                res += 1ull << (j - i);
            }
            if (((n >> j) & 1) ^ ((n >> j >> 1)) & 1) // "n >> 64" is ub
            {
                cs ^= j;
            }
        }
        {
            int j = 1 << (i - 1);
            bool req = (cs >> (i - 1)) & 1;
            if ((((n >> j) ^ (n >> j >> 1)) & 1) != req)
            {
                if ((n >> j) & 1)
                {
                    res += 1ull << (j - i + 1);
                }
                return res;
            }
            cs ^= req * j;
        }
    }
    return res + (n & 1);
}

int main()
{
    cin >> k;
    ull n = 0;
    for (int i = 63; ~i; i--)
    {
        if (calc(n | (1ull << i)) <= k)
        {
            n |= 1ull << i;
        }
    }
    cout << n << '\n';
    return 0;
}
```
:::
