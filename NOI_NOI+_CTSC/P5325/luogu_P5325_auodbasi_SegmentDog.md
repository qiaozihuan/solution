## Min_25 筛

下面记为 $p$ 的变量都是质数，$p_i$ 表示第 $i$ 个质数，$\mathbb P$ 表示质数集合，$\operatorname{mnp}(x)$ 表示 $x$ 的最小质因子。

Min_25 筛对目标函数 $f$ 有如下几个要求：
- $f$ 在质数 $p$ 处的取值可以被拆为常数项完全积性函数的和，例如 $f(p)$ 是关于 $p$ 的一个多项式。（其实需要满足的是 $f$ 拆分成若干 $f'$ 后保留 $f'$ 在质数处的取值，然后强制扩成一个完全积性函数后，其值可以快速算出，不过一般满足这种条件时 $f'$ 自身大概率也是一个完全积性函数）
- $f$ 在质数幂 $p^k$ 处的取值可以快速计算。

从条件可以看出 Min_25 筛没有构造 $g$ 的要求，因此其适用范围相比于杜教筛会更广。

Min_25 筛保证复杂度的主要性质是 $1\sim n$ 的所有合数都可以被 $1\sim\sqrt n$ 中的质数筛出来。因此只需要特别考虑 $>\sqrt n$ 的质数处的取值，以及快速计算 $f(p^k)$ 就可以拼凑出所有 $f$。筛的过程是用每个 $1\sim\sqrt n$ 中的质数去标记 $1\sim n$ 中的合数，这种思路和埃氏筛类似。

为了方便，$f(1)$ 单独提出来处理。

### 第一步

设 $g(n)=\sum_{i=2}^nf(i)[i\in\mathbb P]$。因为 $f(p)$ 可以被拆为多个完全积性函数，因此 $g$ 也可以拆成多个完全积性函数的和。因此下面假定 $f(p)$ 是一个完全积性函数。

为了利用 $f(p)$ 完全积性的性质，定义 $F(p)=p,F(ab)=F(a)F(b)$。也就是强制构造了一个完全积性函数出来。于是 $g(n)$ 的 $f$ 可以被替换为 $F$。我们要求 $F$ 可以快速求值。

直接计算很难做，考虑用 dp 模拟埃氏筛的过程。定义 $g(n,j)$ 表示只用 $p_{1\sim j}$ 中的质数去标记 $1\sim n$ 中的合数，此时认为是质数的数的 $F$ 值之和。也就是 $g(n,j)=\sum_{i=2}^nF(i)[i\in\mathbb P\lor\operatorname{mnp}(i)>p_j]$。为了不讨论边界情况，$g(n,j)$ 只有 $p_j^2\le n$ 才有意义。于是 $g(n)=g(n,\pi(\lfloor\sqrt n\rfloor))$。边界是 $g(n,0)=\sum_{i=2}^nF(i)$。

考虑从 $g(n,j-1)$ 转移得到 $g(n,j)$。此时新筛掉的数 $i$ 满足 $i\not\in\mathbb P\land\operatorname{mnp}(i)=p_j$。

第二个条件可以转化为 $p_j\mid i\land\operatorname{mnp}(i/p_j)>p_{j-1}$。$g(\lfloor n/p_j\rfloor,j-1)$ 包含满足这些条件的 $i/p_j$，不过它同时包含了 $i/p_j$ 是小于 $p_j$ 的质数的那些 $i$，这些 $i$ 显然不应该被包含在内。因为 $p_j^2\le n$，所有 $\lfloor n/p_j\rfloor\ge p_j>p_{j-1}$，因此多余的 $i/p_j\in\mathbb P,i/p_j<p_j$ 的那些贡献可以由 $g(p_{j-1})$ 减去。当计算到 $j$ 时，$g(p_{j-1})=g(p_{j-1},\pi(\lfloor\sqrt{p_{j-1}}\rfloor))$ 一定已经计算出来了，因此可以直接用。

不过这样求出来的仍然是合法的 $i$ 的 $F(i/p_j)$ 的贡献和。好在根据完全积性的性质，$F(i)$ 的贡献和只需要在此基础上乘上 $F(p_j)$ 即可。到此终于可以列出完整的转移方程：

$$g(n,j)=g(n,j-1)-F(p_j)\left(g\mathopen{}\left(\left\lfloor\frac n{p_j}\right\rfloor,j-1\right)-g(p_{j-1})\right)$$

$g(n,*)$ 可能的 $n$ 取值就是 $\lfloor n/x\rfloor,x\in[1,n]$ 可能的取值，一共有 $2\sqrt n+\mathcal O(1)$ 个。可以证明的是 $\lfloor n/x\rfloor,x\in[1,n]$ 可以覆盖所有 $1\sim\sqrt n$ 的数，因此没必要再加上所有 $n=p_j$。于是这一步的总时间复杂度为 $\mathcal O(\sqrt n\frac{\sqrt{\sqrt n}}{\log n})=\mathcal O(n^{3/4}/\log n)$。

### 第二步

接下来考虑求出原来函数的前缀和。设 $S(n)=\sum_{i=2}^nf(i)$，这里有两种求法，一种递归，一种递推。

#### 方法一

和第一步类似，设 $S(n,j)=\sum_{i=2}^nf(i)[\operatorname{mnp}(i)>p_j]$。这里我们需要的是 $S(n,0)$。

依旧尝试把贡献拆成质数和合数。$S(n,j)$ 处质数的贡献就是 $g(n)-g(p_j)$。合数就枚举其最小质因子，设为 $p_k,k>j$，以及其最小质因子的次数 $c$。类似第一步分析后得到

$$
\begin{align*}
S(n,j)&=g(n)-g(p_j)+\sum_{k>j,p_k^2\le n}\sum_{c\ge 1,p_k^c\le n}f(p_k^c)\left(S\mathopen{}\left(\left\lfloor\frac n{p_k^c}\right\rfloor,k\right)+f(1)[c>1]\right)\\
&=g(n)-g(p_j)+\sum_{k>j,p_k^2\le n}\sum_{c\ge 1,p_k^{c+1}\le n}\left[f(p_k^c)S\mathopen{}\left(\left\lfloor\frac n{p_k^c}\right\rfloor,k\right)+f(p_k^{c+1})\right]
\end{align*}
$$

$S(\lfloor n/p_k^c\rfloor,k)$ 的意义显而易见，剔除掉合数的最小质因子 $p_k$ 后，其最小质因子应该大于刚刚剔除掉的 $p_k$。$[c>1]$ 是因为 $S$ 的计算式中没有包含 $i=1$ 的贡献，但是当 $c>1$ 时，$p_k^c$ 也是一个合数，但是剔除 $p_k$ 后就成 $1$ 了，没有统计到，因此要加上。

第二步是把 $[c>1]$ 的贡献摊到 $c-1$ 去计算。当 $c$ 是最大的数使 $p_k^c\le n$ 时，一定有 $\lfloor n/p_k^c\rfloor<p_k$。因此 $S(\lfloor n/p_k^c\rfloor,k)$ 是 $0$，不会产生贡献。

直接暴力递归计算即可。对于任意 $n$ 其复杂度是 $\mathcal O(n^{1-\varepsilon})$ 的（注意 $\mathcal O$ 仅代表上界），但是在 $10^{13}$ 内其效率可以达到 $\mathcal O(n^{3/4}/\log n)$。总之跑得飞快。

#### 方法二

沿用第一步的状态，设 $S(n,j)=\sum_{i=2}^nf(i)[i\in\mathbb P\lor\operatorname{mnp}(i)>p_j]$。答案即为 $S(n,0)$。

考虑从 $S(n,j+1)$ 转移到 $S(n,j)$。那么新增的贡献就是所有 $i\not\in\mathbb P\land\operatorname{mnp}(i)=p_{j+1}$。因为此时 $f$ 不再是完全积性函数，而是积性函数，因此我们需要枚举 $i$ 中 $p_{j+1}$ 的次数 $c$。

不考虑不是质数的条件时，只需要满足 $p_{j+1}^c\mid i\land \operatorname{mnp}(i/p_{j+1}^c)>p_{j+1}$ 或 $c>1\land i=p_{j+1}^c$。也就是

$$f(p_{j+1}^c)\left(S\mathopen{}\left(\left\lfloor\frac n{p_{j+1}^c}\right\rfloor,j+1\right)+f(1)[c>1]\right)$$

还要减去多计算进去的 $1\sim p_{j+1}$ 的质数的贡献（这些质数会使得 $\operatorname{mnp}(i/p_{j+1}^c)\le p_{j+1}$），也就是 $g(\min\{\lfloor n/p_{j+1}^c\rfloor,p_{j+1}\})$。综合起来得到转移

$$
\begin{align*}
S(n,j)&=S(n,j+1)+\sum_{c\ge1,p_{j+1}^c\le n}f(p_{j+1}^c)\left[S\mathopen{}\left(\left\lfloor\frac n{p_{j+1}^c}\right\rfloor,j+1\right)-g\mathopen{}\left(\min\left\{\left\lfloor\frac n{p_{j+1}^c}\right\rfloor,p_{j+1}\right\}\right)+[c>1]\right]\\
&=S(n,j+1)+\sum_{c\ge1,p_{j+1}^{c+1}\le n}\left\{f(p_{j+1}^c)\left[S\mathopen{}\left(\left\lfloor\frac n{p_{j+1}^c}\right\rfloor,j+1\right)-g(p_{j+1})\right]+f(p_{j+1}^{c+1})\right\}
\end{align*}
$$

最后一步化简原理同方法一。

这个式子可以递推计算，边界条件为 $S(n,\infty)=g(n)$。并且它还可以同时求出 $x\in[1,n],S(\lfloor n/x\rfloor)$ 的值，这是方法一做不到的。

可以证明这样做的时间复杂度是 $\mathcal O(n^{3/4}/\log n)$ 的，但是我不会。不过常数略大，有些时候甚至跑不过玄学复杂度的方法一。

## 本题 & 实现

实现上因为下标只会用到 $\lfloor n/x\rfloor$，因此需要把 $[1,n]$ 的数离散化到 $[1,2\sqrt n]$ 级别。我们可以对 $x\le\sqrt n$ 和 $x>\sqrt n$ 两部分分别存储。实现如下：

```cpp
// using ll = int64_t;

int id1[XSN], id2[XSN], m; ll vd[XSN];

inline int& get(ll x) {
    return x <= sqrn ? id1[x] : id2[n / x];
}
```

初始化时用整除分块即可

```cpp
for (ll l = 1, r; l <= n; l = r + 1)
    r = n / (n / l), vd[++m] = n / l, get(vd[m]) = m;
```

这样初始化还有个好处，$1\sim m$ 对应的实际值是单调递减的，因此我们可以写出这种代码

```cpp
for (int i = 1; i <= m && pr[j] <= vd[i] / pr[j]; i++)
```

本题 $f(p^k)=p^k(p^k-1)$，因此 $f(p)=p^2-p$，第一步拆成 $F_1(p)=p$ 和 $F_2(p)=p^2$ 两个函数，然后套模板即可。

### 方法一

```cpp
#include <cmath>
#include <cstdint>
#include <iostream>

using namespace std;

using ll = int64_t;

constexpr ll mod = 1e9 + 7;
constexpr ll INV2 = 500000004, INV6 = 166666668;
constexpr int M = 2e5, SN = 1e5;
constexpr int XM = M + 10, XSN = SN + 10;
ll n, sqrn;
bool bk[XSN]; ll pr[XSN]; int tot;
int id1[XM], id2[XM], m; ll vd[XM];
ll g1[XM], g2[XM], g[XM];

void initpr() {
    for (int i = 2; i <= sqrn; i++) {
        if (!bk[i]) pr[++tot] = i;
        for (int j = 1; j <= tot; j++) {
            if (i * pr[j] > sqrn) break;
            bk[i * pr[j]] = true;
            if (i % pr[j] == 0) break;
        }
    }
}

inline int& get(ll x) {
    return x <= sqrn ? id1[x] : id2[n / x];
}

inline ll s1(ll x) { return x %= mod, x * (x + 1) % mod * INV2 % mod; }
inline ll s2(ll x) { return x %= mod, x * (x + 1) % mod * (2 * x + 1) % mod * INV6 % mod; }
inline ll f1(ll x) { return x %= mod, x; }
inline ll f2(ll x) { return x %= mod, x * x % mod; }
inline ll fpk(ll pk) { return pk %= mod, pk * (pk + mod - 1) % mod; }

ll solve(ll x, int y) {
    if (pr[y] >= x) return 0;
    ll res = (g[get(x)] + mod - g[get(pr[y])]) % mod;
    for (int i = y + 1; i <= tot && pr[i] <= x / pr[i]; i++) {
        ll w = pr[i];
        for (int j = 1; w <= x / pr[i]; j++, w *= pr[i])
            (res += fpk(w) * solve(x / w, i) + fpk(w * pr[i])) %= mod;
    }
    return res;
}

int main() {
    cin >> n, sqrn = floor(sqrt(n)) + 0.5, initpr();
    for (ll l = 1, r; l <= n; l = r + 1)
        r = n / (n / l), vd[++m] = n / l, get(vd[m]) = m;
    for (int i = 1; i <= m; i++)
        g1[i] = (s1(vd[i]) + mod - s1(1)) % mod,
        g2[i] = (s2(vd[i]) + mod - s2(1)) % mod;
    for (int j = 1; j <= tot; j++)
        for (int i = 1; i <= m && pr[j] <= vd[i] / pr[j]; i++)
            g1[i] = (g1[i] + mod - f1(pr[j]) * ((g1[get(vd[i] / pr[j])] + mod - g1[get(pr[j - 1])]) % mod) % mod) % mod,
            g2[i] = (g2[i] + mod - f2(pr[j]) * ((g2[get(vd[i] / pr[j])] + mod - g2[get(pr[j - 1])]) % mod) % mod) % mod;
    for (int i = 1; i <= m; i++)
        g[i] = (g2[i] + mod - g1[i]) % mod;
    cout << (solve(n, 0) + 1) % mod << endl;
    return 0;
}
```

### 方法二

```cpp
#include <cmath>
#include <cstdint>
#include <iostream>

using namespace std;

using ll = int64_t;

constexpr ll mod = 1e9 + 7;
constexpr ll INV2 = 500000004, INV6 = 166666668;
constexpr int M = 2e5, SN = 1e5;
constexpr int XM = M + 10, XSN = SN + 10;
ll n, sqrn;
bool bk[XSN]; ll pr[XSN]; int tot;
int id1[XM], id2[XM], m; ll vd[XM];
ll g1[XM], g2[XM], g[XM], s[XM];

void initpr() {
    for (int i = 2; i <= sqrn; i++) {
        if (!bk[i]) pr[++tot] = i;
        for (int j = 1; j <= tot; j++) {
            if (i * pr[j] > sqrn) break;
            bk[i * pr[j]] = true;
            if (i % pr[j] == 0) break;
        }
    }
}

inline int& get(ll x) {
    return x <= sqrn ? id1[x] : id2[n / x];
}

inline ll s1(ll x) { return x %= mod, x * (x + 1) % mod * INV2 % mod; }
inline ll s2(ll x) { return x %= mod, x * (x + 1) % mod * (2 * x + 1) % mod * INV6 % mod; }
inline ll f1(ll x) { return x %= mod, x; }
inline ll f2(ll x) { return x %= mod, x * x % mod; }
inline ll fpk(ll pk) { return pk %= mod, pk * (pk + mod - 1) % mod; }

int main() {
    cin >> n, sqrn = floor(sqrt(n)) + 0.5, initpr();
    for (ll l = 1, r; l <= n; l = r + 1)
        r = n / (n / l), vd[++m] = n / l, get(vd[m]) = m;
    for (int i = 1; i <= m; i++)
        g1[i] = (s1(vd[i]) + mod - s1(1)) % mod,
        g2[i] = (s2(vd[i]) + mod - s2(1)) % mod;
    for (int j = 1; j <= tot; j++)
        for (int i = 1; i <= m && pr[j] <= vd[i] / pr[j]; i++)
            g1[i] = (g1[i] + mod - f1(pr[j]) * ((g1[get(vd[i] / pr[j])] + mod - g1[get(pr[j - 1])]) % mod) % mod) % mod,
            g2[i] = (g2[i] + mod - f2(pr[j]) * ((g2[get(vd[i] / pr[j])] + mod - g2[get(pr[j - 1])]) % mod) % mod) % mod;
    for (int i = 1; i <= m; i++)
        s[i] = g[i] = (g2[i] + mod - g1[i]) % mod;
    // j 是式子中的 j+1
    for (int j = tot; j >= 1; j--) {
        for (int i = 1; i <= m && pr[j] <= vd[i] / pr[j]; i++) {
            ll w = pr[j];
            for (int k = 1; w <= vd[i] / pr[j]; k++, w *= pr[j])
                (s[i] += fpk(w) * ((s[get(vd[i] / w)] + mod - g[get(pr[j])]) % mod) + fpk(w * pr[j])) %= mod;
        }
    }
    cout << (s[get(n)] + 1) % mod << endl;
    return 0;
}
```

实测下来本题下方法二用时大概是方法一的两倍。

---

参考资料：
- [Min_25 筛 - cyh_toby](https://www.luogu.com.cn/article/ko7omb31)
