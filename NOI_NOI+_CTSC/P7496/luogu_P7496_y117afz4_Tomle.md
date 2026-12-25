方差很点，写成 $\sigma(x)=\frac{\sum_{i=1}^nx_i^2}n-\frac{\sum_{i,j}x_ix_j}{n^2}$。

然后分别考虑两部分的贡献。

对于第一部分，我们考虑对于 $i$，有 $p_i=j$ 时 $i$ 的贡献为 $\gcd(a_i,b_j)^2$，注意我们不需要钦定 $p$ 的其他值。

这部分贡献：

$$
\frac{(n-1)!}n\sum_{i=1}^n\sum_{j=1}^n\gcd(a_i,b_j)^2
$$

反演得

$$
\frac{(n-1)!}n\sum_{T=1}^V(\sum_{d\mid T}d^2\mu(\frac Td))(\sum_{i=1}^n[T\mid a_i])(\sum_{i=1}^n[T\mid b_i])
$$

记 $f(n)=\sum_{d\mid n}d^2\mu(\frac Td)$，线性筛出来，后面的两坨是 Dirichlet 后缀和。

记 $c_n=\sum_{i=1}^n[n\mid a_i],d_n=\sum_{i=1}^n[n\mid b_i]$，后面要用。

然后考虑方差的后半部分，需要对 $i=j$ 和 $i\ne j$ 分讨。

$i=j$ 的情况与第一部分相同，只是系数变成了 $\frac{(n-1)!}{n^2}$。

考虑 $i\ne j$，$p_i=k,p_j=l$，有 $k\ne l$，还是不考虑 $p$ 的其他取值。贡献是

$$
\frac{(n-2)!}{n^2}\sum_{i\ne j}\sum_{k\ne l}\gcd(a_i,b_k)\gcd(a_j,b_l)
$$

先忽略系数。对 $i\ne j$ 和 $k\ne l$ 施容斥，分四种情况。

- 不考虑 $i,j$ 与 $k,l$ 的关系，那么 $(i,k)$ 和 $(j,l)$ 是互相独立的，贡献：$(\sum_{i,k}\gcd(a_i,b_k))^2$，反演得 $(\sum_{T=1}^V\varphi(T)c_Td_T)^2$。
- 钦定 $i=j$，不考虑 $k,l$ 关系，$i$ 相同时 $k,l$ 互相独立，贡献减去：$\sum_i(\sum_k\gcd(a_i,b_k))^2=\sum_i(\sum_{T\mid a_i}\varphi(T)d_T)^2$，后面考虑对 $\varphi\cdot d$ 迪利克雷前缀和。
- 钦定 $k=l$，不考虑 $i,j$ 关系 ，同理得 $\sum_i(\sum_{T\mid b_i}\varphi(T)c_T)$，后面考虑对 $\varphi\cdot c$ 迪利克雷前缀和。
- 钦定 $i=j,k=l$，贡献为 $\sum_{i,k}\gcd(a_i,b_k)^2=\sum_{T=1}^Vf(T)c_Td_T$。

做完了，复杂度 $O(n\ln\ln n)$，写的时候注意头脑清醒。

```cpp
int n, a[N + 5], b[N + 5], c[N + 5], d[N + 5], e[N + 5], f[N + 5];
int p[N + 5], np[N + 5], F[N + 5], phi[N + 5], pc, g[N + 5];
int fac[N + 5];

void sieve() {
    F[1] = phi[1] = 1;
    rep(i, 2, N) {
        if (!np[i]) {
            p[++pc] = i;
            phi[i] = i - 1, F[i] = (1ll * i * i - 1) % mod;
            g[i] = 1;
        }
        for (int j = 1; i * p[j] <= N; j++) {
            np[i * p[j]] = 1;
            if (i % p[j]) {
                g[i * p[j]] = i;
                F[i * p[j]] = 1ll * F[i] * F[p[j]] % mod;
                phi[i * p[j]] = phi[i] * (p[j] - 1);
            } else {
                phi[i * p[j]] = phi[i] * p[j];
                g[i * p[j]] = g[i];
                if (g[i] != 1) F[i * p[j]] = 1ll * F[g[i]] * F[i * p[j] / g[i]] % mod;
                else F[i * p[j]] = (1ll * i * i * p[j] * p[j] - 1ll * i * i % mod + mod) % mod;
                break;
            }
        }
    }
}
void diri1(int *a) {
    rep(i, 1, pc) {
        int p = ::p[i];
        per(i, N / p, 1) a[i] = (a[i] + a[i * p]) % mod;
    }
}
void diri2(int *a) {
    rep(i, 1, pc) {
        int p = ::p[i];
        rep(i, 1, N / p) a[i * p] = (a[i * p] + a[i]) % mod;
    }
}
int qpw(int a, int b) {
    int R = 1;
    for (; b; b >>= 1) {
        if (b & 1) R = 1ll * R * a % mod;
        a = 1ll * a * a % mod;
    }
    return R;
}
void solve() {
    sieve();
    rd(n);
    rep(i, fac[0] = 1, n) fac[i] = 1ll * fac[i - 1] * i % mod;
    rep(i, 1, n) rd(a[i]), c[a[i]]++;
    rep(i, 1, n) rd(b[i]), d[b[i]]++;
    diri1(c), diri1(d);
    rep(i, 1, N) {
        e[i] = 1ll * c[i] * phi[i] % mod;
        f[i] = 1ll * d[i] * phi[i] % mod;
    }
    diri2(e), diri2(f);
    int ans1 = 0, ans2 = 0, ans3 = 0;
    rep(i, 1, N) {
        ans1 = (ans1 + 1ll * F[i] * c[i] % mod * d[i]) % mod;
        ans2 = (ans2 + 1ll * n * F[i] % mod * c[i] % mod * d[i]) % mod;
        ans3 = (ans3 + 1ll * phi[i] * c[i] % mod * d[i]) % mod;
    }
    ans2 = (ans2 + 1ll * ans3 * ans3) % mod;
    rep(i, 1, n) ans2 = (ans2 - 1ll * f[a[i]] * f[a[i]] % mod - 1ll * e[b[i]] * e[b[i]] % mod + mod + mod) % mod;
    int ans = (1ll * fac[n - 1] * qpw(n, mod - 2) % mod * ans1 - 1ll * fac[n - 2] * qpw(1ll * n * n % mod, mod - 2) % mod * ans2 % mod + mod) % mod;
    wrt(ans);
}
```
