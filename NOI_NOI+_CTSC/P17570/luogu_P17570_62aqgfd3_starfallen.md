## 题目分析

给定一张初始无边的图，每次可以选择一个点集将其中每两个点连边，代价为点集中每个点点权的异或值，求最终使整张图联通的最小代价。

## 算法设计

首先考虑一个操作序列什么时候不合法。显然，如果存在一个点从来没有被覆盖过，那么这个操作序列一定不合法；对于其他操作序列，如果存在两次操作 $S_1,S_2$，满足 $S_1 \cup S_2 = \emptyset $，那么它们两个对这个操作序列的贡献 $(\bigoplus_{x\in S_1}x) + (\bigoplus_{x\in S_2}x) \ge (\bigoplus_{x\in S_1}x) \oplus (\bigoplus_{x\in S_2}x)$，即将这两次操作合并了一定不劣。于是，所有这种不合法的情况一定不优于某种合法情况。

所以，我们现在只需要考虑所有覆盖了所有点的操作序列就可以了。因为考虑到如果几个点异或起来为 $0$，那么直接做这次操作一定是不劣的，所以考虑怎么表示一个点点权可以被其他几个点异或起来表示。显然，这是一个线性基。

因此，我们发现，对于一个线性基，它的所有非基向量都可以 $0$ 代价表示，~~因此只需要考虑它的基向量的贡献。直接 SOS DP 搞一下就好了。~~

上面错了，让我们来重新考虑一个元素什么时候免费。我们定义一种东西叫做“必须点”，它表示所有删掉它之后，整体线性空间的秩下降的点。这些点我们是需要付出代价的。

::::info[必须点和基向量的区别]

区别大了去了。举个例子，原空间为 $1, 2, 3$，那每个元素都不是必须点。

::::

显然，必须点的个数一定比基向量数少。

我们考虑操作一次，对于必需点集合**至少**为 $S$ 的操作，能够取得的最小代价 $cost_S$ 怎么求。

首先，必然的，$cost_S$ 可以取到 $\bigoplus_{x\in S}a_x$。其次，对于所有的非必须点，因为他们可以随便取，所以可以对所有的非必须点建另一个线性基，把 $cost_S$ 放进去求一个异或最小值。最后，由于跑了一遍线性基，所以可能出现不满足偏序关系的情况，跑一遍高维后缀 $\min$ 就行了。

在此基础上，我们设 $dp_S$ 表示覆盖必需点集合 $S$ 的最小代价，转移就是一个普通的 SOS DP 的转移了。

## 时间复杂度

设 $k=17$ 为位宽，前面线性基是 $O(nk)$，后面 SOS DP 是 $O(k3^k)$，总时间复杂度为 $O(nk+k3^k)$。

## 代码

~~没写。写了再放。~~

写了。

```cpp
#include<bits/stdc++.h>
using namespace std;
constexpr int k = 17;
int n, a[100000 + 5], s[k], p[k], c[k], id[k], dp[1 << k], cost[1 << k];
bool flg[100000 + 5];
int32_t main() {
    cin.tie(0)->sync_with_stdio(false);
    cin >> n;
    if (n == 1) {
        cout << 0 << endl;
        return 0;
    }
    int r = 0;
    for (int i = 1; i <= n; ++i) {
        int x, cst = 0; cin >> a[i]; x = a[i];
        for (int j = k - 1; ~j; --j) if ((1 << j) & x) {
            if (!s[j]) {
                s[j] = x; p[j] = cst ^ (1 << r);
                id[r] = i; cst = 1 << r; r++; break;
            }
            x ^= s[j]; cst ^= p[j];
        }
        for (int j = 0; j < r; ++j)
            if ((1 << j) & cst)
                ++c[j];
    }
    vector<int>ipt;
    for (int i = 0; i < k; ++i)
        if (c[i] == 1)
            flg[id[i]] = 1, ipt.push_back(a[id[i]]);
    memset(s, 0, sizeof s);
    for (int i = 1; i <= n; ++i) {
        if (flg[i]) continue;
        int x = a[i];
        for (int j = k - 1; ~j; --j) if ((1 << j) & x) {
            if (!s[j]) {
                s[j] = x;
                break;
            }
            x ^= s[j];
        }
    }
    vector<int>v((1 << ipt.size()) - 1); iota(v.begin(), v.end(), 1);
    sort(v.begin(), v.end(), [&](const int& a, const int& b) { return __builtin_popcount(a) < __builtin_popcount(b); });
    memset(dp, 0x3f, sizeof dp); dp[0] = 0;
    for (const int& x : v) cost[x] = cost[x ^ (x & ~x + 1)] ^ ipt[__builtin_ctz(x & ~x + 1)];
    for (const int& x : v)
        for (int i = k - 1; ~i; --i)
            cost[x] = min(cost[x], cost[x] ^ s[i]);
    for (int x = (1 << ipt.size()) - 1; x; --x) for (int j = 0; j < ipt.size(); ++j) if (!((1 << j) & x)) cost[x] = min(cost[x], cost[x ^ (1 << j)]);
    for (const int& x : v) {
        dp[x] = cost[x];
        for (int i = x; i; i = (i - 1) & x) {
            dp[x] = min(dp[x], dp[i] + cost[x ^ i]);
        }
    }
    cout << dp[(1 << ipt.size()) - 1] << endl;
    return 0;
}
```
