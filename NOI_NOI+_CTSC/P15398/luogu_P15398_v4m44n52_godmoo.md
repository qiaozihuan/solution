差分并非巧思，做法并不由题目名推得。

::::info[整除 Dirichlet 卷积]

学习自[此处]((https://www.cnblogs.com/CDOI-24374/p/17437278.html))。

记前缀和算子为 $\Sigma$。在杜教筛的推导中，我们曾见过这一段逻辑：

$$f = g \ast h \iff \Sigma f(n) = \sum_{i = 1} ^ {n} g(i)\Sigma h\left(\left\lfloor\frac{n}{i}\right\rfloor\right).$$

我们称 $f = g~\square~h$ 当且仅当 $f(n) = \sum_{d = 1} ^ {n} g(d)h(\lfloor\frac{n}{d}\rfloor)$。这种卷积方式类似 Dirichlet 卷积，但补充了 $d \nmid n$ 时的贡献，遂将其称作「整除 Dirichlet 卷积」。于是上式可写为：

$$f = g \ast h \iff \Sigma f = g~\square~\Sigma h.$$

得到 Dirichlet 卷积与整除 Dirichlet 卷积的关系式。

::::

设 $f(t) = \sum\limits_{\substack{a_{1\sim n} \\ a_i \in [1, t]}} \gcd ^ 2(a_{1\sim n})$，莫反得 $f(t) = \sum\limits_{d = 1} ^ {t} d ^ 2 \mu(d) \lfloor\frac{m}{d}\rfloor$，我们需要求出 $f(1 \sim m)$。这种问法指向求两函数的 Dirichlet 卷积，而 $f(t)$ 可以视作整除 Dirichlet 卷积形式，从而写出基于 Dirichlet 卷积的关系式。

具体的，设 $g = \text{id}_2 \cdot \mu, h = \text{id}_{n}$，则有 $f = g~\star~h$，推出 $\Delta f = g \ast \Delta h$，其中 $\Delta$ 是差分算子。欲求出 $f(1 \sim m)$，只需求出 $\Delta f(1 \sim m)$，$g$ 是积性函数而 $\Delta h$ 是非积性函数，于是可以 $\mathcal O(n\log\log n)$ 求出 $g \ast \Delta h$。具体方法见 [OI-Wiki](https://oi-wiki.org/math/number-theory/dirichlet/)。

联合省选 2026 RP++.

::::success[Code]

```cpp
#include <bits/stdc++.h>

using namespace std;

typedef long long ll;

const int MOD = 998244353;
const int _MOD = 1000000007;
const int _INV = 4924091;
const int N = 2e7 + 5;

int n, m;
int pr[N], pc;
ll g[N], f[N];
bool vis[N];

ll pw(ll x, int p) {
    ll r = 1;
    while (p) {
        if (p & 1) r = r * x % MOD;
        x = x * x % MOD;
        p >>= 1;
    }
    return r;
}

void init() {
    g[1] = f[1] = 1;
    for (int i = 2; i < N; ++i) {
        if (!vis[i]) {
            pr[++pc] = i;
            g[i] = (1ll * i * i - 1 + MOD) % MOD;
            f[i] = pw(i, n);
        }
        for (int j = 1, d; j <= pc && (d = i * pr[j]) < N; ++j) {
            vis[d] = 1;
            f[d] = f[i] * f[pr[j]] % MOD;
            if (i % pr[j] == 0) {
                g[d] = g[i] * pr[j] % MOD * pr[j] % MOD;
                break;
            }
            g[d] = g[i] * g[pr[j]] % MOD;
        }
    }
    for (int i = N - 1; i; --i) (f[i] += MOD - f[i - 1]) %= MOD;
    for (int i = 1; i <= pc; ++i)
        for (int j = N / pr[i]; j; --j)
            for (ll k = pr[i]; j * k < N; k *= pr[i])
                (f[j * k] += f[j] * g[k]) %= MOD;
}

int main() {
    ios::sync_with_stdio(false);
    cin.tie(0);
    cout.tie(0);
    
    cin >> n >> m;
    init();
    
    ll ans = 0, sum = 0, cur = 1;
    for (int i = 1; i <= m; ++i) cur = cur * MOD % _MOD;
    for (int i = 1; i <= m; ++i) {
        cur = cur * _INV % _MOD;
        (sum += f[i]) %= MOD;
        (ans += cur * sum) %= _MOD;
    }
    
    cout << ans << '\n';
}
```

::::
