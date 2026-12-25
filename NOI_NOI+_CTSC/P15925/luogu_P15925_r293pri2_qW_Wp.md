首先 $x$ 中已经出现两次的数可以忽略。假设不存在已经出现两次的数。

记出现 $0$ 次的数的数量为 $c_0$。$c_1$ 同理。

记最终序列为 $p$。将 $p_i = p_{i+1}$ 的相邻位置连边 $(i, i+1)$。目标是不存在任何边。

发现边可以分为两类：

+ 一端为固定点，另一端为未知点。设这样的边有 $a$ 条。
+ 两端都为未知点。设这样的边有 $b$ 条。

同时所有边不共端点。

记 $N(a, b)$ 为钦定选中两类边各 $a, b$ 条的方案数，根据容斥，答案为

$$
\sum (-1)^{a+b} N(a, b) 
$$

---

现在考虑怎么求 $N(a, b)$。

首先跑个 dp，忽略标号，将固定点看作黑点，未知点看作白点，求有 $a$ 条连接一黑一白的边，$b$ 条连接两个白点的边，且所有边不共端点的方案数。

可以多开一维记录是否连边 $(i-1, i)$ 以满足不共端点限制。转移比较容易，不多赘述。

记求出的答案为 $f(a, b)$。这部分 $O(n^3)$。

---

选中的 $a + b$ 条边使 $a + 2b$ 个未知位置确定。

剩余 $R = 2(c_0 - b) + (c_1 - a)$ 个位置任意分配，但是相同数交换位置算同种方案。方案数为

$$
\frac{R!}{2^{c_0 - b}}
$$

再考虑给边上确定的这 $a+b$ 个数标号。首先 $a$ 个固定点不用管，$b$ 个自由数在 $c_0$ 中任选。方案数为

$$
A_{c_0}^b = \frac{c_0!}{(c_0 - b)!}
$$

综上，答案为

$$
\sum (-1)^{a+b} \cdot f(a, b) \cdot \frac{R!}{2^{c_0 - b}} \cdot \frac{c_0!}{(c_0 - b)!}
$$

时间复杂度 $O(n^3)$。瓶颈在于 dp。

::::success[]
```cpp
#include <bits/stdc++.h>
// #define int long long
// #define lson (id << 1)
// #define rson (id << 1 | 1)
#define endl '\n'

using namespace std;
typedef long long ll;
typedef unsigned long long ull;

constexpr int N = 105, Mod = 1e9 + 7;
constexpr int INF = 1e9;
constexpr ll INFF = 1e18;

ll p2[N << 1], p2_inv[N << 1];
ll fac[N << 1], fac_inv[N << 1];

ll qpow(ll a, ll b) {
    ll res = 1;
    if (abs(a) >= Mod) a %= Mod;
    if (a < 0) a += Mod;
    while (b) {
        if (b & 1) res = res * a % Mod;
        a = a * a % Mod, b >>= 1;
    }
    return res;
}

void init(int n) {
    p2_inv[0] = 1; p2_inv[1] = (Mod + 1) / 2;
    for (int i = 2; i <= n; i ++) p2_inv[i] = p2_inv[i - 1] * p2_inv[1] % Mod;
    fac[0] = 1; for (int i = 1; i <= n; i ++) fac[i] = fac[i - 1] * i % Mod;
    fac_inv[n] = qpow(fac[n], Mod - 2);
    for (int i = n - 1; i >= 0; i --) fac_inv[i] = fac_inv[i + 1] * (i + 1) % Mod;
}

ll f[2][N][N], g[2][N][N];
int p[N << 1];
int cnt[N];

void add(ll& x, ll y) {
    x += y;
    x %= Mod; if (x < 0) x += Mod;
}

void solve() {
    int n; cin >> n;
    fill(cnt, cnt + n + 1, 0);
    for (int i = 1; i <= n * 2; i ++) cin >> p[i], cnt[p[i]] ++;
    cnt[0] = 0;
    int tot0 = 0, tot1 = 0;
    for (int i = 1; i <= n; i ++) {
        tot0 += cnt[i] == 0, tot1 += cnt[i] == 1;
    }
    memset(f, 0, sizeof f), memset(g, 0, sizeof g);
    f[0][0][0] = 1;
    for (int i = 2; i <= n * 2; i ++) {
        for (int a = 0; a <= min(tot1, i / 2); a ++) {
            for (int b = 0; b <= min(tot0, i / 2 - a); b ++) {
                g[0][a][b] = f[0][a][b], g[1][a][b] = f[1][a][b];
                f[0][a][b] = f[1][a][b] = 0;
            }
        }
        for (int a = 0; a <= min(tot1, i / 2); a ++) {
            for (int b = 0; b <= min(tot0, i / 2 - a); b ++) {
                add(f[0][a][b], g[0][a][b] + g[1][a][b]);
                if (cnt[p[i]] != 2 && cnt[p[i - 1]] != 2) {
                    int limcnt = (cnt[p[i]] == 1) + (cnt[p[i - 1]] == 1);
                    if (limcnt == 0) {
                        if (b) add(f[1][a][b], g[0][a][b - 1]);
                    } else if (limcnt == 1) {
                        if (a) add(f[1][a][b], g[0][a - 1][b]);
                    }
                }
            }
        }
    }
    ll ans = 0;
    for (int a = 0; a <= tot1; a ++) {
        for (int b = 0; b <= min(tot0, n - a); b ++) {
            int u = ((a + b) & 1) ? -1 : 1;
            ll dp = (f[0][a][b] + f[1][a][b]) % Mod;
            ll c1 = fac[(tot1 - a) + 2 * (tot0 - b)] * p2_inv[tot0 - b] % Mod;
            ll c2 = fac[tot0] * fac_inv[tot0 - b] % Mod;
            add(ans, u * dp * c1 % Mod * c2 % Mod);
        }
    }
    cout << ans << endl;
}

signed main() {
    const bool TEST = false; clock_t start = clock();
    // freopen("data.txt", "r", stdin);
    // freopen("1.txt", "w", stdout);
    ios::sync_with_stdio(0), cin.tie(0);
    init(200);
    int T; cin >> T;
    while (T --) solve();
    if (TEST) cerr << "time used: " << (double)(clock() - start) / 1000 << "ms\n";
    return 0;
}
```
::::
