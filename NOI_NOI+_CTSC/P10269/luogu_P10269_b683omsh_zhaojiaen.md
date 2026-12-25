# P10269 实力派

题目描述：[P10269 实力派](https://www.luogu.com.cn/problem/P10269)

## 题目简述

给定 $n$ 个整数组成的序列 $a$ 和 $m$ 次询问。每次询问给定一个整数 $k$，要求从 $n$ 个数中选出 $k$ 个数，回答以下两个问题：

1.**最低实力**：选出的 $k$ 个数 $\gcd=1$ 的方案数。

2.**最高实力**：所有选出 $k$ 个数的方案中，$\gcd$ 的总和。

最后答案对质数 $p$ 取模。数据范围：$n, m \le 2 \times 10^5$，$a_i \le 10^6$。

## 推导过程

当你看到题目要求 $\gcd$ 恰好等于某个值时，应该立刻想到**莫比乌斯反演**，然后我们发现直接计算 $\gcd=d$ 很难，但是计算 $\gcd$ 是 $d$ 的倍数极其简单。

只要数组里那些本身就是 $d$ 倍数的数，随便选 $k$ 个，它们的 $\gcd$ 一定是 $d$ 的倍数。

符合**莫比乌斯反演**的基本要求，可以尝试解决。

具体的，我们设 $V = \max(a_i)$。

首先统计序列中每个数的出现次数。

定义 $cnt_d$ 为序列 $a$ 中 $d$ 的倍数的个数。这可以通过调和级数枚举在 $O(V \ln V)$ 的时间内求出。

我们定义两个函数：
* 目标函数 $f(d)$：选出的 $k$ 个数，其 $\gcd$ 恰好为 $d$ 的方案数。
* 辅助函数 $g(d)$：选出的 $k$ 个数，其 $\gcd$ 是 $d$ 的倍数 的方案数。
  
对于 $g(d)$，既然 $\gcd$ 是 $d$ 的倍数，说明选出的 $k$ 个数每一个都必须是 $d$ 的倍数。这就变成了从 $cnt_d$ 个数中选 $k$ 个的组合问题：

$$g(d) = \binom{cnt_d}{k}$$

根据我们的函数定义，$g(d)$ 和 $f(d)$ 有以下关系：

$$g(d) = \sum_{d|T} f(T)$$

符合**莫比乌斯反演的倍数形式**的要求，可以进行变换：

$$f(d) = \sum_{d|T} \mu\left(\frac{T}{d}\right) g(T) = \sum_{d|T} \mu\left(\frac{T}{d}\right) \binom{cnt_T}{k}$$

题目要求 $\gcd=1$ 的方案数，即求 $f(1)$。代入上式：

$$Min = f(1) = \sum_{T=1}^{V} \mu(T) \binom{cnt_T}{k}$$

**最低实力**就求出来了。

现在我们考虑怎么求**最高实力**：

题目要求所有方案的 $\gcd$ 之和，即 $\sum_{d=1}^{V} d \cdot f(d)$。

如果直接按这个公式算，需要先算出每一个 $f(d)$。算一个 $f(d)$ 就要遍历一次倍数，复杂度太高。

在莫比乌斯反演中我们常常用到**交换求和顺序**这个技巧，这里我们同样适用这个技巧。

将 $f(d)$ 展开：

$$Max = \sum_{d=1}^{V} d \sum_{d|T} \mu\left(\frac{T}{d}\right) \binom{cnt_T}{k}$$

交换求和顺序，先枚举 $T$，再枚举 $T$ 的约数 $d$：

$$Max = \sum_{T=1}^{V} \binom{cnt_T}{k} \sum_{d|T} d \cdot \mu\left(\frac{T}{d}\right)$$

观察内部求和式 $\sum_{d|T} d \cdot \mu\left(\frac{T}{d}\right)$，这是狄利克雷卷积形式 $Id * \mu$。我们可以惊奇的发现这是欧拉函数，即 $Id * \mu = \varphi$ ~~（但凡学过狄利克雷卷积的都知道吧）~~。

因此公式化简为：

$$Max = \sum_{T=1}^{V} \varphi(T) \binom{cnt_T}{k}$$

**最高实力**也求出来了。

但是我们发现即使这样经过 $m$ 组询问复杂度也至少是 $O(mV)$ 的。这同样是不能接受的。

我们考虑怎么优化查询。

观察 $Min$ 和 $Max$ 的最终公式：

$$Min = \sum_{T=1}^{V} \mu(T) \binom{cnt_T}{k}, \quad Max = \sum_{T=1}^{V} \varphi(T) \binom{cnt_T}{k}$$

我们发现，虽然 $T$ 的取值范围是 $1 \sim 10^6$，但 $cnt_T$（即 $T$ 的倍数个数）的取值范围仅为 $0 \sim n$。

很多不同的 $T$ 会对应同一个 $cnt_T$ 值。对于相同的 $cnt_T$ 值，它们的组合数 $\binom{cnt_T}{k}$ 是完全一样的，可以提取公因式。

我们可以预处理两个数组 $summiu$ 和 $sumphi$：

* $summiu[x] = \sum_{cnt_T=x} \mu(T)$
* $sumphi[x] = \sum_{cnt_T=x} \varphi(T)$

代表所有满足 $cnt_T = x$ 的 $\mu(T)$、 $\varphi(T)$ 之和。

这样，求和公式就从枚举 $T$ 转化为了枚举 $cnt$ 的值 $x$：

$$Min = \sum_{x=k}^{n} sum\_mu[x] \cdot \binom{x}{k}$$
$$Max = \sum_{x=k}^{n} sum\_phi[x] \cdot \binom{x}{k}$$
  
因为 $cnt_T$ 代表的是 $n$ 个数中有多少个是 $T$ 的倍数，这个数量不可能超过总人数 $n$。因此 $x$ 的枚举范围是 $0 \sim n$。

同时，当 $x < k$ 时，$\binom{x}{k} = 0$，所以我们只需要从 $k$ 开始枚举。

这样我们就处理完了。

## 时间复杂度分析

虽然明面上我们的最差复杂度仍然是 $O(nm)$ 级别的，但是我们可以发现循环是从 $k$ 开始到 $n$ 结束。当 $k$ 较大时，循环次数极少。并且实质上，只有当某个数值 $x$ 确实是某个 $cnt_i$ 的取值时，$summiu[x]$ 才不为 $0$。在值域 $V$ 中，不同的 $cnt_i$ 取值个数远小于 $n$。

## 说明

* 注意预处理阶乘和进行乘法计算的时候可能会溢出。
* 注意对 $\mu$ 值为负时求和取模要先加上模数再取模。

## 参考代码

```cpp
#include <bits/stdc++.h>

#define ll long long 

using namespace std;

const int MAX = 1e6 + 10;
const int N = 2e5 + 10;

int n, m, p;

int a[N], maxa;

int prime[MAX], sub;
bool isprime[MAX];
int miu[MAX], phi[MAX];
int fact[MAX], infact[MAX];
int bucket[MAX], cnt[MAX];
int sumphi[MAX], summiu[MAX];

inline void init(int limit, int mod)
{
    fill(isprime + 1, isprime + 1 + limit, true);

    miu[1] = phi[1] = 1;

    for (int i = 2; i <= limit; ++i)
    {
        if (isprime[i]) { prime[++sub] = i; miu[i] = -1; phi[i] = i - 1; }

        for (int j = 1; j <= sub && i * prime[j] <= limit; ++j)
        {
            isprime[i * prime[j]] = false;

            if (i % prime[j] == 0)
            {
                miu[i * prime[j]] = 0;
                phi[i * prime[j]] = phi[i] * prime[j];
                break;
            }
            else
            {
                miu[i * prime[j]] = -miu[i];
                phi[i * prime[j]] = phi[i] * (prime[j] - 1);
            }
        }
    }
}

inline int qmi(int a, int b, int mod)
{
    int res = 1;

    while (b)
    {
        if (b & 1) res = (ll)res * a % mod;
        a = (ll)a * a % mod;
        b >>= 1;
    }

    return res;
}

inline void initfact(int limit, int mod)
{
    fact[0] = infact[0] = 1;

    for (int i = 1; i <= n; ++i)
    {
        fact[i] = (ll)fact[i - 1] * i % mod;
        infact[i] = (ll)infact[i - 1] * qmi(i, mod - 2, mod) % mod;
    }
}

inline int C(int n, int m, int mod)
{
    if (m < 0 || m > n) return 0;
    int res = (ll)fact[n] * infact[m] % mod * infact[n - m] % mod;
    return res;
}

int main()
{
    scanf("%d %d %d", &n, &m, &p);

    for (int i = 1; i <= n; ++i)
    {
        scanf("%d", &a[i]);
        maxa = max(maxa, a[i]);
        bucket[a[i]]++;
    }

    init(maxa, p); initfact(maxa, p);

    for (int i = 1; i <= maxa; ++i)
    {
        for (int j = i; j <= maxa; j += i)
        {
            cnt[i] += bucket[j];
        }
    }

    for (int v = 1; v <= maxa; ++v)
    {
        if (cnt[v] == 0) continue;

        sumphi[cnt[v]] = (sumphi[cnt[v]] + phi[v]) % p;
        summiu[cnt[v]] = (summiu[cnt[v]] + miu[v] + p) % p;
    }

    vector <int> val;

    for (int x = 1; x <= n; ++x)
    {
        if (sumphi[x] || summiu[x]) val.emplace_back(x);
    }

    for (int i = 1; i <= m; ++i)
    {
        int k; scanf("%d", &k);
        int maxans = 0, minans = 0;

        for (auto x : val)
        {
            if (x < k) continue;
            ll common = C(x, k, p);
            minans = (ll)(minans + (ll)summiu[x] * common % p) % p;
            maxans = (ll)(maxans + (ll)sumphi[x] * common % p) % p;
        }

        printf("%d %d\n", minans, maxans);
    }

    return 0;
}
```
