[传送门](https://www.luogu.com.cn/problem/P6669)

发现 $k$ 为质数，于是考虑 Lucas 定理。

题目要求判断 $n\choose m$ 是否为 $k$ 的倍数，即 ${n\choose m}\equiv0\pmod k$。

由 Lucas 定理可得：

$$
{n \choose m}\equiv \prod_{r=0}^{x}{a_r\choose b_r}\pmod k
$$

其中 $n$ 和 $m$ 在 $k$ 进制下的展开形式分别为：

- $n=a_xk^x+a_{x-1}k^{x-1}+\cdots+a_{0}$；
- $m=b_xk^x+b_{x-1}k^{x-1}+\cdots+b_{0}$。

为使得同余式的右边的连乘式为 $0$，必定存在至少一个 $r$ 使得 $b_r>a_r$。

转换题意为：

> 统计满足 $i\in[0,n]$，$j\in[0,\min(i,m)]$ 且存在至少一位 $b_r>a_r$ 的数对 $(i,j)$ 的个数。

直接统计较为困难，不妨先求出全部的数对个数，然后减去 对于所有 $r$ 均有 $b_r\le a_r$ 的数对 个数。

---

对于全部的数对个数，即求 $\sum_{i=0}^{n}(\min(i,m)+1)$，可以分类讨论：

1. 当 $i\le m$，此时 $\min(i,m)+1=i+1$，求和可得 $\frac{(m+1)(m+2)}{2}$。
2. 当 $i>m$，此时 $\min(i,m)+1=m+1$，求和可得 $(n-m)(m+1)$。

两种情况的个数相加即为全部的数对个数。

---

统计 满足 $i\in[0,n]$，$j\in[0,\min(i,m)]$ 且 对于所有 $r$ 均有 $b_r\le a_r$ 的数对 $(i,j)$ 的个数。

可以使用一个很典的数位 DP 求解。

函数 `dfs(pos, limitN, limitM)` 表示已经在考虑 $k$ 进制下从高到低的第 $pos$ 位，用/不用 考虑这一位需要小于等于 $n$/$m$ 的限制的结果。

其余见代码。

:::success[参考实现]
```cpp line-numbers
#include <bits/stdc++.h>
using namespace std;

using ll = long long;
using i128 = __int128;
const int MAXB = 60;
const int mod = 1e9 + 7;

int T, k, dn[MAXB], dm[MAXB];
ll f[MAXB][2][2], n, m;

ll dfs(int pos, bool limN, bool limM) {
    if (pos < 0) return 1;
    if (f[pos][limN][limM] != -1) return f[pos][limN][limM];
    ll res = 0;
    int upN = limN ? dn[pos] : k - 1, upM = limM ? dm[pos] : k - 1;
    for (int di = 0; di <= upN; di ++) {
        int max_dj = min(upM, di); // 注意任何一位都不得大于 di
        for (int dj = 0; dj <= max_dj; dj ++)
            (res += dfs(pos - 1, limN && (di == upN), limM && (dj == upM))) %= mod;
    }
    return f[pos][limN][limM] = res;
}

signed main() {
    cin.tie(0) -> sync_with_stdio(0);
    cin >> T >> k;
    while (T --) {
        cin >> n >> m; m = min(n, m);
        i128 tot = (i128)(m + 1) * (m + 2) / 2;
        if (n > m) tot += (i128)(n - m) * (m + 1);
        ll r_t = tot % mod; int r = 0;
        while (n || m) { dn[r] = n % k, dm[r] = m % k, n /= k, m /= k, r ++; }
        memset(f, -1, sizeof f);
        ll neg = dfs(r - 1, true, true);
        cout << (r_t - neg + mod) % mod << '\n';
    }
}
```
:::
