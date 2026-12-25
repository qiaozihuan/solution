### 题意转化

题目给了我们一个 $n$ 个点的图，每个点都有标号。这个图很特别：它的每个极大连通块大小都一样，而且每个连通块都是完全图（也就是团）。说白了，这个图就是由若干个大小相等的团拼起来的，团跟团之间没有任何边，所有点恰好分到这些团里。

假设每个团的大小是 $k$，那么团的数量就是 $d = \frac{n}{k}$。既然 $d$ 必须是整数，那 $k$ 肯定得是 $n$ 的约数，$d$ 自然也是 $n$ 的约数。

现在我们要数一数，这样的图到底有多少种。因为点有标号，我们可以一步步来构造：

- 先从 $n$ 个点里挑出 $k$ 个组成第一个团，有 $\binom{n}{k}$ 种选法；
- 再从剩下的 $n - k$ 个点里挑 $k$ 个组成第二个团，有 $\binom{n - k}{k}$ 种；
- 就这样一直挑下去，总共 $d$ 个团按顺序挑完，一共有 $\frac{n!}{(k!)^d}$ 种把点分到 $d$ 个有序团的办法。

但是题目里的团之间是没有顺序的（极大连通子图只关心是哪些，不关心先挑后挑），所以我们得把团之间的排列数除掉，也就是再除以 $d!$。这样，一种划分方式的数目就是：
$$
\frac{n!}{d! \times (k!)^d}.
$$

为了方便，我们记这一项为 $A_d = \frac{n!}{d! \times (k!)^d}$，其中 $k = \frac{n}{d}$。那么所有满足条件的图的总数就是：
$$
S(n) = \sum_{d \mid n} A_d.
$$

现在有 $m$ 种颜色，每个图都可以染上任意一种颜色，不同图也可以染一样的。染色方案总数显然就是 $m^{S(n)}$，答案要对 $MOD = 10^9 - 401$ 取模。

### 模数分析

$MOD = 999999599$ 这个数，我们可以验证它是一个质数（用 Miller–Rabin 跑一下就行）。根据费马小定理，只要 $m$ 不是 $MOD$ 的倍数，$m^{S(n)} \equiv m^{S(n) \bmod (MOD-1)} \pmod{MOD}$。就算 $m$ 是 $MOD$ 的倍数，这个式子也照样成立（$0^{0}$ 这种特殊情况题目数据不会出现，放心用）。

因此，我们只需要算出 $S(n)$ 除以 $MOD - 1$ 的余数，记作 $e$，然后输出 $m^e \bmod MOD$ 就完事了。

好，现在来看 $MOD - 1$：
$$
MOD - 1 = 999999598 = 2 \times 13 \times 5281 \times 7283.
$$
这四个因子全是质数。那我们就可以分别求出 $S(n)$ 模这四个质数的值，最后用中国剩余定理（CRT）合并起来，得到 $S(n) \bmod (MOD - 1)$。

### 对每个质数 $p$ 求 $S(n) \bmod p$

我们随便取一个质数 $p \in \{2, 13, 5281, 7283\}$，要算 $S(n) = \sum_{d \mid n} A_d \bmod p$。

对于每个 $d \mid n$，我们盯着单项 $A_d = \frac{n!}{d! \times (k!)^d}$ 看。直接算阶乘模 $p$ 会出问题：要是 $n \ge p$，那 $n! \equiv 0 \pmod p$，但分子分母可能都带着 $p$ 的因子，直接除就乱套了。所以我们必须比较分子和分母里 $p$ 因子的个数。

我们用 $v_p(x!)$ 表示 $x!$ 里质因子 $p$ 的个数，根据 Legendre 公式：
$$
v_p(x!) = \sum_{i=1}^{\infty} \left\lfloor \frac{x}{p^i} \right\rfloor.
$$

那么 $A_d$ 里 $p$ 的幂次就是：
$$
V = v_p(n!) - v_p(d!) - d \times v_p(k!).
$$

- 如果 $V > 0$，说明 $A_d$ 含有至少一个 $p$ 因子，那它模 $p$ 就是 $0$。
- 如果 $V = 0$，说明分子分母跟 $p$ 互质，我们就可以放心地算它们“把 $p$ 因子都扔掉后”的值，然后再用逆元做除法。

#### 计算“去掉 $p$ 因子后的阶乘”

我们搞一个函数 $f(x)$，它就返回 $x!$ 把所有 $p$ 因子都去掉之后模 $p$ 的值。这玩意儿可以递归算。把 $x$ 写成 $x = a p + b$，其中 $0 \le b < p$，那么：
$$
f(x) \equiv (-1)^a \times f(a) \times f(b) \pmod p.
$$
这里用到了 Wilson 定理的推广：$(p-1)! \equiv -1 \pmod p$。

每次递归 $x$ 都会除以 $p$，深度不超过 $\log_p x$，非常快。$f(b)$ 因为 $b < p$，直接查我们预先造好的表就行；$f(a)$ 就递归调用。

我们事先对每个质数 $p$ 造出 $0$ 到 $p-1$ 的阶乘表 $fc[i] = i! \bmod p$，还有对应的逆元表 $iv[i]$。这样一来，$f(b)$ 就是 $fc[b]$，除法直接用逆元乘。

#### 计算 $S(n) \bmod p$

我们枚举 $n$ 的所有约数 $d$（复杂度 $O(\sqrt{n})$），对每个 $d$ 用上面的方法判断 $V$ 然后算值，累加起来就得到 $S(n) \bmod p$ 了。

### 合并答案

对四个质数 $p_1 = 2, p_2 = 13, p_3 = 5281, p_4 = 7283$ 分别求出余数 $r_1, r_2, r_3, r_4$，然后用 CRT 合并。设 $M = MOD - 1$，合并公式是：
$$
e = \sum_{i=1}^{4} r_i \times \frac{M}{p_i} \times \operatorname{inv}\left( \frac{M}{p_i} \bmod p_i, p_i \right) \bmod M.
$$
最后输出 $m^e \bmod MOD$ 就行。

### 代码

```cpp
#include <bits/stdc++.h>
using namespace std;

#define int long long

const int MD = 999999599;
const int M1 = MD - 1;
const int P[4] = {2, 13, 5281, 7283};
const int MX = 7300;

int fc[4][MX], iv[4][MX];

int pw(int a, int b, int m) {
    int r = 1 % m;
    while (b) {
        if (b & 1) r = r * a % m;
        a = a * a % m;
        b >>= 1;
    }
    return r;
}

int inv(int x, int p) { return pw(x, p - 2, p); }

void init() {
    for (int t = 0; t < 4; ++t) {
        int p = P[t];
        fc[t][0] = 1;
        for (int i = 1; i < p; ++i)
            fc[t][i] = fc[t][i - 1] * i % p;
        iv[t][p - 1] = inv(fc[t][p - 1], p);
        for (int i = p - 2; i >= 0; --i)
            iv[t][i] = iv[t][i + 1] * (i + 1) % p;
    }
}

int vp(int x, int p) {
    int c = 0;
    while (x) c += (x /= p);
    return c;
}

int fp(int x, int p, int t) {
    if (x < p) return fc[t][x];
    int a = x / p, b = x % p;
    int r = fp(a, p, t) * fc[t][b] % p;
    if (a & 1) r = r * (p - 1) % p;
    return r;
}

int ad(int n, int d, int p, int t) {
    int k = n / d;
    int v = vp(n, p) - vp(d, p) - d * vp(k, p);
    if (v > 0) return 0;
    int num = fp(n, p, t);
    int den = fp(d, p, t) * pw(fp(k, p, t), d, p) % p;
    return num * inv(den, p) % p;
}

int sm(int n, int p, int t) {
    int s = 0;
    for (int d = 1; d * d <= n; ++d) {
        if (n % d) continue;
        s = (s + ad(n, d, p, t)) % p;
        if (d * d != n)
            s = (s + ad(n, n / d, p, t)) % p;
    }
    return s;
}

int crt4(int r[4]) {
    int s = 0;
    for (int i = 0; i < 4; ++i) {
        int p = P[i];
        int mi = M1 / p;
        int ti = inv(mi % p, p);
        s = (s + r[i] * mi % M1 * ti) % M1;
    }
    return s;
}

signed main() {
    cin.tie(0)->sync_with_stdio(0);
    init();
    int T; cin >> T;
    while (T--) {
        int n, m; cin >> n >> m;
        int r[4];
        for (int i = 0; i < 4; ++i)
            r[i] = sm(n, P[i], i);
        int e = crt4(r);
        cout << pw(m % MD, e, MD) << '\n';
    }
    return 0;
}
```
