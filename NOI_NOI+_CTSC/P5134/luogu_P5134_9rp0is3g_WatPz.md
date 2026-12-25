#### 题意理解和简单推理
碰到这种计数题，我们都要好好研究它的条件

观察题目给出的这个公式 $\frac{A}{K^{i}}-\left\lfloor  \frac{A}{K^{i}}  \right\rfloor>\frac{A}{K^{N}}$

不难发现可以在 $K$ 进制视角下观察，此时转化为 $(A\%K^{i})K^{N-i}>A$

在草稿纸上简单画一下，我们发现，对于一个考虑进制位取 $0,1,2,\cdots,N$ 的 $K$ 进制数 $\overline{abcd\dots}$

我们有 $\overline{abcd\dots}<\overline{cd\dots 0},\overline{abcd}<\overline{d\dots 00},\dots$ 均成立

转换一下变成 $a=0$，且字符串 $bcde\dots$ 的所有后缀 $i$ $(i>2)$ 的字典序均大于字符串本身

也就是说，字符串的后缀 $1$ 是字典序最小的，这种字符串被称为 **Lyndon 串**
#### 分析
不妨先 **手玩** 几个 **Lyndon 串** 观察一下（也可以写个暴搜找几个）

我们发现，**Lyndon 串** 不可以存在 **周期**，这是因为如果存在一个 **周期**，必然有一个后缀也是其前缀，此时该后缀的字典序更小了

---

注意：这里的 **周期** 指的是，字符串 $s$ 可由字符串 $t$ 重复拼接 $k$ 恰好得到，不是 Border 理论的周期

比如 $ababa$，在 Border 理论中我们认为它存在周期 $4$

但在这里不存在周期 $d$ 满足 $d|n,d<n$ 且 $t=s[1\dots d]\implies s=\underbrace{t+t+\dots+t}_{n/d\text{个}t}$

我们定义不存在周期的字符串为 Primitive Word，下称 **本原串**

容易发现，对于一个 **本原串**，比如 $abcabd$，他的所有循环节 $abcabd,bcabda,cabdab,abdabc,bdabca,dabcab$ 中，有且仅有一个 **Lyndon 串**

---

这并不是一个巧合，事实上我们可以发现，假设 **本原串** 中最小的字符为 $x$，如果它要成为 **Lyndon 串**，那 $x$ 必须是处于开头位置的，不然某个以 $x$ 开头的后缀字典序会更小

对于所有 $x$ 开头的循环节，我们令第二个字符取最小，道理同上

又因为 **本原串** 无周期，最终找到的那个循环节是唯一的
#### 本原串的计算，本原串与 Lyndon 串的关系
根据上述分析，我们很容易得出结论：

一个长度为 $N$ 的本原串，循环节中有且仅有一个长度为 $N$ 的 **Lyndon 串**

---

我们定义 $P_{K}(N)$ 表示，字符范围取 $[1,K]$ 时，长度为 $N$ 的 **本原串** 数量

定义 $L_{K}(N)$ 表示，字符范围取 $[1,K]$ 时，长度为 $N$ 的 **Lyndon 串** 数量

显然有 $\frac{1}{N} P_{K}(N)=L_{K}(N)$

题目要求的就是 $L_{K}(N)$ 在模 $1e9+7$ 意义下的值，我们算 $P_{K}(N)$ 即可

---

由于本原串是无周期串，任何一个有周期串必定是至少两个本原串拼接得到的

我们得到 $K^{N}=\sum\limits_{d|N}P_{K}(d)$

接下来的计算就很简单了，我们只需要反演上述式子即可

---

其他几篇题解在这里选择的方法是将 $d=N$ 的部分提取出来

得到 $P_{K}(N)=K^{N}-\sum\limits_{d|N \cap d\neq N}P_{K}(d)$，可 $dp$ 递推解决

---

我们也可以莫比乌斯反演，得到 $P_{K}(N)=\sum\limits_{d|N}\mu(N/d)K^{d}=\sum\limits_{x|d}\mu(x)K^{N/x}$

考虑到 $\mu(x)\in \{ 1,-1 \}$ 的才有贡献，可将 $N$ 质因数分解 $N=p_{1}^{e_{1}}p_{2}^{e_{2}}\dots$

我们只取质数构成的集合 $\{ p_{1},p_{2},\dots \}$，然后 dfs 枚举 $e_{i}\in \{ 0,1 \}$ 的情况

即可不重不漏算出所有有贡献的 $x=N/d$

#### 具体实现
想必看完上述内容，你已经理解了整个计算流程，接下来就是代码实现了

这里质因数分解我用了欧拉筛，直接 $O(\sqrt{ N })$ 预处理也是可行的

```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;

const int X = 100000;
int mpf[X + 10], pnxt[X + 10];
vector<int> primes;
int EulerSieve = [](int n)
{
    for (int i = 2; i <= n; ++i)
    {
        if (!mpf[i])
        {
            primes.emplace_back(i);

            mpf[i] = i;
            pnxt[i] = 1;
        }

        for (int &p : primes)
        {
            if (i * p > n) break;
            mpf[i * p] = p;

            if (mpf[i] == p)
            {
                pnxt[i * p] = pnxt[i];
                break;
            }

            pnxt[i * p] = i;
        }
    }

    return 0;
}(X);

vector<int> getFactors(ll x)
{
    vector<int> fac;
    fac.reserve(11);

    for (auto d : primes)
    {
        if (x % d == 0)
        {
            while (x % d == 0)
                x /= d;
            fac.emplace_back(d);
        }

        if (x <= X) break;
    }

    if (x > X)
        fac.emplace_back(x);
    else
        while (x > 1)
        {
            fac.emplace_back(mpf[x]);
            x = pnxt[x];
        }

    return fac;
}

constexpr ll MOD = 1000000007;
ll qpow(ll x, ll p)
{
    ll r = 1;
    for (; p; p >>= 1, x = x * x % MOD)
        if (p & 1) r = r * x % MOD;
    return r;
}

int main()
{
    ios::sync_with_stdio(0), cin.tie(0);

    ll n, k;
    cin >> n >> k;

    auto ds = getFactors(n);
    int dsz = ds.size();

    ll cur = 1;
    int ng = 0;

    ll ans = 0;
    auto dfs = [&](auto &self, int u) -> void
    {
        if (u == dsz)
        {
            if (ng)
            {
                ans = ans + (MOD - qpow(k, n / cur));
                if (ans >= MOD) ans -= MOD;
            }
            else
            {
                ans = ans + qpow(k, n / cur);
                if (ans >= MOD) ans -= MOD;
            }

            return;
        }

        self(self, u + 1);

        cur *= ds[u];
        ng ^= 1;
        self(self, u + 1);
        cur /= ds[u];
        ng ^= 1;
    };
    dfs(dfs, 0);

    cout << ans * qpow(n, MOD - 2) % MOD << "\n";
    return 0;
}
```
