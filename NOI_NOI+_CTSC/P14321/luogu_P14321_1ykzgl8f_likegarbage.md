首先观察到第一种操作不算贡献，所以其实题目意思就是将第二种操作若干次后使得所有数的奇偶性相同。第二种操作就是使两个数的奇偶性发生变化，可分类讨论奇数个数的奇偶性。

以奇数个数为偶数为例，其个数为奇数大同小异。设奇数个数为 $n$，偶数个数为 $m$，对于一个序列，根据贪心策略，将相邻的两个奇数一一配对，以序列 $1,2,7,3,6,4,5$ 为例，就是将 $1,7$、$3,5$ 配对，然后对于每个配对分别翻转，直观地，每个配对所需的代价就是两个位置之间隔了偶数个数加一。

先考虑每个配对代价中加一的总贡献，即每种排列都有 $\dfrac{n}{2}$ 的贡献，写成式子就是：

$$
(n+m)!\cdot\dfrac{n}{2}
$$

再考虑另外的贡献，首先确定奇数的相对位置和偶数的相对位置，再枚举所有配对之间偶数的总个数，将它们差入配对之间的空中，写成式子就是：

$$
n!\cdot m!\cdot \sum_{i=1}^{m}i{i+\dfrac{n}{2}-1\choose\dfrac{n}{2}-1}{m-i+\dfrac{n}{2}\choose\dfrac{n}{2}}
$$

第一个 $i$ 表示的是代价，第二个组合数插板法是将 $i$ 个数分成 $\dfrac{n}{2}$ 份放入每一个空内，第三个组合数是插板法将剩下的 $m-i$ 个数分成 $\dfrac{n}{2}+1$ 份放到空外面。

接下来是我比较唐的化式子阶段：

$$
\begin{align*}
i{\dfrac{n}{2}-1+i\choose i}&=(\dfrac{n}{2}-1+i){\dfrac{n}{2}-1+i-1\choose i-1}\\
&=\dfrac{n}{2}{\dfrac{n}{2}-1+i-1\choose i-1}+(i-1){\dfrac{n}{2}-1+i-1\choose i-1}\\
&=\dfrac{n}{2}{\dfrac{n}{2}-1+i-1\choose i-1}+(\dfrac{n}{2}+i-2){\dfrac{n}{2}+i-2-1\choose i-2}\\
&=\dfrac{n}{2}{\dfrac{n}{2}-1+i-1\choose i-1}+\dfrac{n}{2}{\dfrac{n}{2}-2+i-1\choose i-2}+(i-2){\dfrac{n}{2}-2+i-1\choose i-2}\\
\end{align*}
$$

就这样不停的拆，写成普通形式就是：

$$
\dfrac{n}{2}\cdot\sum_{j=0}^{i-1}{\dfrac{n}{2}-1+j\choose j}
$$

右边的求和显然是上指标求和，代回原式，式子变成：

$$
n!\cdot m!\cdot\dfrac{n}{2}\cdot\sum_{i=1}^{m}{\dfrac{n}{2}-1+i\choose\dfrac{n}{2}}{m-i+\dfrac{n}{2}\choose\dfrac{n}{2}}
$$

求和就是明显的上指标的范德蒙德卷积，化简之后是：

$$
n!\cdot m!\cdot\dfrac{n}{2}\cdot{m+n \choose n+1}
$$

分类讨论完奇数个数为偶数的，再分类讨论奇数个数为奇数的，此时偶数个数就是偶数，同样的设偶数个数为 $n$，奇数个数为 $m$，化简后的结果同上。

```c++
#include <bits/stdc++.h>
using namespace std;
const int N = 1e7 + 7;
int T, p, n, a, b;
using ll = long long;
ll fac[N], ifac[N], mod;
ll fpow(ll a, ll b) {
    ll res = 1;
    while (b) {
        if (b & 1) res = res * a % mod;
        b >>= 1, a = a * a % mod;
    }
    return res;
}
ll C(ll n, ll m) { return fac[n] * ifac[m] % mod * ifac[n - m] % mod; }
int main() {
    ios::sync_with_stdio(false), cin.tie(nullptr), cout.tie(nullptr);
    cin >> T >> mod;
    fac[0] = 1;
    for (int i = 1; i < N; ++i)
        fac[i] = fac[i - 1] * i % mod;
    ifac[N - 1] = fpow(fac[N - 1], mod - 2);
    for (int i = N - 2; i >= 0; --i)
        ifac[i] = ifac[i + 1] * (i + 1) % mod;
    while (T--) {
        cin >> n;
        (((n + 1) / 2) & 1) ? (a = (n - 1) / 2, b = n - a) : (a = (n + 1) / 2, b = n - a);
        cout << (C(a + b, a + 1) * fac[a] % mod * fac[b] % mod * (a / 2) + fac[a + b] * (a / 2)) % mod << endl;
    }
}
```
