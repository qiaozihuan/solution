# 多项式求逆

给定多项式 $f=\sum_{k\ge 0}a_kx^k$，定义其多项式逆 $f^{-1}$，满足 $f*f^{-1}=1$ 即它们卷积结果为一个仅包含常数项 $1$ 的多项式。逆运算满足 $(f\bmod x^n)^{-1}\bmod x^n=f^{-1}\bmod x^n$，这里 $f\bmod x^n$ 表示只保留 $f$ 的前 $n$ 项得到的多项式。一个多项式无论是有限次还是无限次，其逆都有可能是无限次多项式。一个多项式存在逆当且仅当其常数项非 $0$。

本题即为给定一个次数界为 $n$ 的多项式 $f$，求 $f^{-1}\bmod {x^n}$ 在模 $998244353$ 意义下的结果。

考虑**多项式倍增**。我们先将 $f$ 补成一个次数界为 $2$ 的幂次的多项式。假设我们已经求得 $f^{-1}$ 的前 $k$ 项系数 $\hat g=f^{-1}\bmod x^k$，现在欲求 $f^{-1}$ 的前 $2k$ 项系数 $g=f^{-1}\bmod {x^{2k}}$。当 $k=1$ 时显然 $\hat g=([x^0]f)^{-1}$。

因为 $g$ 与 $\hat g$ 的前 $k$ 项系数是相同的，于是有 $g-\hat g\equiv 0\pmod {x^k}$。对于一个前 $k$ 项系数均为 $0$ 的多项式 $h$，其平方的多项式 $h^2$ 的前 $2k$ 项系数一定为 $0$。那么就有 $(g-\hat g)^2\equiv 0\pmod {x^{2k}}$，展开得 $\hat g^2-2\hat g*g+g^2\equiv 0\pmod {x^{2k}}$；两边同时乘 $f$，由 $f*g\equiv 1\pmod {x^{2k}}$ 得到 $f\hat g^2-2\hat g+g\equiv 0\pmod {x^{2k}}$；移项即可得到 $g$ 的表达式
$$
g\equiv2\hat g-f\hat g^2\pmod{x^{2k}}
$$
由于模数是 $998244353$，我们可以使用 NTT 使得单次倍增的时间复杂度为 $O(k\log k)$。总复杂度就是 $O(1\log 1+2\log 2+4\log 4+\cdots + n\log n)=O(n\log n)$。

- 一个优化常数的技巧：注意到 $f*\hat g\equiv 1\pmod {x^k}$，也就是说 $f\hat g^2\equiv \hat g\pmod {x^k}$，那么 $g$ 的前 $k$ 项系数就是 $(2f\hat g^2-f\hat g^2)\bmod x^k=f\hat g^2\bmod x^k$；又由于 $\hat g$ 的后 $k$ 项系数均为 $0$，那么 $g$ 的后 $k$ 项系数就是 $f\hat g^2$ 的后 $k$ 项系数的相反数。
- 所以每次倍增只需求出 $f\hat g^2\bmod x^{2k}$，然后把后 $k$ 项系数取相反数即可。

```cpp
// NTT 数论变换的部分就省略了
void poly_mul(int *tmp_f, int *tmp_g, int n, int *h) {
    for (int i = 0; i < n; i ++)
        f[i] = tmp_f[i], g[i] = tmp_g[i];
    for (int i = n; i < (n << 1); i ++)
        f[i] = g[i] = 0;
    NTT(f, n << 1, 1), NTT(g, n << 1, 1);
    for (int i = 0; i < (n << 1); i ++)
        h[i] = mul(f[i], g[i]);
    NTT(h, n << 1, -1);
} void poly_sqr(int *tmp_f, int n, int *h) { // 注意到计算多项式平方的时候只需进行一次数论变换，可以优化常数
    for (int i = 0; i < n; i ++) f[i] = tmp_f[i];
    for (int i = n; i < (n << 1); i ++) f[i] = 0;
    NTT(f, n << 1, 1);
    for (int i = 0; i < (n << 1); i ++)
        h[i] = mul(f[i], f[i]);
    NTT(h, n << 1, -1);
}
int tmp1[maxn << 2];
void poly_inv(int *f, int n, int *g) { // 多项式求逆
    g[0] = divv(1, f[0]); // 求得逆的常数项
    for (int k = 2; k <= n; k <<= 1) {
        poly_sqr(g, k >> 1, tmp1), poly_mul(f, tmp1, k, g); // 求得 fg^2
        for (int i = (k >> 1); i < k; i ++) g[i] = sub(0, g[i]); // 将后 k 项系数取相反数
    }
}
```
