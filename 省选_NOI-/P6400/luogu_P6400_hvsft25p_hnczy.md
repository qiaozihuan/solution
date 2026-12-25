这道题很容易想到使用数位 dp 的方法来解决。

那最难的东西是什么？是这里还要乘一个原数。

欸，那如果有个东西很难解决，那是否可以枚举呢？

这里当然不是枚举原数，而是枚举每个质因子的数量，令枚举的质因子的积是 $tmp$ 那我们就直接求出在 $r \div tmp$ 到 $(l-1)\div tmp$ 中间有多少个数是符合我们枚举的质因子个数即可，当然这个的时间复杂度也是对的。

但是，当我们看到空间限制的这么死，我陷入了沉思。那怎么办？欸，我们知道，各个数位的积肯定是小于原数的，那各个数位的积的平方就小于 $r$ 即可，那我们的空间就可以减掉大半了。

```c++
#include <bits/stdc++.h>
#define int long long
using namespace std;
int l, r, ans, a[20];
int dp[19][30][20][12][12];
bitset<12> vis[19][30][20][12];
const int t[10][5] = { { 0, 0, 0, 0 }, { 0, 0, 0, 0 }, { 1, 0, 0, 0 }, { 0, 1, 0, 0 }, { 2, 0, 0, 0 },
                       { 0, 0, 1, 0 }, { 1, 1, 0, 0 }, { 0, 0, 0, 1 }, { 3, 0, 0, 0 }, { 0, 2, 0, 0 } };
int dfs(int len, int l2, int l3, int l5, int l7, bool lim, bool pre) {
    if (l2 < 0 || l3 < 0 || l5 < 0 || l7 < 0)
        return 0;
    if (!len) {
        if (l2 | l3 | l5 | l7 | pre)
            return 0;
        return 1;
    }
    if (!lim && !pre && vis[len][l2][l3][l5][l7])
        return dp[len][l2][l3][l5][l7];
    int res = 0;
    for (int i = lim ? a[len] : 9; i >= 1; i--) {
        res += dfs(len - 1, l2 - t[i][0], l3 - t[i][1], l5 - t[i][2], l7 - t[i][3], lim && a[len] == i, 0);
    }
    if (pre)
        res += dfs(len - 1, l2, l3, l5, l7, lim && a[len] == 0, 1);
    if (!lim && !pre) {
        vis[len][l2][l3][l5][l7] = 1;
        dp[len][l2][l3][l5][l7] = res;
    }
    return res;
}
int solve(int x, int l2, int l3, int l5, int l7) {
    if (x <= 0)
        return 0;
    int len = 0;
    while (x) {
        a[++len] = x % 10;
        x /= 10;
    }
    return dfs(len, l2, l3, l5, l7, 1, 1);
}
signed main() {
    // cout<<t[4][0]<<endl;
    scanf("%lld%lld", &l, &r);
    for (int l2 = 0, k1 = 1; l2 <= 28, k1 * k1 <= r; l2++, k1 *= 2)
        for (int l3 = 0, k2 = 1; l3 <= 20 && k1 * k2 <= sqrt(r); l3++, k2 *= 3)
            for (int l5 = 0, k3 = 1; l5 <= 11 && k1 * k2 * k3 <= sqrt(r); l5++, k3 *= 5)
                for (int l7 = 0, k4 = 1; l7 <= 11; l7++, k4 *= 7) {
                    if (k1 * k2 * k3 * k4 > sqrt(r))
                        continue;
                    int tmp = k1 * k2 * k3 * k4;
                    ans += solve(r / tmp, l2, l3, l5, l7) - solve((l - 1) / tmp, l2, l3, l5, l7);
                    // cout<<ans<<" "<<l2<<" "<<l3<<" "<<l5<<" "<<l7<<endl;
                }
    printf("%lld", ans);
    return 0;
}
