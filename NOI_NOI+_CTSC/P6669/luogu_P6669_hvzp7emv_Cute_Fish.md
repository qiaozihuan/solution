先令 $m=\min(m,n)$。

注意到 $k$ 是质数。

根据 Lucas 定理有 $\dbinom{n}{m}\equiv\dbinom{n \bmod k}{m \bmod k}\dbinom{\lfloor \frac{n}{k} \rfloor}{\lfloor \frac{m}{k} \rfloor} \pmod  k$

我们一直拆下去，会发现其实就是把 $n,m$ 做一个 $k$ 进制拆分。

最终会得到 $\dbinom{n}{m}\equiv\dbinom{a_1}{b_1} \dots\dbinom{a_N}{b_N} \pmod k$ 其中 $0\le a_i,b_i <k$。

由于 $k$ 是质数，且 $0\le a_i,b_i <k$ 那么 $\dbinom{n}{m} \equiv 0 \pmod k$ 就等价于存在 $1\le i\le N$ 满足 $\dbinom{a_i}{b_i} \equiv 0\pmod k$ 即 $a_i <b_i$。

所以，我们所求的 $(i,j)$ 个数其实相当于满足在 $k$ 进制下，$j$ 至少存在一位比 $i$ 大的 $(i,j)$ 个数。

但是至少一位显然不是很好做，考虑正难则反。即求满足在 $k$ 进制下，$j$ 每一位都不超过 $i$ 的子集的 $(i,j)$ 个数，再用总数减去，即为题目所求。

这下就好做了，数位 dp 一下即可。注意 $n,m$ 都很大，计算总数时要多取模，否则会爆。

:::success[Code]
```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
#define int ll
const int mod = 1e9 + 7;
const int inv2 = (mod + 1) / 2;
int cnt1 = 0, cnt2 = 0;
int a[77], b[77], f[77][2][2];
int k, ToT;
inline int dfs(int x, bool lim1, bool lim2)
{
    if (!x)
        return 1;
    if (~f[x][lim1][lim2])
        return f[x][lim1][lim2];
    int res = 0;
    int R1 = (lim1 ? a[x] : k - 1);
    int R2 = (lim2 ? b[x] : k - 1);
    for (int i = 0; i <= R1; i++)
        for (int j = 0; j <= min(R2, i); j++)
            (res += dfs(x - 1, lim1 && i == R1, lim2 && j == R2)) %= mod;
    return f[x][lim1][lim2] = res;
}
inline int solve(int n, int m)
{
    memset(a, 0, sizeof(a));
    memset(b, 0, sizeof(b));

    cnt1 = cnt2 = 0;
    while (n)
    {
        a[++cnt1] = n % k;
        n /= k;
    }
    while (m)
    {
        b[++cnt2] = m % k;
        m /= k;
    }
    return dfs(cnt1, 1, 1);
}
signed main()
{
    ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);

    cin >> ToT >> k;
    while (ToT--)
    {
        int n, m;
        cin >> n >> m;
        m = min(m, n);
        memset(f, -1, sizeof(f));
        int res = (m + 2) % mod * ((m + 1) % mod) % mod * inv2 % mod;
        (res += ((n % mod - m % mod) % mod + mod) % mod * ((m + 1) % mod) % mod) %= mod;
        // cout << res << "\n";

        res = ((res - solve(n, m)) % mod + mod) % mod;
        cout << res << "\n";
    }
}

```
:::
