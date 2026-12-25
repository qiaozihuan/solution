~~写题目背景的人文笔太好了。~~

题目大致是说：

定义 $f(n)=\min\{a\mid n=ab^2\}$，即 $n$ 去掉平方因子后剩下的部分（即平方自由部分）。每次询问求：

$$
\sum_{i=l}^{r} f(i)\pmod{998244353}.
$$

其中 $q\le 500,~ l,r\le 10^{12}$。

推导：

令。

$$
S(x)=\sum_{n=1}^{x} f(n).
$$

把 $n$ 写成 $n=a b^2$，其中 $\mu^2(a)=1$，则 $f(n)=a$。于是。

$$
S(x)=\sum_{b=1}^{\lfloor\sqrt{x}\rfloor}\sum_{\substack{a\le x/b^2\\ \mu^2(a)=1}}a.
$$

记。

$$
Q(y)=\sum_{\substack{a\le y\\ \mu^2(a)=1}}a.
$$

利用平方自由指示函数 $\sum_{d^2\mid a}\mu(d)$，可得。

$$
Q(y)=\sum_{d=1}^{\lfloor\sqrt{y}\rfloor}\mu(d)d^2\cdot T\!\left(\left\lfloor\frac{y}{d^2}\right\rfloor\right),
$$

其中 $T(n)=\frac{n(n+1)}2$。代回 $S(x)$：

$$
S(x)=\sum_{b=1}^{\lfloor\sqrt{x}\rfloor}\sum_{d=1}^{\lfloor\sqrt{x/b^2}\rfloor}\mu(d)d^2\cdot T\!\left(\left\lfloor\frac{x}{b^2d^2}\right\rfloor\right).
$$

令 $k=bd$，交换求和顺序。注意到。

$$
\sum_{d\mid k}\mu(d)d^2=\prod_{p\mid k}(1-p^2)\triangleq h(k).
$$

那么就得到了关键公式：

$$
\boxed{S(x)=\sum_{k=1}^{\lfloor\sqrt{x}\rfloor} h(k)\cdot T\!\left(\left\lfloor\frac{x}{k^2}\right\rfloor\right)}.
$$

其中 $h(k)$ 是积性函数，满足。

$$
h(1)=1,\qquad h(p^e)=1-p^2\ (e\ge1).
$$

因此对于素数幂，$h$ 的值只与出现的素因子有关。线性筛可以递推计算：

- 若 $i$ 为素数，$h(i)=1-i^2$；
- 若 $p=\operatorname{spf}(i)$，$j=i/p$：
 - 若 $p\mid j$，则 $h(i)=h(j)$；
 - 若 $p\nmid j$，则 $h(i)=h(j)\cdot(1-p^2)$。

数论分块：

直接计算 $S(x)$ 需枚举 $k$ 到 $\sqrt{x}$，对于 $x=10^{12}$ 是 $10^6$。但 $q=500$，直接做是 $5\times10^8$，肯定会超时。此时注意到 $\left\lfloor x/k^2\right\rfloor$ 的取值只有 $\mathcal{O}(x^{1/3})$ 种。对于当前的 $k$，令。

$$
v=\left\lfloor\frac{x}{k^2}\right\rfloor,
$$

则满足 $\left\lfloor x/t^2\right\rfloor=v$ 的最大 $t$ 为。

$$
t=\left\lfloor\sqrt{\frac{x}{v}}\right\rfloor.
$$

于是区间 $[k,t]$ 内下取整值恒为 $v$，这一段的贡献为。

$$
T(v)\cdot\bigl(\operatorname{prefH}[t]-\operatorname{prefH}[k-1]\bigr).
$$

然后令 $k=t+1$ 继续。单次询问复杂度 $\mathcal{O}(x^{1/3})$，对于 $x=10^{12}$ 约为 $10^4$，总操作量 $5\times10^6$，可以轻松通过。

---

整体代码思路：

1. 预处理最大可能的 $\lfloor\sqrt{\max R}\rfloor\le 10^6$，线性筛出 $h$ 并计算前缀和 $\operatorname{prefH}$。
2. 实现整数开方 `isqrt`。
3. 计算 $T(v)$ 时取模：$T(v)=\frac{v(v+1)}2\bmod MOD$，其中 $v$ 可能达到 $10^{12}$，先对 $MOD$ 取模再乘，最后乘 $2$ 的逆元。
4. 对每个询问输出 $(\operatorname{calc}(r)-\operatorname{calc}(l-1))\bmod MOD$。

时间复杂度与空间复杂度：

- 预处理：$\mathcal{O}(\sqrt{\max R})$。
- 每次询问：$\mathcal{O}(x^{1/3})$。
- 总复杂度：$\mathcal{O}(\sqrt{\max R}+q\cdot \max R^{1/3})$，空间 $\mathcal{O}(\sqrt{\max R})$。

---

C++ 代码：

```cpp
#include<bits/stdc++.h>
#define IOS ios_base::sync_with_stdio(false), cin.tie(NULL), cout.tie(NULL)
#define ll long long
using namespace std;

const int mo = 998244353;
const int iv = 499122177;   // 2 的逆元

ll sq(ll n) {
    ll x = sqrt((long double)n);
    while ((x + 1) * (x + 1) <= n) ++x;
    while (x * x > n) --x;
    return x;
}

signed main() {
    IOS;
    int q;
    cin >> q;
    vector<ll> a(q), b(q);
    ll mx = 1;
    for (int i = 0; i < q; ++i) {
        cin >> a[i] >> b[i];
        mx = max(mx, b[i]);
    }

    int md = (int)sq(mx) + 1;
    vector<int> sp(md + 1, 0), pr;
    pr.reserve(md / 10);
    for (int i = 2; i <= md; ++i) {
        if (sp[i] == 0) {
            sp[i] = i;
            pr.push_back(i);
        }
        for (int p : pr) {
            if (p > sp[i] || 1LL * i * p > md) break;
            sp[i * p] = p;
        }
    }

    vector<ll> h(md + 1, 0), pf(md + 1, 0);
    h[1] = 1;
    for (int i = 2; i <= md; ++i) {
        if (sp[i] == i) {
            h[i] = (1 - 1LL * i * i % mo + mo) % mo;
        } else {
            int p = sp[i];
            int j = i / p;
            if (j % p == 0) {
                h[i] = h[j];
            } else {
                ll t = (1 - 1LL * p * p % mo + mo) % mo;
                h[i] = h[j] * t % mo;
            }
        }
    }
    for (int i = 1; i <= md; ++i) {
        pf[i] = pf[i - 1] + h[i];
        if (pf[i] >= mo) pf[i] -= mo;
    }

    auto cl = [&](ll x) -> ll {
        if (x <= 0) return 0;
        ll lm = sq(x);
        ll an = 0;
        ll d = 1;
        while (d <= lm) {
            ll m = x / (d * d);
            ll va = (m % mo) * ((m + 1) % mo) % mo * iv % mo;
            ll r = sq(x / m);
            if (r > lm) r = lm;
            ll sh = pf[r] - pf[d - 1];
            if (sh < 0) sh += mo;
            an += va * sh % mo;
            an %= mo;
            d = r + 1;
        }
        return an;
    };

    for (int i = 0; i < q; ++i) {
        ll re = cl(b[i]) - cl(a[i] - 1);
        re %= mo;
        if (re < 0) re += mo;
        cout << re << '\n';
    }
    return 0;
}
```
