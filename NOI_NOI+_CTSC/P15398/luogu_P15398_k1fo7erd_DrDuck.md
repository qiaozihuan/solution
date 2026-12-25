借鉴了一下其它题解，希望能讲通俗详细一点，~~像我这样的蒟蒻能看懂~~。

先推柿子。

$$
f(n,m) = \sum_{i_1=1}^m \sum_{i_2=1}^m \dots \sum_{i_n=1}^m \gcd(i_1,i_2,\dots,i_n)^2
$$

典中典之看到 $\gcd$ 就设 $d = \gcd(i_1,i_2,\dots,i_n)$：

$$
f(n,m) = \sum_{d=1}^m d^2\sum_{i_1=1}^m \sum_{i_2=1}^m \dots \sum_{i_n=1}^m [\gcd(i_1,i_2,\dots,i_n)=d]
$$

所有 $i$ 同除以 $d$（本质上是只枚举 $d$ 的倍数作为 $i$，但是我觉得叫“除以”比较形象）：

$$
f(n,m) = \sum_{d=1}^{m} d^2\sum_{i_1=1}^{\lfloor \frac{m}{d} \rfloor} \sum_{i_2=1}^{\lfloor \frac{m}{d} \rfloor} \dots \sum_{i_n=1}^{\lfloor \frac{m}{d} \rfloor} [\gcd(i_1,i_2,\dots,i_n)=1]
$$

莫比乌斯反演：

$$
f(n,m) = \sum_{d=1}^{m} d^2\sum_{i_1=1}^{\lfloor \frac{m}{d} \rfloor} \sum_{i_2=1}^{\lfloor \frac{m}{d} \rfloor} \dots \sum_{i_n=1}^{\lfloor \frac{m}{d} \rfloor} \sum_{x | \gcd(i_1,i_2,\dots,i_n)} \mu(x)
$$

所有 $i$ 同时除以 $x$：

$$
f(n,m) = \sum_{d=1}^{m} d^2 \sum_{x=1}^{\lfloor \frac{m}{d} \rfloor} \mu(x) \sum_{i_1=1}^{\lfloor \frac{m}{dx} \rfloor} \sum_{i_2=1}^{\lfloor \frac{m}{dx} \rfloor} \dots \sum_{i_n=1}^{\lfloor \frac{m}{dx} \rfloor} 1
\\
=\sum_{d=1}^{m} d^2 \sum_{x=1}^{\lfloor \frac{m}{d} \rfloor} \mu(x) \lfloor \frac{m}{dx} \rfloor^n
$$
这个 $dx$ 看着很烦，我们令 $T = dx$，把 $x$ 带掉（这样会产生狄利克雷卷积）：

$$
f(n,m) =\sum_{d=1}^{m} d^2 \sum_{d | T} \mu(\frac{T}{d}) \lfloor \frac{m}{T} \rfloor^n
\\
=\sum_{T=1}^{m} \lfloor \frac{m}{T} \rfloor^n \sum_{d | T} d^2 \mu(\frac{T}{d}) 
$$

这样我们就可以求单个 $f(n,m)$ 了，但是题目要对所有 $1 \le i \le m$ 求 $f(n,i)$，怎么办呢？

~~注意到题目名字里有差分~~，往差分方向想，我们试试看计算 $f(n,m) - f(n,m-1)$ 会得到什么：

$$
f(n,m) - f(n,m-1) = \sum_{T=1}^{m} \lfloor \frac{m}{T} \rfloor^n \sum_{d | T} d^2 \mu(\frac{T}{d})  - \sum_{T=1}^{m - 1} \lfloor \frac{m - 1}{T} \rfloor^n \sum_{d | T} d^2 \mu(\frac{T}{d}) 
\\
= \sum_{T=1}^{m} \lfloor \frac{m}{T} \rfloor^n \sum_{d | T} d^2 \mu(\frac{T}{d})  - \sum_{T=1}^{m } \lfloor \frac{m - 1}{T} \rfloor^n \sum_{d | T} d^2 \mu(\frac{T}{d}) 
\\
= \sum_{T=1}^{m} (\lfloor \frac{m}{T} \rfloor^n - \lfloor \frac{m - 1}{T} \rfloor^n) \sum_{d | T} d^2 \mu(\frac{T}{d})
\\
= \sum_{T=1}^{m} (\lfloor \frac{m}{T} \rfloor^n - \lfloor \frac{m - 1}{T} \rfloor^n) \sum_{d | T} d^2 \mu(\frac{T}{d})
$$

设 $h(T) = \sum_{d | T} d^2 \mu(\frac{T}{d})$，这是一个狄利克雷卷积，我们发现 $\operatorname{Id}_2(n), \mu(n)$ 这两个函数都是积性函数，两个积性函数的狄利克雷卷积还是积性函数，所以 $h(T)$ 是一个积性函数。现在还不好处理，我们先把它放一放。

$\frac{m}{T}$ 看着很不爽，我们令 $t = \frac{m}{T}$，则：

$$
f(n,m) - f(n,m-1) = \sum_{t | m} (t^n - (t-1)^n) h(\frac{m}{t})
$$

非常 OK 啊，现在变量就一个 $t$，还没有烦人的下取整，更重要的是，这是一个**狄利克雷卷积**的形式。

我们发现这是一个非积性函数和一个积性函数卷在一起，我们要快速求和。

非积性函数 $g(t) = t^n - (t-1)^n$ 可以预处理。每次都快速幂太慢了，注意到指数函数是积性函数，可以先筛出 $t^n$ 再作差。

我们把这个模型抽出来。设非积性函数为 $g$，积性函数为 $h$。

如果 $h(n) = 1$ 我们发现这就是[【模板】Dirichlet 前缀和](https://www.luogu.com.cn/problem/P5495)。可惜它不是。我们需要将这道题进行推广。

想一想我们当时是怎么做这道题的：我们将质因子分解后做高维前缀和。那么这道题我们能不能采取相似的套路呢？

我们尝试把积性函数 $h$ 拆成多个质数分量的狄利克雷卷积：

$$
h = h_{p_1} \ast h_{p_2} \ast \dots
$$

其中 $p_1,p_2,\dots$ 都是质数，$h_{p}$ 只在自变量为 $p^k$ 时才有值，其值等于 $h(p^k)$。

肯定有人会问：这个有什么用？往下看：

$$
g \ast h = g \ast h_{p_1} \ast h_{p_2} \ast \dots
$$

意味着，我们可以先让 $g$ 和 $h_{p_1}$ 卷，再和 $h_{p_2}$ 卷，以此类推，这样我可以放心地对于每个质数单独考虑了。

根据定义：

$$
h(p^k) = \sum_{i=0}^k  p^{2i} \mu(p^{k-i})
$$

根据莫比乌斯函数的性质，$\mu(p^{k-i})$ 当 $i = k$ 时为 $1$，当 $i = k - 1$ 时为 $-1$，其余时候都为 $0$。因此原函数可化为：

$$
h(p^k) = p^{2k} - p^{2k-2}
$$

~~是不是爽飞了？~~

现在我们什么都有了，就差卷了。

由于我们不知道 $k$ 是多少，在[【模板】Dirichlet 前缀和](https://www.luogu.com.cn/problem/P5495)的基础上，我们在内层加一层循环枚举这个次数 $k$。然后两个函数卷就好了。具体看代码。

时间复杂度 $O(m \log \log m)$。证明移步其它题解，~~绝对不是我不会证~~。

:::success[CODE]
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int mod = 998244353, MOD = 1e+9 + 7, maxn = 2e+7 + 7;
int n, m, tot;
int p[maxn], g[maxn], f[maxn];
bool vis[maxn];
inline int qpow(int x, int y) {
    int res = 1;
    while (y) {
        if (y & 1) res = res * x % mod;
        x = x * x % mod;
        y >>= 1;
    }
    return res;
}
signed main() {
    ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
    cin >> n >> m;
    g[1] = 1;
    for (int i = 2; i <= m; i++) {
        if (!vis[i]) {
            p[++tot] = i;
            g[i] = qpow(i, n);
        }
        for (int j = 1; j <= tot && i * p[j] <= m; j++) {
            vis[i * p[j]] = 1;
            g[i * p[j]] = g[i] * g[p[j]] % mod;
            if (i % p[j] == 0) break;
        }
    }
    for (int i = m; i; i--) g[i] = (g[i] - g[i - 1] + mod) % mod;
    for (int i = 1; i <= tot; i++) {
        for (int j = m / p[i]; j; j--) {
            for (int k = p[i], h = (p[i] * p[i] - 1) % mod; j * k <= m; k *= p[i], h = h * p[i] % mod * p[i] % mod) {
                g[j * k] = (g[j * k] + g[j] * h % mod) % mod;
            }
        }
    }
    for (int i = 1; i <= m; i++) f[i] = (f[i - 1] + g[i]) % mod;
    int bs = 1, ans = 0;
    for (int i = m; i; i--) {
        ans = (ans + bs * f[i] % MOD) % MOD;
        bs = bs * mod % MOD;
    }
    cout << ans;
    return 0;
}
/*
There is no end though there is a start in space. ---Infinity.
It has own power, it ruins, and it goes though there is a start also in the star. ---Finite.
Only the person who was wisdom can read the most foolish one from the history.
The fish that lives in the sea doesn't know the world in the land.
It also ruins and goes if they have wisdom.
It is funnier that man exceeds the speed of light than fish start living in the land.
It can be said that this is an final ultimatum from the god to the people who can fight.
*/
```

:::
第一次写这么复杂的题解，欢迎找错，欢迎 hack。
