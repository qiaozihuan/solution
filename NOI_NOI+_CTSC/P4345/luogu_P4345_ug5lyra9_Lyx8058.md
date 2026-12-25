## 前言：

感谢 asuldb 楼上的这位巨佬提供的组合计数的计算判断，让我少走 $30$ 分钟的弯路。

前置知识：Lucas 定理

对于任意的 $n$ 和 $m$ 以及一个任意的质数 $p$，满足：

$$
C_n^m \equiv C_{n/p}^{m/p}\times C_{n\bmod p}^{m\bmod p} \pmod p
$$

那么有的大佬就要拷打我了：那么同学同学，$p$ 不是质数的时候怎么解决呢？

当然是我们的 Exlucass 定理啦！但是这和本题没有任何的关系，因为 $2333$ 竟然是一个质数！

## 思路：

阅读题目，观察，思考题目的意图，我们发现它需要我们求一个式子的答案，先设模数 $p=2333$：

$$
\sum_{i=0}^{k}{C_n^i} \bmod p
$$

我们在以下推导中忽略掉 $\bmod p$ 这一项。

由于 $n$ 和 $k$ 在本题目中的范围过大，我们根据上述的 Lucas 定理可以将其转换为：

$$
\sum_{i=0}^{k} C_{\lfloor \frac{n}{p} \rfloor}^{\lfloor \frac{i}{p} \rfloor}\times C_{n\bmod p}^{i\bmod p}
$$

这个想了想有点没思路，呆了半个小时，然后在 oi-wiki 上面无聊地搜一些有用的知识点，然后看到了整除分块。

思考了一下，感觉整除分块好像没有什么难的，尝试分解一下。

$$
\sum_{i=0}^{\lfloor \frac{k}{p}\rfloor-1}C_{\lfloor \frac{n}{p} \rfloor}^{i}\times \sum_{j=0}^{p-1}{C_{n\bmod p}^{j}}+C_{\lfloor \frac{n}{p} \rfloor}^{\lfloor \frac{k}{p}\rfloor}\times \sum_{x=0}^{k\bmod p}C_{n\bmod p}^{x}
$$

分别观察 $\sum_{i=0}^{\lfloor \frac{k}{p}\rfloor-1}C_{\lfloor \frac{n}{p} \rfloor}^{i}$、$\sum_{j=0}^{p-1}{C_{n\bmod p}^{j}}$、$\sum_{x=0}^{k\bmod p}C_{n\bmod p}^{x}$ 和文章初给出的式子 $\sum_{i=0}^{k}{C_n^i}$。思考一下，发现这些式子的大致结构都是一样的。

那我们设一个函数：

$$
f(n,k)=\sum_{i=0}^{k}{C_n^i}
$$

那么以上的就可以表示为：

$$
f(\lfloor \frac{n}{p} \rfloor,\lfloor \frac{k}{p}\rfloor-1)=\sum_{i=0}^{\lfloor \frac{k}{p}\rfloor-1}C_{\lfloor \frac{n}{p} \rfloor}^{i}
$$

$$
f(n\bmod p,p-1)=\sum_{j=0}^{p-1}{C_{n\bmod p}^{j}}
$$

$$
f(n\bmod p,k\bmod p)=\sum_{x=0}^{k\bmod p}C_{n\bmod p}^{x}
$$

根据上述推导：

$$
\sum_{i=0}^{k}{C_n^i}=\sum_{i=0}^{\lfloor \frac{k}{p}\rfloor-1}C_{\lfloor \frac{n}{p} \rfloor}^{i}\times \sum_{j=0}^{p-1}{C_{n\bmod p}^{j}}+C_{\lfloor \frac{n}{p} \rfloor}^{\lfloor \frac{k}{p}\rfloor}\times \sum_{x=0}^{k\bmod p}C_{n\bmod p}^{x}
$$

得到：

$f(n,k)=f(\lfloor \frac{n}{p} \rfloor,\lfloor \frac{k}{p}\rfloor-1)\times f(n\bmod p,p-1)+C_{\lfloor \frac{n}{p} \rfloor}^{\lfloor \frac{k}{p}\rfloor}\times f(n\bmod p,k\bmod p)$

这样除了 $C_{\lfloor \frac{n}{p} \rfloor}^{\lfloor \frac{k}{p}\rfloor}$ 以外的所有式子都可以通过递推或者预处理写出答案，那么如果不管其的下取整和分数，将其看作一个 $n$、$m$ 较大的 $C_{n}^{m}$ 呢。

还是可以运用 lucas 定理，那么本题就做完了。

## Code：

```cpp
#include<bits/stdc++.h>

#define int long long
using namespace std;
const int p = 2333;
int c[2400][2400];
int df[2400][2400];
int lucas(int n, int m) {
    if (!m) return 1;
    if (n == m) return 1;
    if (n < m) return 0; //这很重要
    return c[n % p][m % p] * lucas(n / p, m / p) % p;
}
int f(int n, int k) {
    if (k < 0) return 0;
    if (!n) return 1;
    if (!k) return 1;
    if (n < p && k < p) return df[n][k];
    return (f(n / p, k / p - 1) * df[n % p][p - 1] % p + lucas(n / p, k / p) * df[n % p][k % p] % p) % p;
}
signed main() {
    int t;
    cin >> t;
    c[0][0] = 1;
    for (int i = 1; i <= p + 2; i++) {
        c[i][i] = c[i][0] = 1;
    }
    for (int i = 1; i <= p + 2; i++) {
        for (int j = 1; j < i; j++) {
            c[i][j] = (c[i - 1][j] + c[i - 1][j - 1]) % p;
        }
    }
    df[0][0] = 1;
    for (int i = 1; i <= p + 2; i++) {
        df[i][0] = 1;
    }
    for (int i = 0; i <= p + 2; i++) {
        for (int j = 1; j <= p + 2; j++) {
            df[i][j] = (c[i][j] + df[i][j - 1]) % p;
        }
    }
    int n, k;
    while (t--) {
        cin >> n >> k;
        cout << f(n, k) << "\n";
    }
    return 0;
}
```

## 尾记：

在写完这道题目后，我对这题目有无另一种解法产生了思考，就是能否在整出分块后直接应用 lucas 定理不断递推求解每一个组合计数答案最后统计，似乎可行，但是复杂度本人暂时无法计算（太菜了），所以若有大佬在使用上述方法通过此题可以的话请发在该篇题解的讨论中，谢谢。
