考虑设计一个暴力 DP：$\mathrm{dp}_{i, l}$ 表示考虑排名中的前 $i$ 位，当前第 $i$ 名的下界为 $l$ 时，最少所需的公开数目。转移则需要对每个 $i$ 跑一个背包算出 $x$ 个公开信息可以组合出多少个成绩 $y$，然后预处理上一个 DP 的后缀最小值，填表法转移。时间复杂度 $O(nm^2k)$。

接下来本题有两种不同的 DP 优化思路，此处分别进行介绍：

**Sol.1 值域定义域互换**

注意到最终的答案是 $O(m)$ 量级的，因为把成绩 $S_i$ 放在数轴上，隐藏一个信息可以将原本 $[S_i, S_i]$ 增长到一个长度为 $k$ 的新区间 $[L_i', R_i']$，其中 $[S_i, S_i]\subsetneq [L_i', R_i']$，又因为整个数轴只有 $mk$ 的长度，所以最多只能隐藏 $O(m)$ 个信息，不然线段就会相交，导致无法唯一确定排名。

因为 $m < l = mk$，且当 $m$ 固定时，当前的 $l$ 越大，答案一定越优秀。于是考虑 **值域定义域互换** 的 trick，定义新的 DP 为：$\mathrm{dp}_{i, j}$ 表示考虑前 $i$ 名，隐藏了 $j$ 个信息，此时成绩下界的最大值。除开背包的复杂度，这个 DP 的时间复杂度为 $O(nm^2)$。采用压位可达性背包优化一下，背包部分变成 $O(\dfrac{nm^2k}{w})$，卡卡就过 72pts 了。

但实际上背包部分还可以做得更好。对于前 $i$ 名的可能下界，他只能在 $[S_{i+1}, S_{i}]$ 之间，否则一定会引发相交的情况。因此每个背包可能的值域大小之和为 $\sum_{1\le i \le n}S_{i} - S_{i+1} = O(mk)$，于是背包的复杂度被我们压到了 $O(m^3k)$，其中 $m^2k$ 是总状态数，因为还要新增一维表示当前隐藏题目的个数。由于是可达性背包，所以可以压位优化让复杂度除一个 $w=32$。注意这里的背包初始状态并不是 $0$，而是 $S_i$，因为我们要求的值域是 $[S_{i+1}, S_i]$，只能从真实分数里去扣掉部分题目的分数，否则直接求 $[0, S_{i+1})$ 之间的状态就相当于没有优化。为了方便转移，还需要预处理背包的前缀最大值，这部分是 $O(m^2k)$ 的，可以忽略不计。

时间复杂度 $O(nm^2 + n\log n + \dfrac{m^3k}{w})$，其中 $w = 32$。能过，但是还是不够优秀。

**Sol.2 直接 DP**

考虑直接从这个 DP 入手，观察性质。根据前文背包总状态 $\sum_{1\le i \le n}S_{i} - S_{i+1} = O(mk)$ 的观察，发现这个结论也可以适用于我们一开始的 DP 方程。那么目前的 DP 复杂度被优化至 $O(m^2k)$，背包的复杂度也是 $O(\dfrac{m^3k}{w})$，总体复杂度 $O(m^2k + \dfrac{m^3k}{w} + nm + n\log n)$。

该做法复杂度上更优，且代码更简洁。所以可能值域定义域互换在本题只是一个没有前途的部分分做法吧。


```cpp
#include <bits/stdc++.h>
#include <bits/extc++.h>
#define fi first
#define se second
#define eb(x) emplace_back(x)
#define pb(x) push_back(x)
#define lc(x) (tr[x].ls)
#define rc(x) (tr[x].rs)
using namespace std;
using namespace __gnu_pbds;
typedef long long ll;
typedef unsigned long long ull;
typedef unsigned int uint;
typedef long double ldb;
typedef __int128 i128;
using pi = pair<int, int>;
const int N = 2e4 + 5, M = 105, K = 105, MK = 1e4 + 10, inf = 0x3f3f3f3f;
int n, m, k, a[N][M], S[N], id[N], mnl[M];
map<int, int> dp[N];
pi rk[N];

bool cmp(pi x, pi y) {
    if(x.fi != y.fi) return (x.fi > y.fi);
    return (x.se < y.se);
}

bitset<M> f[M * K];

void do_knapsack(int i) {
    int L = S[i + 1], R = S[i];
    L -= S[i + 1]; R -= S[i + 1];    
    for(int p = 0; p <= R; p++) f[p].reset();
    f[R][0] = 1;
    for(int p = 1; p <= m; p++) {
        for(int j = a[id[i]][p]; j <= R; j++) {
            f[j - a[id[i]][p]] |= (f[j] << 1);
        }
    }

    memset(mnl, 0x3f, sizeof(mnl));
    for(int p = 0; p <= m; p++) {
        for(int j = 0; j <= R; j++) {
            if(f[j][p]) {
                mnl[p] = j + S[i + 1];
                break;
            }
        }
    }
}

int main()
{
    // freopen("P_13345.in", "r", stdin);
    // freopen("P_13345.out", "w", stdout);
    ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
    cin >> n >> m >> k;
    for(int i = 1; i <= n; i++) {
        int sm = 0;
        for(int j = 1; j <= m; j++) {
            cin >> a[i][j];
            sm += a[i][j];
        }
        rk[i] = {sm, i};
    }
    sort(rk + 1, rk + n + 1, cmp);

    S[0] = m * k; id[0] = 0;
    S[n + 1] = 0;
    dp[0][m * k + 1] = 0;
    for(int i = 1; i <= n; i++) {
        S[i] = rk[i].fi, id[i] = rk[i].se;
    }
    for(int i = 1; i <= n; i++) {
        int L = S[i + 1], R = S[i];
        int preL = S[i], preR = S[i - 1];
        for(int j = preR - 1; j >= preL; j--) {
            dp[i - 1][j] = min(dp[i - 1][j], dp[i - 1][j + 1]);
        }
        do_knapsack(i);
        for(int j = L; j <= R; j++) {
            dp[i][j] = inf;
            for(int p = 0; p <= m && p <= (S[i - 1] - S[i + 1]) / k; p++) {
                int P = j + k * p + (id[i] < id[i - 1]);
                if(!f[j - L][p] || P > preR) {
                    continue;
                }   
                
                P = max(P, preL);
                dp[i][j] = min(dp[i][j], dp[i - 1][P] + m - p);
            }
        }
    }

    int ans = inf;
    for(auto itm : dp[n]) {
        ans = min(ans, itm.se);
    }
    cout << ans;
    return 0;
}
```
