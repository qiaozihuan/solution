神仙期望（确信）。

## 分析

对于期望题，通常考虑 dp。这里设 $f_i$ 表示从第 $i$ 个点走到终点的期望步数。那么 $f_i$ 就是两部分的和，一部分是直接走到终点的期望，一部分是散入天际后再走到重点的期望。

### 直接走到终点

对于第一部分，令 $q_i$ 表示从第 $i$ 个点直接走到终点的概率，$P$ 表示 $\sum\limits_{i = 1}^{k}{p_i}$。那么我们可以发现：

+ 若 $\exists j, a_{i, j} > d_j$，那么第 $i$ 个点永远无法直接走到终点，即 $q_i = 0$。

+ 否则 $\forall j, a_{i, j} \leq d$，那么第 $i$ 个点想直接走到终点需要走 $s_i = \sum\limits_{j = 1}^{n}{d_j - a_{i, j}}$ 步。每步不散入天际的概率是 $1 - P$，总的不散入天际的概率是 $(1 - P)^{s_i}$。走 $s_i$ 步一共有 $n^{s_i}$ 种走法，其中只有 $\dfrac{s_i!}{\prod\limits_{j = 1}^{n}{(d_j - a_{i, j})!}}$ 种走法是可以到达终点的。故此时有：

  $$
  q_i = (1 - P)^{s_i} \cdot \dfrac{1}{n^{s_i}} \cdot \dfrac{s_i!}{\prod\limits_{j = 1}^{n}{(d_j - a_{i, j})!}}
  $$

那么这一部分的期望步数就是 $q_i \cdot s_i$。

### 散入天际

这一部分较为复杂。如果直接考虑用 $f_j$ 来表示 $f_i$，则 $f$ 成了一个 $k$ 元线性方程组，那么使用高斯消元将有 $O(k^3)$ 的复杂度，显然无法通过此题。

注意到无论从哪里散入天际，这之后走到终点的期望都是一定的，不妨设这个期望为 $r$。那么我们只需考虑从第 $i$ 个点走，期望散入天际的步数 $g_i$，并将这两个数求和即可。

如此可以轻易得到 $r$ 的表达式：

$$
r = \sum\limits_{i = 1}^{k}{\dfrac{p_i \cdot f_i}{P}}
$$

对于不考虑走到终点停下，期望散入天际的步数，可以得出为 ${g_1}_i = \sum\limits_{j = 1}^{\infty}{j \cdot (1 - P)^{j - 1} \cdot P} = \dfrac{1}{P}$。若走到了终点，那么这一部分期望就为走到终点的期望加上走到终点后的期望，为 ${g_2}_i = q_i \cdot (s_i + \dfrac{1}{P})$。那么总的期望散入天际的步数就是这两个的差，即：

$$
g_i = {g_1}_i - {g_2}_i = \dfrac{1}{P} - q_i \cdot (s_i + \dfrac{1}{P}) = (1 - q_i) \cdot \dfrac{1}{P} - q_i \cdot s_i
$$

### 推式子

综合上述两部分，我们就得到了 $f_i$ 的表达式，即：

$$
f_i = q_i \cdot s_i + (1 - q_i) \cdot r + g_i = (1 - q_i) \cdot (r + \dfrac{1}{P})
$$

再根据 $r = \sum\limits_{i = 1}^{k}{\dfrac{p_i \cdot f_i}{P}}$，将 $f_i$ 代入，得：

$$
r = \sum\limits_{i = 1}^{k}{\dfrac{p_i \cdot (1 - q_i) \cdot (r + \dfrac{1}{P})}{P}}
$$

移向，整理，通分，得：

$$
r = \dfrac{\sum\limits_{i = 1}^{k}{p_i \cdot (1 - q_i)}}{P^2 - P \cdot \sum\limits_{i = 1}^{k}{p_i \cdot (1 - q_i)}}
$$

最后，将 $r$ 代回，得到：

$$
f_0 = (1 - q_0) \cdot (r + \dfrac{1}{P})
$$

$f_0$ 即为答案。

时间复杂度因实现关系可为 $O(kn + (k + n) \log{V} + V)$ 或 $O(kn\log{V} + V)$，均可通过本题（事实上时间复杂度略高的代码以几乎相同的速度和更小的空间通过了本题）。

## 代码

时间复杂度 $O(kn\log{V} + V)$：

```cpp
#include <bits/stdc++.h>
using namespace std;
#define endl '\n'
#define int long long
const int N = 110, K = 10010, M = 1e7 + 10, MOD = 998244353;
const int i1e8 = 205817851;
const int V = 1e7;

int n, k;
int d[N];
int a[K][N], p[K], flg[K], q0, r;
int fac[M];
int sump;

int fpow(int x, int e)
{
    int res = 1;
    while (e)
    {
        if (e & 1)
            res = res * x % MOD;
        x = x * x % MOD;
        e >>= 1;
    }
    return res;
}

signed main()
{
    cin.tie(0), cout.tie(0), ios::sync_with_stdio(0);
    fac[0] = 1;
    for (int i = 1; i <= V; i++)
        fac[i] = fac[i - 1] * i % MOD;
    cin >> n >> k;
    for (int i = 1; i <= n; i++)
        cin >> d[i];
    for (int i = 1; i <= k; i++)
    {
        flg[i] = 1;
        for (int j = 1; j <= n; j++)
            cin >> a[i][j], flg[i] &= (d[j] >= a[i][j]);
        cin >> p[i];
        p[i] = p[i] * i1e8 % MOD;
        sump = (sump + p[i]) % MOD;
    }
    for (int i = 1; i <= k; i++)
        if (flg[i])
        {
            int q = 1, s = 0;
            for (int j = 1; j <= n; j++)
                s += d[j] - a[i][j], q = q * fpow(fac[d[j] - a[i][j]], MOD - 2) % MOD;
            q = q * fpow(((1 - sump) % MOD + MOD) % MOD, s) % MOD * fac[s] % MOD * fpow(fpow(n, s), MOD - 2) % MOD;
            r = (r + p[i] * (((1 - q) % MOD + MOD) % MOD) % MOD) % MOD;
        }
        else
            r = (r + p[i]) % MOD;
    r = r == 0 ? 0 : fpow(((sump * sump % MOD * fpow(r, MOD - 2) % MOD - sump) % MOD + MOD) % MOD, MOD - 2);
    q0 = 1;
    int s = 0;
    for (int i = 1; i <= n; i++)
        s += d[i], q0 = q0 * fpow(fac[d[i]], MOD - 2) % MOD;
    q0 = q0 * fpow(((1 - sump) % MOD + MOD) % MOD, s) % MOD * fac[s] % MOD * fpow(fpow(n, s), MOD - 2) % MOD;
    cout << ((1 - q0) % MOD + MOD) % MOD * (r + fpow(sump, MOD - 2)) % MOD << endl;
}
```

时间复杂度 $O(kn + (k + n) \log{V} + V)$：

```cpp
#include <bits/stdc++.h>
using namespace std;
#define endl '\n'
#define int long long
const int N = 110, K = 10010, M = 1e7 + 10, MOD = 998244353;
const int i1e8 = 205817851;
const int V = 1e7;

int n, k;
int d[N];
int a[K][N], p[K], flg[K], q0, r;
int fac[M], ifac[M], t1[M], t2[M];
int sump;

int fpow(int x, int e)
{
    int res = 1;
    while (e)
    {
        if (e & 1)
            res = res * x % MOD;
        x = x * x % MOD;
        e >>= 1;
    }
    return res;
}

signed main()
{
    cin.tie(0), cout.tie(0), ios::sync_with_stdio(0);
    fac[0] = ifac[0] = t1[0] = 1;
    for (int i = 1; i <= V; i++)
        fac[i] = fac[i - 1] * i % MOD, t1[i] = t1[i - 1] * fac[i] % MOD;
    t2[V] = fpow(t1[V], MOD - 2);
    for (int i = V; i >= 1; i--)
        t2[i - 1] = t2[i] * fac[i] % MOD, ifac[i] = t2[i] * t1[i - 1] % MOD;
    cin >> n >> k;
    for (int i = 1; i <= n; i++)
        cin >> d[i];
    for (int i = 1; i <= k; i++)
    {
        flg[i] = 1;
        for (int j = 1; j <= n; j++)
            cin >> a[i][j], flg[i] &= (d[j] >= a[i][j]);
        cin >> p[i];
        p[i] = p[i] * i1e8 % MOD;
        sump = (sump + p[i]) % MOD;
    }
    for (int i = 1; i <= k; i++)
        if (flg[i])
        {
            int q = 1, s = 0;
            for (int j = 1; j <= n; j++)
                s += d[j] - a[i][j], q = q * ifac[d[j] - a[i][j]] % MOD;
            q = q * fpow(((1 - sump) % MOD + MOD) % MOD, s) % MOD * fac[s] % MOD * fpow(fpow(n, s), MOD - 2) % MOD;
            r = (r + p[i] * (((1 - q) % MOD + MOD) % MOD) % MOD) % MOD;
        }
        else
            r = (r + p[i]) % MOD;
    r = r == 0 ? 0 : fpow(((sump * sump % MOD * fpow(r, MOD - 2) % MOD - sump) % MOD + MOD) % MOD, MOD - 2);
    q0 = 1;
    int s = 0;
    for (int i = 1; i <= n; i++)
        s += d[i], q0 = q0 * ifac[d[i]] % MOD;
    q0 = q0 * fpow(((1 - sump) % MOD + MOD) % MOD, s) % MOD * fac[s] % MOD * fpow(fpow(n, s), MOD - 2) % MOD;
    cout << ((1 - q0) % MOD + MOD) % MOD * (r + fpow(sump, MOD - 2)) % MOD << endl;
}
```
