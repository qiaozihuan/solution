验题人题解。


容易想到使用 OGF 描述“原神序列”的计数。对于求和指标 $i$，其对应的生成函数为 $1+z^i + z^{2i} + \cdots + z^{mi} = \dfrac{1}{1-z^i} - z^{i(m+1)}\dfrac{1}{1-z^i} = \dfrac{1-z^{i(m+1)}}{1 - z^i}$。

令 $F(z^i) = \dfrac{1-z^{i(m+1)}}{1 - z^i}$，那么 $\sum_{i = 1}^n i\cdot a_i = S$ 的答案即为 $[z^S] \prod_{i = 1}^n F(z^i)$。设 $G(z) = \prod_{i = 1}^n F(z^i)$。

而题目要求对 $G$ 中所有 $n$ 的非负整数倍的下标 $S$ 进行求和，容易想到单位根反演的技巧。具体而言，将 $\omega^0, \omega^1, \omega^2, \cdots, \omega^{n-1}$ 代入求和，也就是求 $\dfrac{1}{n}\sum_{k = 0}^{n-1}G(\omega^k)$ 在 $10^9 + 7$ 模意义下的值。其中 $\omega$ 表示 $n$ 次单位根。

考虑先从 $G$ 开始推式子：令 $\alpha = \omega^k$，则：

$$\begin{aligned}G(\alpha) & = \prod_{i = 1}^n F(\alpha^i) \\  & = \prod_{i = 1}^n \dfrac{1-\alpha^{i(m+1)}}{1 - \alpha^i} \\  & = \prod_{i = 1}^n (1+\alpha^i + \alpha^{2i} + \cdots + \alpha^{mi})\end{aligned}$$

由于 $n$ 次单位根的若干次幂构成了 $n$ 阶循环群，所以以 $\alpha = \omega^k$ 为生成元的循环群，阶一定是 $h = \dfrac{n}{\gcd(n, k)}$。有性质：
- 当 $h\mid i$ 时，根据阶的性质，有 $\alpha^i = 1$。因此连乘积里和式的值是 $(m+1)$。
- 当 $h\nmid i$ 时，在长度为 $h$ 的周期中，对其封闭形式 $\dfrac{1-\alpha^{i(m+1)}}{1 - \alpha^i}$ 进行研究。式子变为如下形式：

$$\begin{aligned}\prod_{1\le i \le n, h\nmid i} \dfrac{1-\alpha^{i(m+1)}}{1 - \alpha^i} &= (\prod_{i =1}^{h-1}\dfrac{1-\alpha^{i(m+1)}}{1 - \alpha^i})^{\frac{n}{h}}\\ \end{aligned}$$

下文中，令 $H(\alpha) = \prod_{i =1}^{h-1}\dfrac{1-\alpha^{i(m+1)}}{1 - \alpha^i}$。

对于 $H(\alpha)$ 中的分母而言，所有的 $\alpha^i$ 都是 $h$ 阶循环群 $\langle \alpha\rangle$ 的非零元。对于分子中的 $\alpha^{m+1}$ 项而言，所有的 $\alpha^{i(m+1)}$ 都是 $l$ 阶循环群 $\langle \beta\rangle$ 的元素。其中 $\beta = \alpha^{m+1}, l = \dfrac{h}{\gcd(h, m + 1)}$。

当 $\gcd(h, m + 1)\ne 1$ 时，必然有 $l < h$，此时必然存在一个 $i$，使得 $\alpha^{i(m+1)} = 1$，分子为 $0$，整个连乘积的值为 $0$。

因此只有 $\gcd(h, m + 1)= 1$ 时，$H(\alpha)$ 才非零。此时两个循环群 $\langle \alpha\rangle,\langle \beta\rangle$ 是同构的，因此分母的值等于分子的值，$H(\alpha) = 1$。

整理式子，可知 $H(\alpha) = [\gcd(h, m + 1)= 1]$。因此 $G(\alpha) = (m+1)^{\frac{n}{h}}[\gcd(h, m + 1)= 1]$。

代入回原式可得：

$$\begin{aligned}\dfrac{1}{n}\sum_{k = 0}^{n-1}G(\omega^k) &= \dfrac{1}{n}\sum_{k = 0}^{n-1}(m+1)^{\frac{n}{h}}[\gcd(h, m + 1)= 1]\\&=\dfrac{1}{n} \sum_{1\le h \le n, h\mid n} (m+1)^{\frac{n}{h}} [\gcd(h, m + 1)= 1]\sum_{0\le k < n}[\gcd(n, k) = \dfrac{n}{h}] \\  &= \dfrac{1}{n}\sum_{1\le h \le n, h\mid n} (m+1)^{\frac{n}{h}} [\gcd(h, m + 1)= 1] \sum_{0\le k < n}[\gcd(h, \dfrac{k}{h}) = 1] \\ &= \dfrac{1}{n}\sum_{1\le h \le n, h\mid n} (m+1)^{\frac{n}{h}} [\gcd(h, m + 1)= 1] \varphi(h)\\ \end{aligned}$$

显然可以在 $O(\sqrt n)$ 的时间内枚举 $n$ 的约数，结合快速幂 / 光速幂快速计算这个式子的值。总体时间复杂度 $O(T\sqrt n)$。

一些细节上的处理：
- 当 $p\mid n$ 时，$n$ 的逆元不存在。此时需要进行一些处理：令 $n = ap, S = bp$，其中 $S$ 表示乘逆元之前的答案。那么真正的答案是 $\dfrac{S}{n} \equiv \dfrac{b}{a} \pmod p$。由于 $a < p$，因此一定存在逆元，我们只需要求出 $b$ 的值即可。这部分我们可以求出 $S$ 在模 $p^2$ 意义下的答案 $S'$ 来解决，即 $bp\equiv S'\pmod p$，如果要使得答案不为 $0$，必然有 $S\bmod p^2 \ne 0$，所以 $p\mid S'$，可得 $b \equiv \dfrac{S'}{p}\pmod p$。
- 欧拉函数的计算不能使用线性筛，且不能暴力计算。此时需要先将 $n$ 质因数分解，然后用 DFS 去枚举所有约数以及处理欧拉函数的计算。
- $10^{13}$ 内最大的约数个数只有大约 $10^4$ 个，因此使用光速幂预处理是不优的，常数很大，会被卡掉。还不如对每个约数跑一次快速幂要来的快。时间复杂度为 $O(T(\max\{d(n)\}\log p + \sqrt n))$。


```cpp
#include <bits/stdc++.h>
#include <bits/extc++.h>
#define fi first
#define se second
#define eb(x) emplace_back(x)
#define pb(x) push_back(x)
#define lc(x) (tr[x].ls)
#define rc(x) (tr[x].rs)
using namespace std;
using namespace __gnu_pbds;
typedef long long ll;
typedef unsigned long long ull;
typedef unsigned int uint;
typedef long double ldb;
typedef __int128 i128;
using pi = pair<int, int>;
const ll mod[2] = {ll(1e9 + 7), ll(1e9 + 7) * ll(1e9 + 7)};
const int N = 3162277 + 10;
ll st, n, m, p[N], ptot[N], cnt, phi, ans, dvd;

inline ll qpow(ll a, ll b) {
    ll res = 1;
    while(b) {
        if(b & 1) res = (i128(res) * a) % mod[st];
        b >>= 1;
        a = (i128(a) * a) % mod[st];
    }
    return res;
}

inline void factorize() {
    ll cur = n;
    for(ll x = 2; x <= cur / x; x++) {
        if(cur % x == 0) {
            if(m % x) {
                p[++cnt] = x;
                ptot[cnt] = 0;
            }
            while(cur % x == 0) {
                if(m % x) ptot[cnt]++;
                cur /= x;
            }
        }
    }
    if(cur > 1) {
        if(m % cur) {
            p[++cnt] = cur;
            ptot[cnt] = 1;
        }
    }
}

inline void add(ll &x, ll val) {
    x += val;
    if(x >= mod[st]) x -= mod[st];
}

inline void dfs(int pos) {
    if(pos == cnt + 1) {
        add(ans, ll(i128(phi) * qpow(m, dvd) % mod[st]));
        return;
    }
    ll oriphi = phi, oridvd = dvd;
    for(int i = 0; i <= ptot[pos]; i++) {
        dfs(pos + 1);
        if(i == ptot[pos]) break;
        phi = (i128(phi) * (p[pos] - (i == 0))) % mod[st];
        dvd /= p[pos];
    }
    phi = oriphi;
    dvd = oridvd;
}

inline void solve()
{
    cin >> n >> m;
    st = (n % mod[0] == 0);
    cnt = 0;
    m++;
    dvd = n;
    ans = 0;
    phi = 1;
    factorize();

    dfs(1);

    if(st) {
        if(ans == 0) {
            cout << "0\n";
            return;
        }
        ll a = (n / mod[0]) % mod[0], b = (ans / mod[0]) % mod[0];
        cout << ll(i128(b) * qpow(a, mod[0] - 2) % mod[0]) << "\n";
    }
    else {
        cout << ll(i128(ans) * qpow(n % mod[0], mod[0] - 2) % mod[0]) << "\n";
    }
}

int main()
{
    //freopen("sample.in", "r", stdin);
    //freopen("sample.out", "w", stdout);
    ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
    int T;
    cin >> T;
    while(T--) solve();
    return 0;
}
```
