令 $t = n - i = j + k$，则 $\text{lcm}(i, \gcd(j, k)) = \text{lcm}(i, \gcd(j, t))$。令 $d = \gcd(j, t)$，则 $\gcd\left(\dfrac jd, \dfrac td\right) = 1$。令 $t = qd$，可得原式等价于：

$$
\sum_{i, d \ge 1, q \ge 2, i + qd = n} \varphi(q)\text{lcm}(i, d)
$$

考虑拆 $\text{lcm}$。$\text{lcm}(i, d) = \dfrac{id}{\gcd(i, d)}$，这个分母不是很好处理，考虑将其表示为 $f * 1$ 的形式。令 

$$
F(n) = \frac{1}{n} = \sum_{d \mid n} f(d)
$$

对 $f(n)$ 进行莫比乌斯反演：

$$
\begin{aligned}
f(n) &= \sum_{d \mid n} \mu(d)F\left(\frac{n}{d}\right) \\
&= \frac{1}{n}\sum_{d \mid n} \mu(d)d
\end{aligned}
$$

代回原式：

$$
\begin{aligned}
\sum_{i, d \ge 1, q \ge 2, i + qd = n} \varphi(q)\text{lcm}(i, d) &= \sum_{i, d \ge 1, q \ge 2, i + qd = n} \varphi(q) \cdot \frac{id}{\gcd(i, d)} \\
&= \sum_{i, d \ge 1, q \ge 2, i + qd = n} \varphi(q)id\sum_{d' \mid \gcd(i, d)} f(d') \\
&= \sum_{e \mid n} e^2 f(e) \sum_{a, b \ge 1, q \ge 2, a + qb = \frac{n}{e}} \varphi(q)ab \\
&= \sum_{e \mid n} e\sum_{d \mid e} \mu(d)d \sum_{1 \le t < \frac{n}{e}} \left(\frac{n}{e} - t\right)\sum_{q \mid t, q \ne 1} \varphi(q)\frac{t}{q} \\
&= \sum_{e \mid n} e \prod_{p \mid e} (1 - p) \sum_{1 \le t < \frac{n}{e}} \left(\frac{n}{e} - t\right)\sum_{q \mid t, q \ne 1} \varphi(q)\frac{t}{q}
\end{aligned}
$$

令 $A(e) = e \prod_{p \mid e} (1 - p), B(e) = \sum_{1 \le t < e} (e - t)\sum_{q \mid t, q \ne 1} \varphi(q)\frac{t}{q}$，前者可以直接线性筛，后者枚举倍数计算最里层和式的贡献，然后维护两个前缀和变量计算 $B(e)$。一个 $n$ 的答案是 $\sum_{e \mid n} A(e)B\left(\dfrac{n}{e}\right)$，同样枚举倍数合并即可，时间复杂度 $O(n \log n)$。

```cpp
/*
 * author: LostKeyToReach
 * created time: 2026-11-25 10:38:33
 */
#include <bits/stdc++.h>
#define vi std::vector<int>
#define eb emplace_back
using ll = long long;
using pii = std::pair<int, int>;
#define all(x) (x).begin(),(x).end()
#define sz(x) ((int)(x).size())
#define chkmax(x, y) x = std::max(x, y)
#define chkmin(x, y) x = std::min(x, y)
int fio = (std::cin.tie(0)->sync_with_stdio(0), 0);
constexpr int N = 1e6 + 5, mod = 998244353;
int n, p[N], A[N], tot, B[N], c[N], phi[N], ans[N];
bool vis[N];
int mul(int x, int y) {
    return 1ll * x * y % mod;
}
int add(int x, int y) {
    return (x += y) >= mod ? x - mod : x;
}
int sub(int x, int y) {
    return (x -= y) < 0 ? x + mod : x;
}
int32_t main() {
    std::cin >> n;
    for (int i = 1; i <= n; ++i) A[i] = 1;
    phi[1] = 1;
    for (int i = 2; i <= n; ++i) {
        if (!vis[i]) p[++tot] = i, A[i] = mod + 1 - i, phi[i] = i - 1;
        for (int j = 1; j <= tot && i * p[j] <= n; ++j) {
            vis[i * p[j]] = 1;
            if (i % p[j] == 0) {
                A[i * p[j]] = A[i];
                phi[i * p[j]] = phi[i] * p[j];
                break;
            }
            A[i * p[j]] = mul(A[i], A[p[j]]);
            phi[i * p[j]] = phi[i] * phi[p[j]];
        }
    }
    for (int i = 1; i <= n; ++i) A[i] = mul(A[i], i);
    for (int i = 2; i <= n; ++i)
        for (int j = i; j <= n; j += i)
            c[j] = add(c[j], mul(phi[i], j / i));
    for (int i = 1, s1 = 0, s2 = 0; i <= n; ++i) {
        B[i] = sub(mul(i, s1), s2);
        s1 = add(s1, c[i]), s2 = add(s2, mul(i, c[i]));
    }
    for (int i = 1; i <= n; ++i)
        for (int j = i; j <= n; j += i)
            ans[j] = add(ans[j], mul(A[i], B[j / i]));
    for (int i = 1; i <= n; ++i)
        std::cout << ans[i] << " \n"[i == n];
}
```
