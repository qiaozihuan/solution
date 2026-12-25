# 题意

约定 $d(x)$ 为 $x$ 的因子个数，$T$ 次询问每次给定 $n,k$，求 $\sum\limits_{i=1}^n d(i^k)$。答案对 $998244353$ 取模。

$1\leq T\leq 10^4$，$1\leq n,k\leq 10^7$。

# 题目做法

若 $x$ 可以被分解为 $p_1^{\alpha_1}p_2^{\alpha_2}\dots p_s^{\alpha_s}$，则我们有 $d(x)=\prod\limits_{i=1}^s (\alpha_i+1)$。

同理，$x^k$ 一定可以被分解为 $p_1^{k\alpha_1}p_2^{k\alpha_2}\dots p_s^{k\alpha_s}$。所以 $d(x^k)=\prod\limits_{i=1}^s (k\alpha_i+1)$。

发现 $10^7$ 次方以内至多只有 $8$ 个不同的质因子。我们直接维护这个关于 $k$ 的 $8$ 次多项式，对这 $n$ 个 $8$ 次多项式做前缀和。

求单个 $i$ 对应的多项式不用每次分解质因数，可以简单递推一下，设 $f_i$ 是 $i$ 对应的 $8$ 次多项式， $i$ 的最小质因子为 $q$，$c$ 是满足 $q^j\mid i$ 的最大的 $j$，那么我们有 $f_i=f_{i/q^c}\times (c+1)$。

多项式乘法和多项式加法直接暴力把系数合并起来就好。

找到 $q$ 可以直接用线性筛，$c$ 要用的时候暴力算一下就好。

时间复杂度 $\mathcal O(\omega n)$。其中 $\omega=8$。暴力求 $c$ 的部分其实是线性的。证明在 <https://oeis.org/A067029> 上有。

# 部分代码

<https://www.luogu.com.cn/record/203148365>

```cpp
using Z = mod_int<998244353>;
struct poly
{
    Z a[10];
    Z &operator[](int x) { return a[x]; }
    Z calc(int k)
    {
        Z ans = 0;
        Z pw = 1;
        for (int i = 0; i < 10; i++)
            ans += a[i] * pw, pw *= k;
        return ans;
    }
} f[10000020];
poly operator+(poly a, poly b)
{
    for (int i = 0; i < 10; i++)
        a[i] += b[i];
    return a;
}
poly operator*(poly a, int b) // a * (bx + 1)
{
    for (int i = 9; i > 0; i--)
        a[i] += a[i - 1] * b;
    return a;
}
const int N = 10000000;
int p[1000020];
bitset<10000020> np;
int mnd[10000020];
void solve()
{
    int n, k;
    read(n, k);
    write(f[n].calc(k).val(), '\n');
}
int main()
{
    for (int i = 2; i <= N; i++)
    {
        if (!np[i])
            p[++p[0]] = i, mnd[i] = i;
        for (int j = 1; j <= p[0] && i * p[j] <= N; j++)
        {
            np[i * p[j]] = 1;
            mnd[i * p[j]] = p[j];
            if (i % p[j] == 0)
                break;
        }
    }
    f[1][0] = 1;
    for (int i = 2; i <= N; i++)
    {
        int p = mnd[i];
        int cnt = 0;
        int j = i;
        while (!(j % p))
            j /= p, cnt++;
        f[i] = f[j] * cnt;
    }
    for (int i = 2; i <= N; i++)
        f[i] = f[i] + f[i - 1];
    int t;
    read(t);
    while (t--)
        solve();
    return 0;
}
```
