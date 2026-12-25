# Description
给定长 $n$ 的序列 $a_i$ 和常数 $m$，求以下式子：

$$\Big( \sum_{1\le i\le n}\sum_{1\le j\le n} \Big\lfloor \frac{m}{a_ia_j}\Big\rfloor \Big) \bmod 998244353$$

$1\le n\le 3\times 10^6,1\le a_i\le m\le 10^{12}$。

# Solution
考虑化为设 $x\le y\le z$，枚举所有 $xyz\le m$ 的三元对，其中一个为自由整数 $k$，剩下两位是 $a_i,a_j$ 有序对，显然只能枚举 $x,y$，考虑计 $z$ 的贡献。设 $c_t$ 为 $t$ 的出现次数，分类计数如下：

- $x=y=z$，有 $c_x^2$ 种选法。
- $x=y<z$，有 $c_x^2+2c_xc_z$ 种选法。
- $x<y=z$，有 $c_y^2+2c_xc_y$ 种选法。
- $x<y<z$，有 $2(c_xc_y+c_xc_z+c_yc_z)$ 种选法。

观察 $c_z$ 的系数为线性，容易写出 $z$ 的后缀和。其中 $l$ 为 $z$ 的上界，$F_t$ 为 $c_t$ 的前缀和：

$$W=2c_xc_y(l-y+1)+c_y^2+2(c_x+c_y)(F_l-F_y)$$

注意上式在 $x<y$ 时成立，$x=y$ 时需要换成：

$$W=c_y^2(l-y+1)+2c_y(F_l-F_y)$$

$l$ 可能很大 $F_t$ 显然开不下，设阈值 $B$ 只存 $t\le B$ 的 $c_t$ 和前缀和 $f_t$。对于 $t>B$ 维护 $g_s$ 为 $t\le \lfloor{\frac{m}{s}}\rfloor$ 的前缀和，即可直接查 $\lfloor \frac{m}{t}\rfloor$，显然这半边为 $O(\frac{m}{B})$。

显然 $g$ 可以后缀和算出，注意需要把 $f_B$ 加到所有 $g$ 上，取 $B=O(\sqrt m)$ 即可。

复杂度 $O(n+m^{2/3})$ 空间为 $O(\sqrt m)$，注意由于除法在瓶颈上，因此需要用浮点数乘法卡常，同时由于答案是 $O(n^2m)$ 的，可以只开 `__int128` 最后再取模，这样就能在 1s 内卡过了。

::::info[Code]
```cpp
#include <bits/stdc++.h>
using namespace std;

using i64 = long long;
using ui64 = unsigned long long;
using i128 = __int128;
using ui128 = unsigned __int128;
using f4 = float;
using f8 = double;
using f16 = long double;

template<class T>
bool chmax(T &a, const T &b){
    if(a < b){ a = b; return true; }
    return false;
}

template<class T>
bool chmin(T &a, const T &b){
    if(a > b){ a = b; return true; }
    return false;
}

namespace Fastio {}
using Fastio::qin;
using Fastio::qout;

constexpr int MOD = 998244353;
constexpr f8 EPS = 1e-15;
i64 isqrt(i64 x) {
    i64 r = sqrt(x);
    while ((r + 1) * (r + 1) <= x) r++;
    while (r * r > x) r--; return r;
}

signed main() {
    int n; i64 m; qin >> n >> m; int B = isqrt(m);
    vector<int> c(B + 5), f(B + 5), g(B + 5);
    for (int i = 0; i < n; i++) {
        i64 x; qin >> x;
        if (x <= B) c[x]++; else g[m / x]++;
    }
    for (int i = 1; i <= B; i++) f[i] = f[i - 1] + c[i];
    g[B + 1] = f[B]; for (int i = B; i; i--) g[i] += g[i + 1];
    vector<f8> inv(B + 5);
    for (int i = 1; i <= B; i++) inv[i] = (1 + EPS) / i;
    i128 ans = 0;
    for (int x = 1; (i64)x * x * x <= m; x++) {
        i64 q = i64(m * inv[x]); int mx = isqrt(q); i64 lim = i64(q * inv[x]);
        ans += i128(c[x]) * c[x] * (lim - x + 1)
        + c[x] * 2 * i128((lim <= B ? f[lim] : g[x * x]) - f[x]);
        for (int y = x + 1; y <= mx; y++) {
            lim = i64(q * inv[y]);
            ans += i128(c[x]) * c[y] * 2 * (lim - y + 1) + i128(c[y]) * c[y]
                + (c[x] + c[y]) * 2 * i128((lim <= B ? f[lim] : g[x * y]) - f[y]);
        }
    }
    qout << (ans % MOD);
    return 0;
}
```
::::
