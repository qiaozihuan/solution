这道题可以用 **Lucas 定理 + 数位 DP** 解决。关键是先证明士兵不影响答案，再把所求概率转化为二项式系数的前缀和。

设两名英雄分别需要受到 $X=\lceil x/10\rceil$、$Y=\lceil y/10\rceil$ 次攻击才会死亡，代码中用 `(x + 9) / 10` 和 `(y + 9) / 10` 计算。

两名英雄都存活时，无论还有多少士兵，每次攻击选中两名英雄的概率始终相同。即使中途有士兵死亡，这种对称性也不会改变。因此，**下一次攻击到英雄时，攻击到双方的概率各为 $1/2$**。删去所有攻击士兵的操作后，整个过程就等价于不断抛一枚公平硬币：一面攻击己方英雄，另一面攻击敌方英雄，直到某一方死亡。士兵的生命值读入后可以直接忽略。

接下来，把这个抛硬币的过程补足为固定的 $N=X+Y-1$ 次；即使某名英雄已经死亡，也继续生成后面的硬币结果，只用于计数。这 $N$ 次中至少有一方达到了死亡所需的攻击次数，而双方不可能同时达到，因为那至少需要 $X+Y$ 次攻击。于是，敌方先死亡，当且仅当这 $N$ 次中攻击己方的次数不超过 $X-1$。令 $M=X-1$，所求概率为

$$
P=\frac{1}{2^N}\sum_{i=0}^{M}\binom Ni.
$$

由于 $p$ 是奇质数，$2^N$ 一定存在模 $p$ 的逆元。现在只需要快速求出组合数前缀和，而 $N$ 最大接近 $2\times 10^8$，不能逐项枚举。

将 $N$ 和枚举变量 $i$ 写成 $p$ 进制，分别记各位数字为 $n_j$ 和 $i_j$。根据 Lucas 定理，

$$
\binom Ni\equiv\prod_j\binom{n_j}{i_j}\pmod p,
$$

其中 $i_j>n_j$ 时，该位组合数为 $0$。这意味着每个 $i$ 的贡献可以拆成各位贡献的乘积，因此可以通过数位 DP，对所有满足 $0\le i\le M$ 的数求和。

从高位向低位处理，将 $M$ 补前导零至与 $N$ 等长。维护两个状态，它们记录的都是**当前已处理各位的组合数乘积之和**：

- `less`：已经选出的前缀严格小于 $M$ 的对应前缀。
- `equal`：已经选出的前缀等于 $M$ 的对应前缀。

初始时还没有处理任何一位，所以 `less = 0`、`equal = 1`，其中 $1$ 对应空乘积。

假设当前位中，$N$ 的数字为 $a$，$M$ 的数字为 $b$。对于已经小于上界的前缀，当前位可以任意选择，其贡献之和为 $\sum_{t=0}^{p-1}\binom at=2^a$。对于仍等于上界的前缀，当前位选择 $t<b$ 就会变成严格小于，选择 $t=b$ 则继续保持相等。因此转移为

$$
\begin{aligned}
\text{less}'&=
\text{less}\cdot 2^a+
\text{equal}\cdot\sum_{t=0}^{b-1}\binom at
\pmod p,\\
\text{equal}'&=
\text{equal}\cdot\binom ab
\pmod p.
\end{aligned}
$$

计算求和时只需要枚举到 $\min(a,b-1)$，因为其他项都是 $0$。这两种状态恰好覆盖所有不超过上界的前缀，转移又乘上了 Lucas 定理中当前位的贡献，所以处理完所有位后，`less + equal` 就是所需的组合数前缀和。

预处理 $0$ 到 $p-1$ 的阶乘、逆阶乘和 $2$ 的幂，即可 $O(1)$ 计算每个小组合数。最终答案为

$$
\boxed{
(\text{less}+\text{equal})\cdot
\left(\frac{p+1}{2}\right)^N\bmod p
},
$$

因为 $(p+1)/2$ 就是 $2$ 模 $p$ 的逆元。

设 $L=\lfloor\log_p N\rfloor+1$ 为 $N$ 的 $p$ 进制位数。每组数据预处理需要 $O(p)$，数位 DP 需要 $O(pL)$，快速幂需要 $O(\log N)$，读入士兵需要 $O(k)$。因此每组总时间复杂度为 $O(pL+\log N+k)$，空间复杂度为 $O(p+L)$。

下面是完整的 C++17 代码：

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int p;
vector<ll> fac, ifac, pw2;

ll qpow(ll a, ll b) {
    ll res = 1;
    while (b > 0) {
        if (b & 1) res = res * a % p;
        a = a * a % p;
        b >>= 1;
    }
    return res;
}

void init() {
    fac.assign(p, 1);
    ifac.assign(p, 1);
    pw2.assign(p, 1);

    for (int i = 1; i < p; ++i) {
        fac[i] = fac[i - 1] * i % p;
        pw2[i] = pw2[i - 1] * 2 % p;
    }

    ifac[p - 1] = qpow(fac[p - 1], p - 2);
    for (int i = p - 1; i >= 1; --i) {
        ifac[i - 1] = ifac[i] * i % p;
    }
}

// 这里只计算 0 <= n < p 的组合数。
ll C(int n, int r) {
    if (r < 0 || r > n) return 0;
    return fac[n] * ifac[r] % p * ifac[n - r] % p;
}

// 返回 sum_{i=0}^m C(n, i) mod p，其中 0 <= m <= n。
ll prefix_sum(ll n, ll m) {
    vector<int> dn, dm;
    do {
        dn.push_back(n % p);
        dm.push_back(m % p);
        n /= p;
        m /= p;
    } while (n > 0);

    ll less = 0, equal = 1;
    for (int i = (int)dn.size() - 1; i >= 0; --i) {
        int a = dn[i], b = dm[i];

        ll s = 0;
        for (int j = 0; j < b && j <= a; ++j) {
            s = (s + C(a, j)) % p;
        }

        // 已经小于上界的前缀，本位可以任取；
        // 等于上界的前缀，可以在本位变小或继续保持相等。
        less = (less * pw2[a] + equal * s) % p;
        equal = equal * C(a, b) % p;
    }

    return (less + equal) % p;
}

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int T;
    cin >> T;

    while (T--) {
        ll x, y;
        int k;
        cin >> x >> y >> p >> k;

        for (int i = 0; i < k; ++i) {
            ll a;
            cin >> a;
        }

        ll X = (x + 9) / 10;
        ll Y = (y + 9) / 10;
        ll n = X + Y - 1;

        init();

        ll ans = prefix_sum(n, X - 1);
        ll inv2 = (p + 1) / 2;
        ans = ans * qpow(inv2, n) % p;

        cout << ans << '\n';
    }

    return 0;
}
```
