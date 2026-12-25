# P14567 题解

巧妙的哈希做法

## 分析

首先考虑如何快速判断一段区间是否合法。考虑异或哈希，给每个位置赋权，使得每种颜色的异或和为 $0$。只要权值足够随机，哈希冲突的概率应该是极小的。这样一来，一段区间 $[l,r]$ 合法的充要条件就是 $\bigoplus_{i=l}^rw_i=0$，如果定义 $sum_0=0,sum_i=\bigoplus_{j=1}^iw_j$，亦即 $sum_r=sum_{l-1}$。

我们可以枚举右端点，然后因为区间越短代价越小，所以我们找到最右的左端点即可。有了上面的哈希转化，我们只需要开个 `unordered_map` 维护一下就可以了。

接下来问题可以转化成：有 $n$ 个区间，分别求这些区间的代价。

我们注意到 $1 \le f_i \le 10^3$ 且单调不减。那么可以划分成若干个值相等的极大连续段，且最多有 $10^3$ 个。于是对于每个询问，我们以 $f$ 的分段为依据拆分成若干个段处理，用乘法分配率提出每一段内的 $f_i$ 后只需要 $v$ 的前缀和就能维护了。

理论运算次数可能会达到 $10^9$ 级别，但是显然跑不满，所以应该能过。

## 代码

没用快读，最慢的点 500ms 左右。

```cpp
#include <bits/stdc++.h>
#define int long long
#define loop(i, a, b) for(int i = (a) ; i <= (int)(b) ; i++)
#define rloop(i, a, b) for(int i = (a) ; i >= (int)(b) ; i--)
#define chkmax(a, b) (a = max(a, (b)))
#define chkmin(a, b) (a = min(a, (b)))
#define mid (((l) + (r)) >> 1)
#define lowbit(x) ((x) & (-(x)))
using namespace std;
using ull = unsigned long long;
const int N = 1e6 + 5;
int n, c[N], v[N], f[N], lst[N], st[N], ed[N], sumv[N];
ull w[N], xsum[N], b[N];
int query(int l, int r) {
    int dt = l - 1; l -= dt, r -= dt;
    int p = l, res = 0;
    while(p <= r) {
        int nl = max(st[p], l), nr = min(ed[p], r);
        res += f[p] * (sumv[nr + dt] - sumv[nl - 1 + dt]);
        p = ed[p] + 1;
    }
    return res;
}
void solve() {
    cin >> n;
    loop(i, 1, n) cin >> c[i];
    loop(i, 1, n) cin >> v[i], sumv[i] = sumv[i - 1] + v[i];
    int p = 0;
    loop(i, 1, n + 1) {
        if(i <= n) cin >> f[i];
        if(f[i] != f[i - 1]) {
            loop(j, p, i - 1) st[j] = p, ed[j] = i - 1;
            p = i;
        }
    }
    mt19937_64 gen(time(0));
    loop(i, 1, n) w[i] = gen(), b[c[i]] ^= w[i], lst[c[i]] = i;
    loop(i, 1, n) w[lst[i]] ^= b[i];
    w[0] = 0;
    loop(i, 1, n) xsum[i] = xsum[i - 1] ^ w[i];
    int ans = LLONG_MAX;
    unordered_map<ull, int> mp;
    mp[0] = 0;
    loop(i, 1, n) {
        if(mp.count(xsum[i])) chkmin(ans, query(mp[xsum[i]] + 1, i));
        mp[xsum[i]] = i;
    }
    cout << ans << '\n';
}
signed main() {
    // freopen("interval.in", "r", stdin);
    // freopen("interval.out", "w", stdout);
    ios::sync_with_stdio(false), cin.tie(0), cout.tie(0);
    // int t; cin >> t; while(t--)
    solve();
    return 0;
}

```
