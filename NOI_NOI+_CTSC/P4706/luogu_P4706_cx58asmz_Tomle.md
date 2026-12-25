首先记 $c_i$ 为 $i$ 的质因子个数的奇偶性（质因子多次出现多次计算，如 $c_4=0$），首先如果 $\forall_{c_n=1},a_n=0$ 是必败的，因为后手总能使局面满足 $\forall_{c_n=1},a_n=0$。

可以转换成最先遇到 $\forall_{c_n=1},a_n=0$ 的人输。根据 Nim 游戏的结论，先手必胜相当于 $\bigoplus_{c_n=1}a_n\ne0$。

本题第一步会随机走，我们要计算多少种方案走之后 $\bigoplus_{c_n=1}a_n=0$。

记 $s=\bigoplus_{c_n=1}a_n$

我们枚举转移的边 $x\to y$，若 $c_x=1$，条件为 $a_x\bigoplus s<a_x$，否则条件为 $0<(a_y\bigoplus s)-a_y\le a_x$。

可以做到 $O(n\log\log n)$。

```cpp
void sieve() {
    rep(i, 2, n) {
        if (!np[i]) p[++pc] = i, c[i] = 1, mp[i] = i, f[i] = 1;
        for (int j = 1; i * p[j] <= n; j++) {
            np[i * p[j]] = 1;
            c[i * p[j]] = c[i] ^ 1;
            mp[i * p[j]] = p[j];
            if (i % p[j] == 0) { f[i * p[j]] = f[i]; break; }
            else f[i * p[j]] = f[i] + 1;
        }
    }
}
void solve() {
    rd(n); rep(i, 1, n) rd(a[i]);
    sieve();
    int st = 0, cc = 0, ans = 0;
    rep(i, 1, n) {
        if (c[i]) st ^= a[i];
        cc = (cc + 1ll * f[i] * a[i]) % mod;
    }
    rep(i, 1, n) {
        if (c[i]) {
            int tt = a[i] ^ st;
            if (tt < a[i]) ans += f[i];
        } else {
            vi vec;
            int j = i;
            while (j != 1) {
                if (vec.empty() || mp[j] != vec.back()) vec.pb(mp[j]);
                j /= mp[j];
            }
            for (auto d : vec) {
                int k = i / d;
                int tt = a[k] ^ st;
                if (tt > a[k] && tt - a[k] <= a[i]) ans++;
            }
        }
    }
    wrt(1ll * ans * qpw(cc, mod - 2) % mod), putchar(10);
}
```
