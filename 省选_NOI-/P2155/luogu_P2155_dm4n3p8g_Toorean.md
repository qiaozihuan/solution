根据欧几里得算法，有 $\gcd(x,y)=\gcd(x+y,y)$。即若 $\gcd(x,m!)=1$，那么有 $\gcd (x+m!,m!)=1$。那么 $[1,m!]$ 中所有与 $[m!+1,2\times (m!)]$ 以及任何一个周期区间内，互质数的个数是一一对应的。

进而得到答案是 $\dfrac{n!}{m!}\varphi (m!)$。

考虑如何预处理 $\varphi(m!)$。

观察展开形式：$\varphi(m!)=m!\prod(1-\dfrac 1{p_i})$，其中 $p_i$ 是 $m!$ 的质因数。而 $m!=m\times (m-1)!$，当 $m$ 为质数时，$\varphi(m!)\gets\varphi((m-1)!)\times m\times (1-\dfrac{1}{m})$；反之，$\varphi(m!)\gets \varphi((m-1)!)\times m$。这是由于 $[1,m)$ 中所有数都是 $(m-1)!$ 的因子，$m$ 不是质数则其质因子必然被其全部包含。

此外，在处理阶乘时，可能会出现有因子 $R$ 的情况。只要在 $(m,n]$ 间出现 $R$ 的倍数，答案为 $0$。除此以外，$R$ 的倍数作为因子在 $m!$ 与 $n!$ 中必然同时存在。故在预处理阶乘时，遇到 $R$ 倍数跳过即可。

时间复杂度 $\mathcal O(V+T)$，$V$ 是值域。

附预处理代码。

```cpp
void prework () {
    fac[0] = 1; for (int i = 1; i <= upp; i ++) fac[i] = fac[i - 1] * (i % r ? i * 1ll : 1) % r;
    ifac[upp] = qpow (fac[upp], r - 2); for (int i = upp - 1; ~i; i --) ifac[i] = ifac[i + 1] * 1ll * ((i + 1) % r ? (i + 1) : 1) % r;
    phi[1] = 1;
    for (int i = 2; i <= upp; i ++) {
        if (!mn[i]) phi[i] = phi[i - 1] * 1ll * (i - 1) % r, mn[i] = i, prime.push_back (i);
        else phi[i] = phi[i - 1] * 1ll * i % r;
        for (auto p : prime) {
            if (p * i > upp || mn[i] < p) break ;
            mn[i * p] = p;
        }
    }
}
```
