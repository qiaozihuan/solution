特判 $a = 0$ 或 $b = 0$ 的情况。

首先有 $F_n = af_{n-1}+bf_n$，其中 $f_n$ 为斐波那契数列，$f_0 = 0, f_1 = 1$。令 $b \gets -b$，则要求最小的 $p$ 使得
$$af_{p-1}\equiv bf_p \pmod m$$
$m$ 不一定是质数，尝试化简：
令 $d = \gcd(a, b, m)$，$a'=\frac ad, b' = \frac bd, m'=\frac md$，则要求
$$a'f_{p-1}\equiv b'f_p \pmod {m'}$$
再令 $d' = \gcd(b', m')$，我们有 $a' \perp d'$。所以有 $d' \mid f_{p-1}$，令 $b''=\frac {b'}{d'}, m''=\frac{m'}{d'}$，这样就保证了 $b''$ 有逆元。
$$a'(b'')^{-1}\frac{f_{p-1}}{d'}\equiv f_p \pmod {m''}$$
由于斐波那契数列满足 $f_{p-1}\perp f_p$，所以 $\gcd(\frac{f_{p-1}}{d'}, m'')\perp f_p$，又由于 $\gcd(\frac{f_{p-1}}{d'}, m'') \mid f_p$，我们有 $\gcd(\frac{f_{p-1}}{d'}, m'')=1$。
$$a'(b'')^{-1}\equiv f_p\left(\frac{f_{p-1}}{d'}\right)^{-1} \pmod{m''}$$
所以我们需要找到最小的 $p$ 满足上式。考虑直接预处理所有 $d, d', p$，用哈希解决，由于模 $m$ 意义下斐波那契数列的循环节长度 $\le 6m$ 且为纯循环，时间复杂度为 $m$ 所有约数的约数和之和乘上哈希表的复杂度，应该不能过。

但是由于 $\gcd(\frac{f_{p-1}}{d'}, m'')=1$，我们有 $d' = \gcd(f_{p-1},m')$。所以只要枚举 $d, p$ 即可，时间复杂度 $\mathcal{O}((n+\sigma(m))\log m)$，$\log m$ 是因为用 std::map 当哈希表。

我们证明 $\sigma(m) = \mathcal{O}(m\log\log m)$，考虑 $m = \prod p_i^{\alpha_i}$：
$$\sigma(m)=\prod\frac{p_i^{\alpha_i+1}-1}{p_i-1}$$
$$\le\prod\frac{p_i^{\alpha_i+1}}{p_i-1}$$
$$=m\prod(1+\frac{1}{p_i-1})$$
$$\le m\prod \exp(\frac 1{p_i-1})$$
$$=m \exp(\sum\frac 1{p_i-1})$$
$$\sum\frac 1{p_i-1}-\frac 1{p_i} \le \sum\frac 1{i-1}-\frac 1i<1$$
所以
$$\exp(\sum\frac 1{p_i-1}) < \exp(1+\sum\frac 1{p_i}) = e\exp(\sum\frac1{p_i})$$
$p_i$ 为质数序列的一个前缀时，设 $p_i$ 最大为 $n$，则质数倒数和为 $\ln\ln n+\mathcal{O}(1)$。
所以 $\sigma(m)=\mathcal{O}(m\exp(\ln\ln n))=\mathcal{O}(m\log n)$。而 $n \le$ 第 $\log m$ 小的质数 $=\mathcal{O}(\log m \log\log m)$，所以 $\sigma(m) = \mathcal{O}(m \log\log m)$。

总时间复杂度近似可以看成 $\mathcal{O}((n + m\log\log m) \log m)$。
```cpp
namespace Loop1st {
int n, m, f[N * 6];
map<array<int, 3>, int>mp;
void exgcd(ll a, ll b, ll &x, ll &y) {
    if (!b) { x = 1, y = 0; return ; }
    exgcd(b, a % b, y, x); y -= (a / b) * x;
}
int inv(int x, int mod) { ll p, q; exgcd(x, mod, p, q); return (p % mod + mod) % mod;}
void Main(int tc) {
    cin >> n >> m;
    f[1] = 1;
    for (int d = 1; d < m; d++) if (m % d == 0) {
        for (int p = 2;; p++) {
            f[p] = (f[p - 1] + f[p - 2]) % (m / d);
            if (f[p - 1] == 0 && f[p] == 1) break;
            if (!f[p - 1] || !f[p]) continue; // 此时另一个数肯定不是 0，除非 a = 0 或 b = 0 一定不合法，a = 0 或 b = 0 会特判
            int d2 = __gcd(f[p - 1], m / d), val = (ll)f[p] * inv(f[p - 1] / d2, m / d / d2) % (m / d / d2);
            if (!mp.count({d, d2, val})) mp[{d, d2, val}] = p;
        }
    }
    for (int i = 1; i <= n; i++) {
        int a, b; cin >> a >> b;
        if (a == 0) { cout << "0\n"; continue; }
        if (b == 0) { cout << "1\n"; continue; }
        b = (m - b) % m;
        int d = __gcd(a, __gcd(b, m)), d2 = __gcd(b / d, m / d), val = (ll)a / d * inv(b / d / d2, m / d / d2) % (m / d / d2);
        if (mp.count({d, d2, val})) cout << mp[{d, d2, val}] << '\n';
        else cout << "-1\n";
    }
}

}
```
