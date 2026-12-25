比较啰嗦的题解，但是一步一步推可能比较好懂吧。

---

$f(n) = \frac{x^{n+1} - 1}{x-1}$。令 $F(n) = x^n - 1$。

令 $a_i \gets a_i + 1$。

---

> 引理：$\gcd(x^a-1, x^b-1) = x^{\gcd(a,b)}-1$。

::::info[证明]{open}

令 $a = qb + r(0 \le r < b)$。则 $x^a-1 = x^{qb+r}-1 = x^r(x^{qb}-1) + (x^r-1)$。

又因为 $x^{qb}-1 = (x^q)^b-1$，所以 $x^b-1 \mid x^{qb}-1$。

所以 $\gcd(x^{qb+r}-1, x^b-1) = \gcd(x^b-1, x^{r}-1)$。

这与辗转相除的过程一致。迭代到最后 $r=0$ 时，可知 $\gcd(x^a-1, x^b-1) = x^{\gcd(a,b)}-1$。证毕。

::::

即 $\gcd(F(a), F(b)) = F(\gcd(a, b))$。显然可以推广到多个数。

然而现在要求的是 lcm。考察 min-max 容斥：

$$
\max_i a_i = \sum_{\varnothing \not= S \subseteq [n]} (-1)^{|S|-1} \min_{x \in S} a_x
$$

gcd 和 lcm 本质上是在质因子的指数上取 min 或 max。由此得到 gcd-lcm 容斥：

$$
\operatorname{lcm}_{i} a_i = \prod_{\varnothing \not= S \subseteq [n]} G_S^{(-1)^{|S|-1}}
$$

其中 $G_S = \gcd_{x \in S} a_x$。

---

回到本题。所求即为

$$
\frac{1}{x-1}\prod_{\varnothing \not= S \subseteq [n]} F(G_S)^{(-1)^{|S|-1}}
$$

求后者即可。考虑将 gcd 相同的集合的系数合并：

$$
\prod_{d} F(d)^{c_d}
$$

维护若干 $d$ 的系数，加入 $a_i$ 时，对于原来的集合有两种决策：

+ 不加入 $a_i$：无事发生。
+ 加入 $a_i$：系数取反，贡献给 $d' = \gcd(d, a_i)$。

以及只有 $a_i$ 的集合。

用 map 维护即可。由于 $d$ 是某个 $a_i$ 的因数，共有 $O(n d(V))$ 个，实际不超过 $10^5$。所以时间复杂度是对的。

::::success[Code]
```cpp
#include <bits/stdc++.h>
#include <bits/extc++.h>
// #define int long long
// #define lson (id << 1)
// #define rson (id << 1 | 1)
#define endl '\n'

using namespace std;
using namespace __gnu_pbds;
typedef long long ll;
typedef unsigned long long ull;

const int N = 1005, Mod = 1e9 + 7;
const int INF = 1e9;
const ll INFF = 1e18;

int a[N];

mt19937 rd(random_device{}());
static const int s1 = rd(), s2 = rd(), s3 = rd();

struct cmp {
    ull operator()(ull x) const {
        x += s1;
        (x ^= x >> 33) *= s2;
        (x ^= x >> 33) *= s3;
        return x ^ (x >> 33);
    }
};

gp_hash_table<int, ll, cmp> c;

pair<int, ll> upd[1000000]; int top;

ll qpow(ll a, ll b) {
    ll res = 1;
    if (a < 0) a += Mod;
    while (b) {
        if (b & 1) res = res * a % Mod;
        a = a * a % Mod, b >>= 1;
    }
    return res;
}

signed main() {
    const bool TEST = false; clock_t start = clock();
    // freopen("data.txt", "r", stdin);
    // freopen("1.txt", "w", stdout);
    ios::sync_with_stdio(0), cin.tie(0);
    ll x; int n; cin >> x >> n;
    x %= Mod;
    for (int i = 1; i <= n; i ++) cin >> a[i], a[i] ++;
    if (!x) {
        cout << 1; return 0;
    }
    for (int i = 1; i <= n; i ++) {
        for (auto& t : c) {
            int g = t.first;
            upd[ ++ top] = {__gcd(g, a[i]), -t.second};
        }
        while (top) c[upd[top].first] += upd[top].second, top --;
        c[a[i]] ++;
    }
    ll ans = qpow(x - 1, Mod - 2);
    for (auto& t : c) {
        ll m = qpow(qpow(x, t.first) - 1, abs(t.second));
        if (t.second < 0) m = qpow(m, Mod - 2);
        (ans *= m) %= Mod;
    }
    cout << ans;
    if (TEST) cerr << "time used: " << (double)(clock() - start) / 1000 << "ms\n";
    return 0;
}
```
::::
