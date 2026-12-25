# 题目解释

有 $n$ 个人，每个人的实力为 $a_{i}$。

**定义**：

- $\min_{i}$ 表示从这 $n$ 个人中选出 $k_{i}$ 个人，使得这 $k_{i}$ 个人实力值的 $\gcd =1$ 的方案数。
- $\max_{i}$ 表示从这 $n$ 个人中选出 $k_{i}$ 个人，所有方案的 $k_{i}$ 个人的 $\gcd$ 之和（如样例一第二次询问：$\gcd (8,15,12)+ \gcd (8,15,6)+ \gcd (8,12,6)+ \gcd (15,12,6)=1+1+2+3=7$）。

有 $m$ 次询问，对于每次询问，给出 $k_{i}$，要求输出 $\min_{i} \bmod p$ 和 $\max_{i} \bmod p$（及 $\min_{i}$ 和 $\max_{i}$ 都对 $p$ 取模）（~~这里空格不明显~~）。

---

# 思路

诶呀直接枚举所有子集不就行了吗，完美散花！欸？文章怎么这么长？看一眼数据范围：对于所有数据，$1\leq n,m,k_{i}\leq 2\times 10^{5}$，$1\leq a_{i}\leq 10^{6}$，$10^{7}\leq p\leq 10^{9}$，$p\in \mathbb{P}$。$n$ 有点大啊，再看一眼标签：数论，素数判断，最大公约数 gcd，**莫比乌斯反演**。

先学习一下：[莫比乌斯反演相关数论知识](https://www.bilibili.com/video/BV1Jg41157XK/?spm_id_from=333.337.search-card.all.click)。

定义：$\operatorname{cnt}[d] = \#\{i \mid d \mid a_{i}\}$（即数组中 $d$ 的倍数的个数）。

## $\gcd =1$ 的方案数

设 $F(d)= \binom{\operatorname{cnt}[d]}{k}$，
$ G(d) = \#\{ S \subseteq \{1,\dots,n\} \mid |S| = k,\ \gcd(\{a_{i} \mid i \in S\}) = d \}$。

可得：

$$
F(d) = \sum_{t=1}^{\infty} G(d \cdot t).
$$

莫比乌斯反演得（$\mu$ 是莫比乌斯函数）：

$$
G(d) = \sum_{t=1}^{\infty} \mu(t) \cdot F(d \cdot t).
$$

所以

$$
\begin{aligned}
 \min\nolimits_{k} &= G(1) \\
&= \sum_{t=1}^{\infty} \mu(t) \cdot F(t) \\
&= \sum_{t=1}^{\max a_{i}} \mu(t) \cdot \binom{\operatorname{cnt}[t]}{k}
\end{aligned}.
$$

## 所有方案的 $\gcd$ 之和

设 $ S(k) = \sum_{\substack{S \subseteq \{1,\dots,n\} \\ |S| = k}} \gcd(\{a_{i} \mid i \in S\})$。

$$
\begin{aligned}
S(k) &= \sum_{d = 1}^{\max a_{i}} d \cdot G(d) \\
&= \sum_{d = 1}^{\max a_{i}} d \sum_{t=1}^{\lfloor \max a_{i}/d \rfloor} \mu(t) \cdot F(d \cdot t)
\end{aligned}.
$$

令 $D = d \cdot t$，代入得
$$
S(k) = \sum_{D = 1}^{\max a_{i}} F(D) \sum_{d | D}^{}d \cdot \mu(\frac{D}{d}).
$$

通过狄利克雷卷积或 Möbius 反演证明（$\varphi$ 是欧拉函数）：

$$
\sum_{d | n}^{}d \cdot \mu(\frac{n}{d}) = \varphi(n).
$$

所以

$$
\max\nolimits_{k} = \sum_{D = 1}^{\max a_{i}} \varphi(D) \cdot \binom{\operatorname{cnt}[D]}{k}.
$$

## 观察

发现我们可以得到两个很像的等式：

$$
\min\nolimits_{k} = \sum_{d=1}^{\max a_{i}} \mu(d) \cdot \binom{\operatorname{cnt}[d]}{k}.
$$

$$
\max\nolimits_{k} = \sum_{d = 1}^{\max a_{i}} \varphi(d) \cdot \binom{\operatorname{cnt}[d]}{k}.
$$

我们可以很容易得知道：如果预先知道每个 $d$ 对应的 $\operatorname{cnt}[d]$，那么对于每个 $k$，答案就是对所有 $d$ 的加权组合数求和。

## 计算思路

直接对每个 $k$ 枚举 $d$ 是 $O( \max a_{i} \cdot n)$，太大了。

因此，我们考虑反向思维（遍历因子 $d$）：我们只需要对每个 $d$，把它对 $k=1,2,\dots,\operatorname{cnt}[d]$ 的贡献累加到答案数组上中。

## 处理

### 处理 $\operatorname{cnt}$

我们需要知道每个 $d$ 能被多少个 $a_{i}$ 整除。有两种方法：

方法一，直接倍数累加（埃氏筛风格）：开数组 $\operatorname{freq}[x]$ 记录数值 $x$ 出现的次数。对于每个 $d$，先让 $\operatorname{cnt}[d] = 0$，然后累加。

方法二，利用素数做狄利克雷后缀：先筛出所有素数，然后对每个素数 $p$，从大到小枚举倍数，将 $\operatorname{cnt}[j]$ 累加到 $\operatorname{cnt}[j/p]$。

### 处理组合数

因为 $p$ 是质数且 $p>n$，所以对于任意 $i \le n$，$i$ 模 $p$ 不为 $0$，阶乘 $i! \not\equiv 0 \pmod{p}$，因此阶乘的逆元存在。

预处理：

- $\operatorname{fac}[i] = i! \bmod p$
- $\operatorname{inv}[i] = (i!)^{-1} \bmod p$，通过费马小定理和快速幂计算最后一个，然后递推。

所以 $\binom{c}{k} = \operatorname{fac}[c] \cdot \operatorname{inv}[k] \cdot \operatorname{inv}[c-k] \bmod p$。

## 累加答案并回答

这里没有什么可说的。

注意：**$\mu(d)$ 可能为负，累加时需处理**。

## 代码 + 声明

:::::success[AC Code]

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;
#define INF 1000000

const int N = 2e5 + 5, M = 1e6 + 5;
ll n, m, MOD, x, k;
ll pri[78500], tot;
ll mu[M], fac[M], inv[M];
ll phi[M], cnt[M];
ll res1[N], res2[N];
bool vis[M];

inline ll add(ll x, ll y) {
    x += y;
    if (x >= MOD) x -= MOD;
    if (x < 0) x += MOD;
    return x;
}

inline ll fast_pow(ll a, ll b) {
    ll res = 1;
    while (b) {
        if (b & 1) res = res * a % MOD;
        a = a * a % MOD;
        b >>= 1;
    }
    return res;
}

inline void init() {
    mu[1] = phi[1] = 1;
    fac[0] = fac[1] = inv[0] = 1;

    for (int i = 2; i <= INF; i++) {
        fac[i] = fac[i - 1] * i % MOD;
        if (!vis[i]) {
            pri[++tot] = i;
            mu[i] = -1;
            phi[i] = i - 1;
        }
        for (int j = 1; j <= tot && i * pri[j] <= INF; j++) {
            vis[i * pri[j]] = 1;
            if (!(i % pri[j])) {
                phi[i * pri[j]] = phi[i] * pri[j] % MOD;
                continue;
            }
            phi[i * pri[j]] = phi[i] * (pri[j] - 1) % MOD;
            mu[i * pri[j]] = -mu[i];
        }
    }

    inv[INF] = fast_pow(fac[INF], MOD - 2);
    for (int i = INF - 1; i >= 1; i--) {
        inv[i] = inv[i + 1] * (i + 1) % MOD;
    }
}

inline ll C(ll n, ll m) {
    if (n < 0 || m < 0 || n < m) return 0;
    return fac[n] * inv[m] % MOD * inv[n - m] % MOD;
}

int main() {
    ios::sync_with_stdio(0);
    cin.tie(0), cout.tie(0);

    cin >> n >> m >> MOD;
    init();

    for (int i = 1; i <= n; i++) {
        cin >> x;
        cnt[x]++;
    }

    for (int i = 1; i <= tot; i++) {
        for (int j = INF / pri[i]; j >= 1; j--) {
            cnt[j] += cnt[j * pri[i]];
        }
    }

    for (int T = 1; T <= INF; T++) {
        for (int i = 1; i <= cnt[T]; i++) {
            res1[i] = add(res1[i], mu[T] * C(cnt[T], i));
            res2[i] = add(res2[i], C(cnt[T], i) * phi[T] % MOD);
        }
    }

    while (m--) {
        cin >> k;
        cout << res1[k] << " " << res2[k] << "\n";
    }

    return 0;
}
```

::::info[关于 `inline`]

突然发现 `inline` 真的有用，本来 TLE on #12、#29，用了之后满分。

之后查阅资料 发现：

`inline` 修饰符，表示为内联函数。栈空间就是指放置程序的局部数据（也就是函数内数据）的内存空间。内联是以代码膨胀（复制）为代价，仅仅省去了函数调用的开销，从而提高函数的执行效率。 如果执行函数体内代码的时间，相比于函数调用的开销较大，那么效率的收获会很少。（摘自 [C++ 中的 inline 用法 | 菜鸟教程](https://www.runoob.com/w3cnote/cpp-inline-usage.html)，不对菜鸟教程最后说原文是在 [C++ 中的 inline 用法 - Boblim - 博客园](https://www.cnblogs.com/fnlingnzb-learner/p/6423917.html)。~~管理员大人，这种情况该说摘自哪里。~~）
::::
:::::

::::info[AI 使用说明]
本题解在写作完成后使用 DeepSeek 进行了润色，代码也经 DeepSeek 规范、美化，保在文章中的贡献 **不低于**  DeepDeek 的贡献。
::::
