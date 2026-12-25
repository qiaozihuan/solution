先交换求和顺序，由异或前缀和的结论可知：
$$
\sum_{k=1}^t\operatorname{xor}_{j=1}^{i^k}=
\begin{cases}
\dfrac{i^{t+1}-i}{i-1}, & i\equiv 0 \pmod 4 \\
t, & i\equiv 1 \pmod 4 \\
\dfrac{i^{t+1}-1}{i-1}, & i\equiv 2 \pmod 4 \\
\left\lfloor\dfrac t2\right\rfloor, & i\equiv 3 \pmod 4
\end{cases}
$$

我们发现这是个最高 $t$ 次的多项式，再套上外层求和后至多为 $t+1$ 次。考虑求出上式的前缀和 $G(n)$，于是答案为 $G(y)-G(x-1)$。

按模 $4$ 的余数把 $[1,n]$ 内的整数分类计数，分别用插值求出对应点值，然后相加即可。此处插值需要 $t+2$ 个点，复杂度为 $O(t\log y)$。

这里其实余数为 $1,3$ 可以不用插值直接算，但我为了写着方便一起做了。

```cpp
const int mod = 1e9 + 7;
void solve() {
    ll t, l, r;
    fr(t, l, r);
    vector<ll> fact(t + 3, 1);
    array<vector<ll>, 4> f;
    for (auto& x : f) x.resize(t + 3);
    for (int i = 1; i <= t + 2; ++i) fact[i] = fact[i - 1] * i % mod;
    auto bfp = [&](ll a, ll b = mod - 2) {
        ll ans = 1;
        for (a %= mod; b; b >>= 1, a = a * a % mod)
            if (b & 1) ans = ans * a % mod;
        return ans;
    };
    for (int i = 1; i <= t + 2; ++i) {
        f[0][i]
            = (bfp(i << 2, t + 1) - (i << 2) + mod) * bfp((i << 2) - 1) % mod;
        f[1][i] = t;
        f[2][i] = (bfp(i << 2 | 2, t + 1) - 1 + mod) * bfp(i << 2 | 1) % mod;
        f[3][i] = (t >> 1);
    }
    f[1][0] = t, f[2][0] = bfp(2, t + 1) - 1, f[3][0] = t >> 1;
    for (auto& x : f)
        for (int i = 1; i < x.size(); ++i) { x[i] = (x[i - 1] + x[i]) % mod; }
    auto g = [&](const vector<ll>& f, ll n) -> ll {
        if (n < 0) return 0;
        if (n < f.size()) return f[n];
        if (n % mod < f.size()) return f[n % mod];
        ll pre = 1, ans = 0, k = f.size() - 1;
        for (int i = 1; i <= k; ++i) pre = pre * ((n - i) % mod) % mod;
        for (int i = 1, s = ((k - i) & 1) ? -1 : 1; i <= k; ++i, s = -s) {
            ans = (ans
                      + f[i] * pre % mod * bfp(n - i) % mod * bfp(fact[i - 1])
                          % mod * bfp(fact[k - i]) * s % mod)
                % mod;
        }
        return ans;
    };
    auto calc = [&](ll n) -> ll {
        ll ret = 0;
        for (int i = 0; i < 4; ++i)
            ret = (ret + (n >= i ? g(f[i], (n - i) >> 2) : 0)) % mod;
        return ret;
    };
    fwn(((calc(r) - calc(l - 1)) % mod + mod) % mod);
}
```
