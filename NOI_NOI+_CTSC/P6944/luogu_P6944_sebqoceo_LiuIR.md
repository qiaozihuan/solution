# [ICPC 2018 WF] Gem Island 题解

## 题目大意

有 $n$ 个人，每个人初始时有 $1$ 颗宝石。每天会随机选择一颗宝石，并将其分裂为两颗。问 $m$ 天后宝石数最多的那 $r$ 个人的宝石数之和的期望值。

$n,m,r\le500$。

## 题目解法

倘若直接按操作过程 DP 不是很好下手，于是就先分析终止状态的一些性质。

考虑记一个状态为序列 $a$，其中 $a_i$ 表示 $m$ 天后第 $i$ 个人的宝石数，然后计算能到达这一状态的操作方案数：

+ 每个人都在操作序列中出现了 $a_i-1$ 次，所以这部分的方案数是 $\binom{m}{a_1-1,a_2-1,\cdots,a_n-1}=\frac{m!}{\prod_{i=1}^n(a_i-1)!}$。

+ 若当前第 $i$ 个人有 $j$ 个宝石，那么他的其中一颗宝石分裂的方案数为 $j$。所以每个人第 $j$ 次出现在操作序列中所对应的分裂宝石的方案数为 $j$。换句话说，所有人分裂宝石的总方案数为 $\prod_{i=1}^n(a_i-1)!$。

令人惊喜的是，两者之积恰好是 $m!$。这表明每种终止状态是等概率出现的，方案数都是 $m!$。

于是只需求出每种终止状态的价值和以及方案数，把两者一除就可以得到期望。

考虑设 $f_{i,s}/g_{i,s}$ 表示 $\sum a_p=s$ 且 $a_p$ 的最大值有 $i$ 个的价值和/方案数，转移枚举 $j$ 表示给最大值中的 $j$ 个数加一，易得转移方程为

$$
(f_{i,s}+g_{i,s}\times\min(j,r))\times\binom{i}{j}\to f_{j,s+j}\\
g_{i,s}\times\binom{i}{j}\to g_{j,s+j}
$$

这样 DP 的原理就是按最终的 $a_p$ 从小到大确定，容易证明这样是不重不漏的。

时间复杂度 $O(n^2m)$。

```c++
cin >> n >> m >> k;
for (int i = 0; i <= n; i++)
{
    c[i][0] = c[i][i] = 1;
    for (int j = 1; j < i; j++)
        c[i][j] = c[i - 1][j] + c[i - 1][j - 1];
}
f[0][n] = k;
g[0][n] = 1;
for (int s = 0; s < m; s++)
    for (int i = 1; i <= n; i++)
        for (int j = 1; j <= i && s + j <= m; j++)
        {
            f[s + j][j] += (f[s][i] + g[s][i] * min(k, j)) * c[i][j];
            g[s + j][j] += g[s][i] * c[i][j];
        }
for (int i = 1; i <= n; i++)
    ans1 += f[m][i], ans2 += g[m][i];
ans = ans1 / ans2;
cout << ans;
return 0;
```

[加强版](https://loj.ac/p/3405)，$n,m,r\le1.5\times10^7$

考虑将一个数 $v$ 的贡献拆成 $\sum_{j=1}^m[v\ge j]$。那么若记 $i$ 表示 $\ge j$ 的数的个数，那么对答案的贡献为 $\min(i,r)$。据此，设 $f_{i,j}$ 表示恰有 $i$ 个数 $\ge j$ 的方案数，那么答案为 $\sum_{i=0}^n\sum_{j=1}^mf_{i,j}\min(i,r)$。

恰好就考虑二项式反演，设 $g_{i,j}$ 表示钦定有 $i$ 个数 $\ge j$ 的方案数，那么显然有

$$
f_{i,j}=\sum_{k=i}^n(-1)^{k-i}\binom{k}{i}g_{k,j}
$$

而 $g_{i,j}=\binom{n}{i}\times\binom{m-ij+n-1}{n-1}$，后面的组合数是插板法。

所以推一波式子可以得到

$$
\begin{aligned}
ans&=\sum_{i=0}^n\sum_{j=1}^mf_{i,j}\min(i,r)\\
&=\sum_{i=0}^n\min(i,r)\sum_{j=1}^m\sum_{k=i}^n(-1)^{k-i}\binom{k}{i}g_{k,j}\\
&=\sum_{i=0}^n\min(i,r)\sum_{k=i}^n(-1)^{k-i}\binom{k}{i}\sum_{j=1}^mg_{k,j}\\
\end{aligned}
$$

所以只需预处理出 $s_k=\sum_{j=1}^mg_{k,j}$ 即可，这样是 $O(n(n+m))$ 的。

考虑先枚举 $k$ 得到

$$
\begin{aligned}
ans&=\sum_{k=0}^n(-1)^ks_k\sum_{i=0}^k(-1)^i\min(i,r)\binom{k}{i}\\
&=\sum_{k=0}^n(-1)^k\binom{n}{k}\left(\sum_{j=1}^m\binom{m-kj+n-1}{n-1}\right)\left(\sum_{i=0}^k(-1)^i\min(i,r)\binom{k}{i}\right)
\end{aligned}
$$

于是考虑把 $s_k$ 改为 $\sum_{j=1}^m\binom{m-kj+n-1}{n-1}$，这可以用狄利克雷后缀和求出。

于是问题转变为求出

$$
\begin{aligned}
\sum_{i=0}^k(-1)^i\min(i,r)\binom{k}{i}&=\sum_{i=0}^k(-1)^i\binom{k}{i}\sum_{j=1}^{\min(i,r)}1\\
&=\sum_{i=0}^k\sum_{j=1}^{\min(i,r)}(-1)^i\binom{k}{i}\\
&=\sum_{j=1}^r\sum_{i=j}^k(-1)^i\binom{k}{i}
\end{aligned}
$$

手模一下就可以得出最后一步。

然后再是大力推一波式子（要用到平行求和法和上指标反转）

$$
\begin{aligned}
\sum_{j=1}^r\sum_{i=j}^k(-1)^i\binom{k}{i}&=\sum_{j=1}^r\sum_{i=j}^k(-1)^{2i}\binom{i-k-1}{i}\\
&=\sum_{j=1}^r\binom{k+1-k-1}{k}-\binom{j-k-1}{j-1}\\
&=\sum_{j=1}^r-\binom{j-k-1}{j-1}\\
&=\sum_{j=1}^r(-1)^{j}\binom{k-1}{j-1}
\end{aligned}
$$

可以发现这里和上面是类似的，用同样的方式可以推导出 $(-1)^r\binom{k-2}{r-1}$。其实上面的方法叫做杨辉三角某一行带有交错正负的部分和。

然后就可以直接计算了。

```c++
int n, m, r, tot, prime[N / 5], fac[N << 1], ifac[N << 1];
ll ans, sum[N];
bool bj[N << 1];

ll C(int n, int m){return n < m || m < 0 ? 0 : 1ll * fac[n] * ifac[m] % MOD * ifac[n - m] % MOD;}
void Init(int);

signed main()
{
    SetIO();
    cin >> n >> m >> r;
    Init(n + m);
    for (int i = 1; i <= m; i++)
        sum[i] = C(m - i + n - 1, n - 1);
    for (int i = 1; i <= tot; i++)
        for (int j = m / prime[i]; j >= 1; j--)
            sum[j] += sum[j * prime[i]];
    for (int i = 1; i <= n; i++)
    {
        sum[i] %= MOD;
        ll val = C(n, i) % MOD * sum[i] % MOD;
        if (i == 1)
            val = MOD - val;
        else if (r & 1)
            val = val * (MOD - C(i - 2, r - 1)) % MOD;
        else
            val = val * C(i - 2, r - 1) % MOD;
        if (i & 1)
            Sub(ans, val);
        else
            Add(ans, val);
    }
    cout << add(ans * Pow(C(n + m - 1, m)) % MOD, r);
    return 0;
}

void Init(int n)
{
    fac[0] = ifac[0] = 1;
    for (int i = 1; i <= n; i++)
        fac[i] = 1ll * fac[i - 1] * i % MOD;
    ifac[n] = Pow(fac[n]);
    for (int i = n; i > 1; i--)
        ifac[i - 1] = 1ll * ifac[i] * i % MOD;
    prime[++tot] = 2;
    for (int i = 3; i <= n; i += 2)if (!bj[i])
    {
        prime[++tot] = i;
        for (int j = 3 * i; j <= n; j += i + i)
            bj[j] = true;
    }
}
```
