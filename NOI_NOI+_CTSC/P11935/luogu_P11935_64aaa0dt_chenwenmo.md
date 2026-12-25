## [P11935 [CrCPC 2024] 萌萌交互题](https://www.luogu.com.cn/problem/P11935)

赛时选择的最优策略是，初始全部猜 $1$，然后哪些位置不对就同时 $+1$，不断重复，这样不会浪费步数。显然最小步数就是 $\max a_i$。

考虑枚举最大值 $i$，再枚举最大值有 $j$ 位置，算出方案数，再乘上 $i$，

$\sum_{i=1}^{k} i\sum_{j=1}^{n} \binom{n}{j}(i-1)^{n-j}$，

$\sum_{i=0}^{k-1} (i+1)\sum_{j=1}^{n} \binom{n}{j}i^{n-j}$，

$\sum_{i=0}^{k-1} (i+1)[(\sum_{j=0}^{n} \binom{n}{j}i^{n-j}) - i^n]$，

$\sum_{i=0}^{k-1} (i+1)[(i+1)^n-i^n]$，

$\sum_{i=0}^{k-1} (i+1)^{n+1} - \sum_{i=0}^{k-1} (i+1)i^n$，

$\sum_{i=0}^{k-1} (i+1)^{n+1} - \sum_{i=0}^{k-1} i^{n+1} - \sum_{i=0}^{k-1} i^n$，

$k^{n+1} - \sum_{i=0}^{k-1} i^n$，

后面那项就是拉插的经典运用。[CF622F](https://www.luogu.com.cn/problem/CF622F)

最终答案就是这个式子除以 $k^n$。

复杂度 $O(n)$。

```cpp
#include <bits/stdc++.h>
using namespace std;
using LL = long long;
using ULL = unsigned long long;
using LD = long double;
using PII = pair<int, int>;

const int N = 1e6 + 5, MOD = 1e9 + 7, INF = 2e9;

int n, k, ans;

int fpow(int a, int b) {
    int ans = 1;
    for (; b; b >>= 1) {
        if (b & 1) ans = (LL)ans * a % MOD;
        a = (LL)a * a % MOD;
    }
    return ans;
}

namespace LAGR {
int prime[N], vis[N], cnt, p[N], fact[N], inv[N], pre[N], suf[N];

void init() {
    p[1] = 1;
    for (int i = 2; i <= n + 2; i++) {
        if (!vis[i]) {
            vis[i] = i;
            prime[++cnt] = i;
            p[i] = fpow(i, n);
        }
        for (int j = 1; j <= cnt && prime[j] <= (n + 2) / i; j++) {
            vis[prime[j] * i] = prime[j];
            p[prime[j] * i] = (LL)p[prime[j]] * p[i] % MOD;
            if (i % prime[j] == 0) break;
        }
    }
    fact[0] = 1;
    for (int i = 1; i <= n + 2; i++) fact[i] = (LL)fact[i - 1] * i % MOD;
    inv[n + 2] = fpow(fact[n + 2], MOD - 2);
    for (int i = n + 1; i >= 0; i--) inv[i] = (LL)inv[i + 1] * (i + 1) % MOD;
}

inline int calc(int n, int m) { // 计算 \sum_{i = 1}^{n} i^m
    pre[0] = 1;
    for (int i = 1; i <= m + 2; i++) pre[i] = (LL)pre[i - 1] * (n - i) % MOD;
    suf[m + 3] = 1;
    for (int i = m + 2; i >= 1; i--) suf[i] = (LL)suf[i + 1] * (n - i) % MOD;
    int y = 0, ans = 0, op = ((m + 1) % 2) ? -1 : 1;
    for (int i = 1; i <= m + 2; i++) {
        y = (y + p[i]) % MOD;
        ans = (ans + (LL)op * pre[i - 1] % MOD * suf[i + 1] % MOD * inv[i - 1] % MOD * inv[m + 2 - i] % MOD * y) % MOD;
        op = -op;
    }
    return (ans + MOD) % MOD;
}
} using LAGR::calc;

int main() {
    cin >> n >> k;
    LAGR::init();
    ans = ((fpow(k, n + 1) - calc(k - 1, n)) % MOD + MOD) % MOD;
    cout << (LL)ans * fpow(fpow(k, n), MOD - 2) % MOD << '\n';
    return 0;
}
```
