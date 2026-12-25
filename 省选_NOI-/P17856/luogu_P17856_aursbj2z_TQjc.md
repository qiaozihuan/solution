### 题目大意

Alice 和 Bob 各有 $n$ 个奶龙，Alice 能看到 Bob 的出牌并采用最优策略。Alice 想要恰好赢 $k$ 局，求在 Alice 的奶龙集合随机生成的情况下，Alice 获胜的概率对 $998244353$ 取模。需要对 $k \in [0, n]$ 逐一输出。

### 思路

将 Alice 拥有的数看作正号，Bob 的看作负号，在 $1 \sim 2n$ 的数轴上形成一条步长为 $1$ 的折线。
由于 Alice 是后手且能看到 Bob 出牌，对于双方给定的牌组，Alice 能获胜的局数是一个连续的区间。经典的结论（类似卡特兰数/反射原理的推导）指出：Alice 恰好能赢 $k$ 局的合法集合数量，可以用组合数来表示。

具体地，Alice 能获胜（即胜局数 $\ge k$ 或者恰好 $k$ 的范围满足该式）的集合方案数可以通过反射原理计算：
所有可能的选择集合方案数为 $\binom{2n}{n}$。除去不合法的情况（即路径触碰或越过了特定的边界），可以推导出 Alice 恰好赢 $k$ 局的集合数公式为：
$\binom{2n}{n} - \binom{2n}{n+k+1} - \binom{2n}{k-1}$
（注：组合数在上下界越界时视为 $0$）。
因此，胜率即为该方案数除以总方案数 $\binom{2n}{n}$。预处理阶乘和逆元后，对于 $k = 0 \dots n$，直接套用公式计算即可。

### 代码

```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
const int P = 998244353;
const int MAXN = 4000005;
ll fac[MAXN], invfac[MAXN];

ll modpow(ll a, ll b) {
    ll r = 1;
    while (b) {
        if (b & 1) r = r * a % P;
        a = a * a % P;
        b >>= 1;
    }
    return r;
}

void init(int n) {
    fac[0] = 1;
    for (int i = 1; i <= n; i++) fac[i] = fac[i - 1] * i % P;
    invfac[n] = modpow(fac[n], P - 2);
    for (int i = n; i >= 1; i--) invfac[i - 1] = invfac[i] * i % P;
}

ll C(int n, int r) {
    if (r < 0 || r > n) return 0;
    return fac[n] * invfac[r] % P * invfac[n - r] % P;
}

int main() {
    ios::sync_with_stdio(false);
    cin.tie(0);
    int n;
    cin >> n;
    init(2 * n);
    ll total = C(2 * n, n);
    ll inv = modpow(total, P - 2);
    for (int k = 0; k <= n; k++) {
        ll f = (total - C(2 * n, n + k + 1) - C(2 * n, k - 1) + 2 * P) % P;
        cout << f * inv % P << '\n';
    }
    return 0;
}
```
