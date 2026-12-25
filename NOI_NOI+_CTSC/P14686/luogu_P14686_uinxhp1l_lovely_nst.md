~~我不喜欢推狮子~~

合法情况：

- $\sum a_i=k$
- $\max a_i\le m$
- $\max a_i=\text{lmax}\ a_i$ 或 $\max a_i=\text{lmax}+1\ a_i,\exists a_p=\max a_i,a_q=\text{lmax}\ a_i,p<q$

设 
$$
f(n,m,k)=\sum_{i=0}^n (-1)^i\binom ni\binom{k-(m+1)i+n-1}{n-1}
$$
即长度为 $n$，和为 $k$，最大值小于等于 $m$ 的序列个数。

原问题可以转化为总个数 - 最大值 $x$ 前面小于等于 $x-1$，后面小于等于 $x-2$（后面没有次大值）的序列个数。

设最大值为 $a_p$ 考虑构造序列 $b$：

$$
b_i=\left\{\begin{matrix}
a_i-1 & (i=p)  \\
a_i & (i\ne p)
\end{matrix}\right.
$$

因为只有一个最大值，所以此时满足 $0\le b_i< m$，且满足 $\sum b_i=k-1$，仅看这个序列 $b$ 的数量就是 $f(n,m-1,k-1)$。

那考虑证明一个序列 $b$ 也一定可以对应一个序列 $a$。这是简单的，直接把 $b$ 中值最大且编号最大的设为序列 $a$ 的 $p$，此时前后求可以满足 $a$ 的性质。具体的：

- $i>p$ 时，$b_i<b_p$，因此转到 $a$ 就是 $a_i=b_i<b_p=a_p-1,a_i<a_p-1$。

- $i<p$ 时，$b_i\le b_p$（因为可能有其他最大值），因此转到 $a$ 就是 $a_i=b_i\le b_p=a_p-1,a_i<a_p$。

因此证明 $a$ 和 $b$ 一一对应，答案就是 $f(n,m,k)-f(n,m-1,k-1)$。

## AC Code

```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;
const int N = 5e6 + 5 , mod = 998244353;
int power (int x , int y)
{
    int ans = 1;
    while (y)
    {
        if (y & 1) ans = ans * x % mod;
        x = x * x % mod;
        y >>= 1;
    }
    return ans;
}
int fr[N] , inv[N];
int C (int x , int y)
{
    if (y > x) return 0;
    return fr[x] * inv[y] % mod * inv[x - y] % mod;
}
inline int Count1 (int sum , int i)
{return C (sum - 1 , i - 1);}
inline int Count (int sum , int i)
{return Count1 (sum + i , i);}
inline int F (int n , int m , int k)
{
    int ans = 0;
    for (int i = 0;i <= n;i ++)
    {
        if (i & 1) ans -= C (n , i) * Count (k - i * (m + 1) , n);
        else ans += C (n , i) * Count (k - i * (m + 1) , n);
        ans %= mod;
    }
    ans = (ans + mod) % mod;
    return ans;
}
int n , m , k;
signed main ()
{
    fr[0] = inv[0] = 1;
    for (int i = 1;i < N;i ++) fr[i] = fr[i - 1] * i % mod;
    inv[N - 1] = power (fr[N - 1] , mod - 2);
    for (int i = N - 2;i >= 1;i --) inv[i] = inv[i + 1] * (i + 1) % mod;
    ios::sync_with_stdio (0);
    cin.tie (0) , cout.tie (0);
    cin >> n >> k >> m;
    int ans = F (n , m , k) - F (n , m - 1 , k - 1);
    ans = (ans + mod) % mod;
    cout << ans;
    return 0;
}
```
