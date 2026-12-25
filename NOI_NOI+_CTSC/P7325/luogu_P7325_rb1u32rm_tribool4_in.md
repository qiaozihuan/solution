由于 $a,b$ 会变化，考虑找到一个与其无关的信息进行预处理。于是应当想到性质：设 $f_i$ 表示斐波那契数列第 $i$ 项（$f_{-1}=1,f_0=0,f_1=1$），有 $F_i=af_{i-1}+bf_i$。

于是式子可以写为 $af_{i-1}+bf_i\equiv 0\pmod m$。如果 $m$ 为质数可以直接写为 $\frac{a}{b}\equiv-\frac{f_i}{f_{i-1}}\pmod m$ 可以直接预处理。但是由于 $m$ 不一定是质数且不一定有 $\gcd(b,m)=\gcd(f_{i-1},m)=1$，不一定存在逆元。需要考虑如何使得所有值均与 $m$ 互质。

首先两边同时除以 $d=\gcd(a,b,m)$，令 $a\gets \frac{a}{d},b\gets -\frac{b}{d},m\gets \frac{m}{d}$，此时 $\gcd(a,b,m)=1$，于是有 $af_{i-1}\equiv bf_i\pmod m$。此时仍然可能不存在逆元。

注意到有性质 $\forall i,\gcd(f_i,f_{i-1})=1$。此时再考虑 $p=\gcd(f_i,m)$，由于 $\gcd(f_i,f_{i-1})=1$ 因此有 $p\mid\gcd(a,m)$（在等式左侧，因数 $p$ 只能由 $a$ 来贡献）；同时由于 $\gcd(a,b,m)=1$ 即 $b$ 与 $\gcd(a,m)$ 互质，若 $\frac{\gcd(a,m)}{p}>1$ 则等式右侧一定不含这个因数，因此 $p=\gcd(f_i,m)=\gcd(a,m)$；同理可以证明 $q=\gcd(f_{i-1},m)=\gcd(b,m)$。

此时两边可以同除以 $pq$，得到 $\frac{a}{p}\frac{f_{i-1}}{q}\equiv\frac{b}{q}\frac{f_i}{p}\pmod {\frac{m}{pq}}$，这时候就可以大胆移项了，得到 $\frac{a}{p}(\frac{b}{q})^{-1}\equiv\frac{f_i}{p}(\frac{f_{i-1}}{q})^{-1}\pmod {\frac{m}{pq}}$。

综上，首先预处理考虑枚举 $d$，对于模 $\frac{m}{d}$ 下的 $f_i$ 进行枚举（可以证明循环节为 $O(\frac{m}{d})$），对于四元组存储映射 $(\frac{m}{d},p,q,\frac{f_i}{p}(\frac{f_{i-1}}{q})^{-1})\to i$。对于询问直接求出 $d,p,q,\frac{a}{p}(\frac{b}{q})^{-1}$ 查询即可。

```cpp
#include <bits/stdc++.h>
using namespace std;
const int N = 1e5 + 10;
int n, m;
void exgcd(int a, int b, int &x, int &y) {
    if (b == 0) return x = 1, y = 0, void();
    return exgcd(b, a % b, y, x), y -= (a / b) * x, void();
}
int inv(int a, int m) {
    static int x, y;
    return exgcd(a, m, x, y), (x % m + m) % m;
}
map<tuple<int, int, int, int>, int> mp;
void init() {
    for (int m0 = 2; m0 <= m; m0++) {
        if (m % m0) continue;
        for (int i = 0, x = 1, y = 0, t;; i++) {
            if (x && y) {
                int p = __gcd(m0, y), q = __gcd(m0, x);
                int m1 = m0 / p / q, k = 1ll * (y / p) * inv(x / q, m1) % m1;
                if (!mp.count(tie(m0, p, q, k))) mp[tie(m0, p, q, k)] = i;
            }
            t = x, x = y, (y += t) %= m0;
            if (x == 1 && y == 0) break;
        }
    }
}
int main() {
    ios::sync_with_stdio(false);
    cin.tie(0), cout.tie(0);
    cin >> n >> m;
    init();
    for (int i = 1, a, b; i <= n; i++) {
        cin >> a >> b;
        b = (m - b) % m;
        if (a == 0) {
            cout << "0\n";
            continue;
        }
        if (b == 0) {
            cout << "1\n";
            continue;
        }
        int d = __gcd(m, __gcd(a, b)), m0 = m / d;
        a /= d, b /= d;
        int p = __gcd(m0, a), q = __gcd(m0, b);
        int m1 = m0 / p / q, k = 1ll * (a / p) * inv(b / q, m1) % m1;
        if (mp.count(tie(m0, p, q, k))) cout << mp[tie(m0, p, q, k)] << '\n';
        else cout << "-1\n";
    }
    return 0;
}
```
