来点简单爆标做法！！！111

度数相关的有标号树计数题，考虑从 prufer 序列的角度刻画：
- 一个节点度数为 $1$，当且仅当它的编号不出现在 prufer 序中。
- 度数最大的节点，即为 prufer 序列中的众数。

考虑对众数的相关量进行枚举：
- $x$ 表示众数的出现次数。
- $y$ 表示有多少种众数。
- $z$ 表示除了众数以外还有多少种其他数。

显然，$xy \le n - 2$，因此这部分枚举的复杂度为调和级数的 $O(n^2\log n)$。接下来只需要计算值域 $[1, x - 1]$，长度为 $z$，且和为 $n - 2- xy$ 的序列个数即可。假设个数为 $S(x-1, z, n-2-xy)$，并记 $T = \# \{i \mid a_i \le n - y - z\}$，那么这部分方案的贡献即为 $S(x-1, z, n-2-xy)\times \binom{T}{y}\times \binom{n - y}{z}\times\dfrac{ (n-2)^{\underline{xy}} }{(x!)^y}\times z!$。

考虑使用 DP 来计算 $S(i, j, k)$。枚举 $i$ 之后，问题被转化为：$j$ 个无标号可重集，$k$ 个有标号元素，问每个可重集大小不超过 $i$ 的方案数。

考虑利用容斥原理对 $S(i, j, k)$ 进行转移：

$$S(i, j, k) \gets S(i, j - 1, k - 1) + j\cdot S(i, j, k -1) - \binom{k - 1}{i}S(i, j - 1, k - i - 1)$$

组合意义为：考虑第 $k$ 个元素，是新开一个可重集，还是加入之前的可重集，并减去导致集合大小超过 $i$ 的情况。

由于 $S$ 的计算与每组数据无关，因此总体复杂度 $O(n^3 + \sum n^2\log n)$。

轻松拿下最优解。

```cpp
#include <bits/stdc++.h>
#define fi first
#define se second
#define eb(x) emplace_back(x)
#define pb(x) push_back(x)
#define ls(x) (tr[x].ls)
#define rs(x) (tr[x].rs)
using namespace std;
typedef long long ll;
typedef unsigned long long ull;
typedef unsigned int uint;
typedef long double ldb;
typedef __int128 i128;
using pi = pair<int, int>;
const ll mod = 998244353, N = 255, MXN = 250;
ll n, a[N], S[N][N][N];
ll binomF[N], binomG[N], inv[N], facpw[N][N];

void init() {
    inv[1] = 1;
    for(int i = 2; i < N; i++) {
        inv[i] = (mod - mod / i) * inv[mod % i] % mod;
    }
    binomF[0] = binomG[0] = 1;
    for(int i = 1; i < N; i++) {
        binomF[i] = binomF[i - 1] * i % mod;
        binomG[i] = binomG[i - 1] * inv[i] % mod;
    }
    for(int i = 0; i < N; i++) {
        facpw[i][0] = 1;
        for(int j = 1; j < N; j++) {
            facpw[i][j] = facpw[i][j - 1] * binomG[i] % mod;
        }
    }
}

ll binom(int n, int m) {
    return binomF[n] * binomG[m] % mod * binomG[n - m] % mod;
}

ll desc(int n, int m) {
    return binomF[n] * binomG[n - m] % mod;
}

void Add(ll &x, ll val) {
    x += val;
    if(x >= mod) x -= mod;
}

void Minus(ll &x, ll val) {
    x -= val;
    if(x < 0) x += mod;
}

void getDP() {
    for(int i = 0; i <= MXN; i++) {
        S[i][0][0] = 1;
        for(int k = 1; k <= MXN; k++) {
            for(int j = 1; j <= k; j++) {
                Add(S[i][j][k], S[i][j - 1][k - 1]);
                Add(S[i][j][k], S[i][j][k - 1] * j % mod);
                if(k - i - 1 >= 0) Minus(S[i][j][k], S[i][j - 1][k - i - 1] * binom(k - 1, i) % mod);
            }
        }
    }
}

ll tot[N];

void solve() {
    cin >> n;
    for(int i = 0; i <= n; i++) tot[i] = 0;
    for(int i = 1; i <= n; i++) {
        cin >> a[i];
        tot[a[i]]++;
    }
    for(int i = 1; i <= n; i++) tot[i] += tot[i - 1];
    ll ans = 0;
    for(int x = 1; x <= n - 2; x++) {
        for(int y = 1; x * y <= n - 2; y++) {
            for(int z = 0; z <= n - 2 - x * y; z++) {
                if(tot[n - y - z] >= y) Add(ans, S[x - 1][z][n - 2 - x * y] * binom(tot[n - y - z], y) % mod * binom(n - y, z) % mod * desc(n - 2, x * y) % mod * facpw[x][y] % mod * binomF[z] % mod);
            }
        }
    }
    cout << ans << "\n";
}

int main()
{
    //freopen("sample.in", "r", stdin);
    //freopen("sample.out", "w", stdout);
    ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
    init();
    getDP();
    int T; cin >> T;
    while(T--) solve();
    return 0;
}
```
