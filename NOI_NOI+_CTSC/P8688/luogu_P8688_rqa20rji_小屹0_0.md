# P8688

## 前言

[题目传送门](https://www.luogu.com.cn/problem/P8688)

一道不错的题目，Lucas 定理的壳子，幕后其实是数位 dp。

## 转化（Lucas 定理）

不妨把题目中的 $n,m,i,j$ 分贝用 $N, M, n, m$ 替代。

把 $N,M,n,m$ 用 $k$ 进制表示，设 $N=(N_1 N_2 N_3 \cdots N_l)_k$，$M=(M_1 M_2 M_3 \cdots M_l)_k$，依此类推。

原命题等价于 $k \mid C_{n_1}^{m_1}C_{n_2}^{m_2} \cdots C_{n_l}^{m_l}$

注意到 $n_1, n_2, \cdot ,n_l, m_1, m_2, \cdot ,m_l \leq k$，即若 $n_i \geq m_i$ 则 $k \nmid C_{n_i}^{m_i}$。则原命题转化为存在 $n_i > m_i$ 的方案数，考虑问题的反面即可。

## 动态规划

当填完第 $i$ 位 $N,M$ 对 $n,m$ 还有限制，则说明 $i - 1$ 位的时候也有限制，即：$f_{i,1,1}=f_{i-1,1,1} \times [N_i \geq M_i]$。

当填完第 $i$ 位 $N$ 对 $n$ 还有限制，则说明 $i - 1$ 位的时候 $N$ 对 $n$ 也有限制，$M$ 对 $m$ 可能有限制，即：$f_{i,1,0}=\sum\limits_{m=0}^{k-1} f_{i-1,1,0} \times [N_i \geq m] + \sum\limits_{m=0}^{M_i-1}f_{i-1,1,1} \times [N_i \geq m] = f_{i-1,1,0}(N_i+1) + f_{i-1,1,1} \min(N_i + 1, M_i)$。

当填完第 $i$ 位 $M$ 对 $m$ 还有限制，则说明 $i - 1$ 位的时候 $M$ 对 $m$ 也有限制，$N$ 对 $n$ 可能有限制，即：$f_{i,0,1}=\sum\limits_{n=0}^{k-1}f_{i-1,0,1} \times [n \geq M_i] + \sum\limits_{n=0}^{N_i-1} f_{i-1,1,1} \times [n \geq M_i] = f_{i-1,0,1}(k-M_i) + f_{i-1,1,1} \max(N_i - M_i, 0)$。

当填完第 $i$ 位没有限制，则说明 $i - 1$ 位的时候 $M$ 对 $m$ 可能有限制，$N$ 对 $n$ 可能有限制，即：$f_{i,0,0}=\sum\limits_{n=0}^{k-1}\sum\limits_{m=0}^{k-1}f_{i-1,0,0} \times [n \geq m] + \sum\limits_{n=0}^{N_i-1}\sum\limits_{m=0}^{k-1}f_{i-1,1,0} \times [n \geq m] + \sum\limits_{n=0}^{k-1}\sum\limits_{m=0}^{M_i-1}f_{i-1,0,1} \times [n \geq m] + \sum\limits_{n=0}^{N_i-1} \sum\limits_{m=0}^{M_i-1} f_{i-1,1,1} \times [n \geq m]$。

:::info[注意]
不要将此处的 $n, m$ 与题目的 $n, m$ 混淆。
:::

注意到最后一个式子的形式不好化简。

设 $c(i, j)$ 表示 $\sum\limits_{x=0}^{i-1} \sum\limits_{y=0}^{j-1} [x \geq y]$。

如果 $j \leq i$，则 $c(i, j) = \sum\limits_{t=0}^{j-1} i-t = ij - \frac{j(j-1)}{2}$。

否则 $c(i, j) = \frac{n(n+1)}{2}$。

那就好算了，$f_{i,0,0}=f_{i-1,0,0} c(k, k) + f_{i-1,1,0} c(N_i, k) + f_{i-1,0,1} c(k, M_i) + f_{i-1,1,1} c(N_i, M_i)$。

## 细节

注意初始化。

记得将 $M$ 赋值为 $\min (N,M)$。

全部的情况数量为 $NM-\frac{M(M+1)}{2}$。

开 `__int128`。

## 代码

```cpp
#include <bits/stdc++.h>
using namespace std;

#define int __int128
const int mod = 1e9 + 7;

int n, m, k;
int dp[105][2][2];

int func(int a, int b)
{
    if (a % 2 == 0)
        a /= 2;
    else
        b /= 2;
    a %= mod, b %= mod;
    return a * b % mod;
}

int c(int x, int y)
{
    if (x >= y)
        return ((x * y % mod - func(y, y - 1) % mod) % mod + mod) % mod;
    return func(x, x + 1) % mod;
}

void please_ac()
{
    long long _;
    cin >> _;
    n = _;
    cin >> _;
    m = _;

    m = min(n, m);

    vector<int> N, M;
    int tn = n, tm = m;
    while (tn)
        N.push_back(tn % k), tn /= k;
    while (tm)
        M.push_back(tm % k), tm /= k;

    while (N.size() < M.size())
        N.push_back(0);
    while (M.size() < N.size())
        M.push_back(0);
    N.push_back(0), M.push_back(0);
    reverse(N.begin(), N.end());
    reverse(M.begin(), M.end());

    int l = N.size() - 1;
    memset(dp, 0, sizeof dp);

    dp[0][1][1] = 1;
    for (int i = 1; i <= l; i++)
    {
        if (N[i] >= M[i])
            dp[i][1][1] = (dp[i][1][1] + dp[i - 1][1][1]) % mod;

        dp[i][1][0] = (dp[i][1][0] + 1ll * dp[i - 1][1][0] * (N[i] + 1) % mod) % mod;
        dp[i][1][0] = (dp[i][1][0] + 1ll * dp[i - 1][1][1] * min(N[i] + 1, M[i]) % mod) % mod;

        dp[i][0][1] = (dp[i][0][1] + 1ll * dp[i - 1][0][1] * (k - M[i]) % mod) % mod;
        if (N[i] >= M[i])
            dp[i][0][1] = (dp[i][0][1] + 1ll * dp[i - 1][1][1] * (N[i] - M[i]) % mod) % mod;

        dp[i][0][0] = (dp[i][0][0] + 1ll * dp[i - 1][1][1] * c(N[i], M[i]) % mod) % mod;
        dp[i][0][0] = (dp[i][0][0] + 1ll * dp[i - 1][1][0] * c(N[i], k) % mod) % mod;
        dp[i][0][0] = (dp[i][0][0] + 1ll * dp[i - 1][0][1] * c(k, M[i]) % mod) % mod;
        dp[i][0][0] = (dp[i][0][0] + 1ll * dp[i - 1][0][0] * c(k, k) % mod) % mod;
    }

    int all = ((1ll * (n + 1) * (m + 1) % mod - func(m, m + 1) % mod) % mod + mod) % mod;
    int nok = ((dp[l][0][0] + dp[l][0][1]) % mod + (dp[l][1][0] + dp[l][1][1]) % mod) % mod;

    cout << (long long)(((all - nok) % mod + mod) % mod) << "\n";
}

signed main()
{
    ios::sync_with_stdio(0);
    cin.tie(0), cout.tie(0);

    long long T_T = 1, _;
    cin >> T_T >> _;
    k = _;
    while (T_T--)
        please_ac();
}
```
