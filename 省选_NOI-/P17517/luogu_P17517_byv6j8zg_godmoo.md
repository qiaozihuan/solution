简单套路题。所以 4s 是想放单次询问 $\mathcal O(\sqrt n)$ 的吗&#x1F914;

记 $a / b = \lfloor\frac{a}{b}\rfloor$。根式默认向下取整。

不难发现 $n = ab ^ 2$ 中 $a$ 最小当且仅当 $a$ 是 square free number，可以通过 $\mu ^ 2$ 判定，故可以将 $f(n)$ 写为和式形式：

$$f(n) = \sum_{a \mid n} \mu ^ 2(a)a.$$

考察 $f$ 的前缀和：

$$\begin{align*}
\Sigma f(n) &= \sum_{b = 1} ^ {\sqrt n} \sum_{a = 1} ^ {n / b ^ 2} \mu ^ 2(a) a \\
&= \sum_{b = 1} ^ {\sqrt n} \sum_{a = 1} ^ {n / b ^ 2} a \sum_{d ^ 2 \mid a} \mu(d) \\
&= \sum_{b = 1} ^ {\sqrt n} \sum_{d = 1} ^ {\sqrt n} \mu(d) d ^ 2 \sum_{a = 1} ^ {n / b ^ 2d ^ 2} a \\
&= \sum_{b = 1} ^ {\sqrt n} \sum_{d = 1} ^ {\sqrt n} \mu(d) d ^ 2 \cdot \Sigma\mathbf{id}(n / b ^ 2d ^ 2) \\
&= \sum_{T = 1} ^ {\sqrt n} ((\mu \cdot \mathbf{id}_2) * 1)(T) \cdot \Sigma\mathbf{id}(n / T ^ 2).
\end{align*}$$

第一行到第二行是经典套路 $\mu ^ 2(n) = \sum_{d ^ 2 \mid n} \mu(d)$。怎么计算？$(\mu \cdot \mathbf{id}_2) * 1$ 是积性函数，可以线性筛出。而对于单次询问，$n / T ^ 2$ 仅有 $\mathcal O(n ^ {1 / 3})$ 种取值（分别考虑 $T \le n ^ {1 / 3}$ 和 $T \le n ^ {1 / 3}$ ），故类似整除分块算即可，总时间复杂度 $\mathcal O(\sqrt n + qn ^ {1 / 3})$。哦对了指数上的 $1 / 3$ 不是取整&#x1F621;

参考实现由 DeepSeek 完成。（

::::success[Code]
```cpp
#include <bits/stdc++.h>
using namespace std;

typedef long long ll;
const int MAXN = 1000005;
const ll MOD = 998244353;
const ll INV2 = 499122177; // 2 在模 998244353 下的逆元

ll h[MAXN], H[MAXN];
vector<int> primes;
bool is_comp[MAXN];

// 线性筛预处理 h(T) 及其前缀和 H(T)
void sieve(int n) {
    h[1] = 1;
    for (int i = 2; i <= n; ++i) {
        if (!is_comp[i]) {
            primes.push_back(i);
            // h(p) = 1 - p^2
            h[i] = (1 - (ll)i * i % MOD + MOD) % MOD;
        }
        for (int p : primes) {
            if ((ll)i * p > n) break;
            is_comp[i * p] = true;
            if (i % p == 0) {
                // 如果 p | i，根据 h(p^k) = 1 - p^2 的性质，h(i * p) = h(i)
                h[i * p] = h[i];
                break;
            } else {
                // 积性函数
                h[i * p] = h[i] * h[p] % MOD;
            }
        }
    }
    // 计算前缀和
    for (int i = 1; i <= n; ++i) {
        H[i] = (H[i - 1] + h[i]) % MOD;
    }
}

// 计算 T(x) = x * (x + 1) / 2 mod MOD
inline ll calc_T(ll x) {
    return (x % MOD) * ((x + 1) % MOD) % MOD * INV2 % MOD;
}

// 计算 S(n) = sum_{i=1}^n f(i)
ll calc_S(ll n) {
    if (n <= 0) return 0;
    
    // 求 n 的三次方根 K，并处理浮点误差
    ll K = pow(n, 1.0 / 3.0);
    while ((K + 1) * (K + 1) * (K + 1) <= n) K++;
    while (K * K * K > n) K--;
    
    ll ans = 0;
    
    // 第一部分：T <= n^(1/3) 直接枚举计算
    for (ll T = 1; T <= K; ++T) {
        ll v = n / (T * T);
        ans = (ans + h[T] * calc_T(v)) % MOD;
    }
    
    // 第二部分：枚举 v = n / T^2，此时 T > n^(1/3)
    // 因为 T > n^(1/3)，所以 v = n / T^2 < n^(1/3)，枚举 v 即可覆盖所有情况
    for (ll v = 1; v <= K; ++v) {
        // 确定 T 的范围: sqrt(n/(v+1)) < T <= sqrt(n/v)
        ll right_T = sqrt(n / v);
        while ((right_T + 1) * (right_T + 1) <= n / v) right_T++;
        while (right_T * right_T > n / v) right_T--;
        
        ll left_T = sqrt(n / (v + 1)) + 1;
        while (left_T * left_T <= n / (v + 1)) left_T++;
        while ((left_T - 1) * (left_T - 1) > n / (v + 1)) left_T--;
        
        if (left_T <= right_T) {
            ll sum_h = (H[right_T] - H[left_T - 1] + MOD) % MOD;
            ans = (ans + sum_h * calc_T(v)) % MOD;
        }
    }
    
    return ans;
}

int main() {
    ios::sync_with_stdio(false);
    cin.tie(0);
    
    // 预处理到 10^6
    sieve(1000000);
    
    int q;
    cin >> q;
    while (q--) {
        ll l, r;
        cin >> l >> r;
        // 区间和转化为前缀和之差
        ll ans = (calc_S(r) - calc_S(l - 1) + MOD) % MOD;
        cout << ans << "\n";
    }
    
    return 0;
}
```
::::
