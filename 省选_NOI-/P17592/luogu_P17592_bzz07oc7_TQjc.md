很有趣的蓝题，但是在基础赛中就不有趣了。

---

### 题目大意

给定一个二进制串 $x$ 和整数 $k$，求有多少个二进制串 $y$，使得可以通过至多 $k$ 次操作将 $y$ 变成 $x$。操作定义与 Ver.1 相同。答案对 $10^9+7$ 取模。

### 关键观察

设 $x$ 末尾连续 $0$ 的个数为 $t$。

- 如果 $t=0$，那么 $x$ 末尾没有 $0$，无法进行有效逆向操作，只有 $y=x$ 本身满足条件，答案为 $1$。
- 如果 $t>0$，真正有用的操作次数不会超过 $t$，因此可以令 $k=\min(k,t)$。
- 操作只与当前串末尾连续 $0$ 的个数有关，与高位具体是什么无关。因此整个问题可以转化为只围绕 $t$ 和 $k$ 的计数问题。

我们从 $x$ 出发逆向思考：求至多 $k$ 步逆向操作能到达多少个不同的 $y$。

### 预处理组合数

设 $s_{i,j}=\sum_{r=0}^{\min(i,j)}\binom{i}{r}2^r$。它表示：在 $i$ 个位置中至多选择 $j$ 个位置，每个被选中的位置有 $2$ 种分支，总方案数。

显然有 $s_{i,0}=1$，并且当 $j\ge i$ 时，$s_{i,j}=\sum_{r=0}^{i}\binom{i}{r}2^r=(1+2)^i=3^i$。所以代码中当 $v\ge u$ 时直接取 $3^u$。

对于 $1\le j<i$，有递推 $s_{i,j}=s_{i-1,j}+2s_{i-1,j-1}$。含义是：考虑第 $i$ 个位置，不选它贡献 $s_{i-1,j}$，选它则有 $2$ 种分支，贡献 $2s_{i-1,j-1}$。

因此可以 $O(N^2)$ 预处理出所有需要的 $s_{i,j}$。同时预处理阶乘、逆元、$2$ 的幂和 $3$ 的幂，用于快速计算组合数与幂。

### 单个查询的计算

对于每个查询：

1. 统计 $x$ 末尾连续 $0$ 的个数 $t$。
2. 若 $t=0$，直接输出 $1$。
3. 否则令 $k=\min(k,t)$。
4. 初始化 $z=1$，表示不操作时只有 $x$ 自身。
5. 枚举 $a=1,2,\dots,k$。这里的 $a$ 可以理解为逆向过程中选择从右数第 $a$ 个 $0$ 作为分界。
   - 令 $u=t-a$，$v=a-1$。
   - $u$ 表示左边剩余的连续 $0$ 的个数。
   - $v$ 表示这一步之后新的末尾连续 $0$ 的个数。
   - 第一类贡献：

     $$
     x=\begin{cases}
     3^u, & v\ge u,\\
     s_{u,v}, & v<u.
     \end{cases}
     $$

   - 第二类贡献：$y=2^{a-1}\binom{u}{a}$。
   - 累加：$z\gets z+x+y$。
6. 最后因为正向和逆向是对称的，每个非 $x$ 的 $y$ 会在正反两个方向各被统计一次，而 $x$ 自身多算了一次，所以最终答案为 $(2z-1) \bmod (10^9+7)$。

### 参考代码

```cpp
#include <bits/stdc++.h>
using namespace std;

using ll = long long;
const int P = 1000000007;

ll pw(ll a, ll b) {
    ll r = 1;
    while (b) {
        if (b & 1) r = r * a % P;
        a = a * a % P;
        b >>= 1;
    }
    return r;
}

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int T;
    cin >> T;

    vector<pair<pair<int,int>, string>> q(T);
    int N = 0;
    for (auto &[p, s] : q) {
        cin >> p.first >> p.second >> s;
        N = max(N, p.first);
    }

    vector<ll> fac(N + 1), ifac(N + 1), p2(N + 1), p3(N + 1);
    fac[0] = 1;
    p2[0] = p3[0] = 1;
    for (int i = 1; i <= N; ++i) {
        fac[i] = fac[i - 1] * i % P;
        p2[i] = p2[i - 1] * 2 % P;
        p3[i] = p3[i - 1] * 3 % P;
    }

    ifac[N] = pw(fac[N], P - 2);
    for (int i = N; i; --i)
        ifac[i - 1] = ifac[i] * i % P;

    auto C = [&](int n, int k) -> ll {
        if (k < 0 || k > n) return 0;
        return fac[n] * ifac[k] % P * ifac[n - k] % P;
    };

    int M = N + 1;
    vector<int> s((ll)M * M);

    for (int i = 0; i <= N; ++i) {
        s[(ll)i * M] = 1;
        if (i) {
            s[(ll)i * M + i] = p3[i];
            for (int j = 1; j < i; ++j)
                s[(ll)i * M + j] =
                    (s[(ll)(i - 1) * M + j]
                    + 2LL * s[(ll)(i - 1) * M + j - 1]) % P;
        }
    }

    for (auto &[p, str] : q) {
        int n = p.first, k = p.second;
        int t = 0;
        for (int i = (int)str.size() - 1; i >= 0 && str[i] == '0'; --i)
            ++t;

        if (!t) {
            cout << 1 << '\n';
            continue;
        }

        k = min(k, t);
        ll z = 1;

        for (int a = 1; a <= k; ++a) {
            int u = t - a;
            int v = a - 1;

            ll x;
            if (v >= u) x = p3[u];
            else x = s[(ll)u * M + v];

            ll y = p2[a - 1] * C(u, a) % P;
            z += x + y;
            z %= P;
        }

        cout << (2 * z % P - 1 + P) % P << '\n';
    }
}
```
