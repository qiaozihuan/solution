## 前言

把序列翻转过来，就是 [BZOJ4361 isn
](https://www.luogu.com.cn/problem/P10592) 的大意了。

## Sol

不妨考虑一下 [BZOJ4361 isn
](https://www.luogu.com.cn/problem/P10592) 怎么做（即考虑非降的做法）。

我们当然想去用朴素的 DP，也就是尝试去直接统计有多少操作序列在最后一步刚好删成非降，但这要考虑很多——你要去考虑**最后一步之前是不是不非降的**这么一个关键问题，还有很多零零散散的问题。

那么，统计多少序列在最后一步**刚好**删成非降是很不好统计的。

对于这种题目，直接去求要求的答案很困难，且这个困难是由于题目的特殊约束导致的，那我们往往会尝试忽略这个特殊约束而求值，再去做一些操作，使得求出的值转化为要求答案。

那我们不妨考虑没有“最后一步刚好非降”这个约束怎么做。

---

去掉约束之后就方便 DP 了。

设 $f_{i,j}$ 表示结尾 $A_{i}$ 且长度为 $j$ 的**非降子序列**个数有多少。

转移式子显然：

$$
f_{i,j}=\sum_{k=1}^{i-1}(f_{k,j-1}\cdot[a_{i}\ge a_{k}])
$$

这个式子直接转移显然是 $O(n^3)$ 的。状态上铁定优化不了了，考虑优化转移。

树状数组优化 DP 做的多了，就不难想到，可以对每个 $j$ 设置树状数组（记 $a_{j,v}$ 表示对 $j$ 设置的树状数组中，$1\sim v$ 位置上的数值和），然后按照外层 $i$ 从 $1$ 到 $n$，内层 $j$ 从 $i$ 到 $1$ 去枚举。每次转移 $f_{i,j}$ 时，只需要查询 $a_{j-1,A_{i}}$ 的值即可，然后把 $f_{i,j}$ 的值加到 $j$ 对应树状数组的位置 $A_{i}$ 上即可。

由于 $i$ 是按照从小到大依次枚举的，所以转移 $f_{i,j}$ 时，$a_{j-1,A_{i}}$ 是天然满足之前转移式子里 $\sum_{k=1}^{i-1}$ 这么个东西的。同时，由于 $j$ 是从 $i$ 枚举到 $1$ 的，所以也不用担心 $f_{i,j}$ 被重复更新的问题。

这样，内层的加入、查询都是 $O(\log n)$，外层循环 $O(n^2)$，则总体转移时间复杂度就是 $O(n^2\log n)$ 的，不论 $1\le n\le 2000$ 还是 $1\le n\le 8000$ 都可以接受。

如果要求能构成非降子序列的方案数，则对于单个长 $l$ 的非降子序列，按照任意顺序去掉其余 $n-l$ 个数都是可行的方案。

于是，去掉限制的答案为 

$$
ans'=\sum_{j=1}^{n}((\sum_{i=1}^{n}f_{i,j})\cdot(n-j)!)
$$

---

下面，为了容斥出带限制答案（要求答案），我们要计算出有多少种方案不是刚好在最后一次操作后才变成非降子序列，即要求出不符合要求的方案数量。

显然，对于所有长度为 $j$ 的非降子序列（$j>1$），**任意**再去一个数，所产生的方案必然是不符合要求的方案。因此可得，对于所有长度为 $l$ 的非降子序列（$l\ge1$），其答案至少包含 $(\sum_{i=1}^{n}f_{i,l+1})\cdot(n-l-1)!\cdot(l+1)$。

那上面这个结果充分吗？你可能考虑：会不会有从长 $l+\Delta$ 的序列，连减 $\Delta$ 个数得到的不合法方案（$\Delta>1$）。这种情况是不用考虑的，因为所有长 $l+\Delta$ 的序列减 $\Delta-1$ 个数之后，都一定会回归到 $l+1$ 的长度的情况（被包含），所以 $(\sum_{i=1}^{n}f_{i,l+1})\cdot(n-l-1)!\cdot(l+1)$ 其实已经包含“从长 $l+\Delta$ 的序列，连减 $\Delta$ 个数得到的不合法方案”了。所以，$(\sum_{i=1}^{n}f_{i,l+1})\cdot(n-l-1)!\cdot(l+1)$ 这个结果是**充分**的。

令 $t_{l}=(\sum_{i=1}^{n}f_{i,l+1})\cdot(n-l-1)!\cdot(l+1)$，那么，不合法情况数如下

$$
ans''=\sum_{l=1}^{n-1}t_{l}
$$

$l=n$ 时 $(n-l-1)!$ 在本题无意义，故舍弃 $l=n$ 的情况。实际上，如果存在一个长 $n$ 的非降子序列，那么这个非降子序列的操作次数为 $0$，方案固定，易知此方案不会产生不合法情况。

则**要求答案**为

$$
\begin{aligned}
ans
&=ans'-ans''\\
&=(\sum_{j=1}^{n}((\sum_{i=1}^{n}f_{i,j})\cdot(n-j)!))-(\sum_{l=1}^{n-1}t_{l})\\
&=(\sum_{j=1}^{n}((\sum_{i=1}^{n}f_{i,j})\cdot(n-j)!))-(\sum_{l=1}^{n-1}((\sum_{i=1}^{n}f_{i,l+1})\cdot(n-l-1)!\cdot(l+1)))
\end{aligned}
$$

时间复杂度 $O(n^2\log n)$。

## Code

[Record.](https://www.luogu.com.cn/record/279716953)

::::info[Code]{open}

```cpp line-numbers
#include <bits/stdc++.h>
#define sfr return cerr << "safe\n", 0;
#define sf_void return cerr << "safe\n", void();
using namespace std;
using ll = long long;
using i128 = __int128;
using pr = pair<ll, ll>;
using prt = tuple<ll, ll>;
using tpt = tuple<ll, ll, ll>;
const ll N = 8e3 + 10, mod = 1e4 + 7;

ll n;
ll a[N], b[N], f[N][N], s[N], fac[N];
ll cnt;

struct BIT {
    ll c[N];
    auto lowbit(ll x) -> ll { return x & -x; }
    auto add(ll x, ll k) -> void { for ( ; x <= n; x += lowbit(x)) (c[x] += k) %= mod; }
    auto sum(ll x) -> ll { ll ret = 0; for ( ; x > 0; x -= lowbit(x)) (ret += c[x]) %= mod; return ret; }
    auto ask(ll x, ll y) -> ll { if (x > y) swap(x, y); return (sum(y) - sum(x - 1) + mod) % mod; }
    auto clear() -> void { memset(c, 0, (n + 10) * sizeof(ll)); }
    // auto init() -> void { for (ll i = 1; i <= n; ++i) for (ll j = i - lowbit(i) + 1; j <= i; ++j) c[i] += a[j]; }
} bit[N];

auto sol() -> void {
    memset(s, 0, sizeof s);
    cin >> n;
    for (int i = 1; i <= n; ++i) bit[i].clear();
    for (ll i = n; i >= 1; --i) cin >> a[i], b[i] = a[i];
    sort(b + 1, b + n + 1);
    ll len = unique(b + 1, b + n + 1) - (b + 1);
    for (ll i = 1; i <= n; ++i) {
        a[i] = lower_bound(b + 1, b + len + 1, a[i]) - (b + 1) + 1;
    }
    for (ll i = 1; i <= n; ++i) {
        for (ll j = i; j >= 2; --j) {
            f[i][j] = bit[j - 1].sum(a[i]);
            bit[j].add(a[i], f[i][j]);
            (s[j] += f[i][j]) %= mod;
        }
        f[i][1] = 1;
        bit[1].add(a[i], 1);
        (s[1] += 1) %= mod;
    }
    ll ansp = 0;
    for (ll j = 1; j <= n; ++j) {
        (ansp += s[j] * fac[n - j] % mod) %= mod;
    }
    ll anspp = 0;
    for (ll l = 1; l < n; ++l) {
        (anspp += s[l + 1] * fac[n - l - 1] % mod * (l + 1) % mod) %= mod;
    }
    cout << "Case #" << cnt << ": " << (ansp - anspp + mod) % mod << "\n";
}

auto main() -> signed {
    ios::sync_with_stdio(false);
    cin.tie(nullptr), cout.tie(nullptr);
    fac[0] = 1;
    for (ll i = 1; i < N; ++i) fac[i] = fac[i - 1] * i % mod;
    ll T; cin >> T;
    while (T--) ++cnt, sol();
}
```

::::
