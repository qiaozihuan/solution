好搞笑的优化。

## 思路

时间倒流，问题转化为从 $G_i$ 开始，初始有 $n$ 个球，要到所有位置放球最后回到 $S_i$。

显然有 DP $f_{l,r,0/1}$ 表示放完区间 $[l,r]$ 在左侧或右侧的最小代价。

现在你可以做子任务 $1\sim 5$，考虑子任务 $6$ 只需要把 $f$ 的定义改为最小还需要的代价就可以预处理并查表了。

预处理还是 $O(n^2)$，但是可以发现有一个很搞笑的限制 $T_i \le 5 \times 10^5$，容易发现 $d$ 个不同的位置答案至少是 $\frac{d^2}{4}$，所以预处理只需要处理 $d \le 1500$ 即可，否则全为 `No`。

## 代码
```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;
const int N = 5e5 + 7, B = 1500, INF = 1e18;
int n, m, q, l, a[N], w[N], qz[N], num;
int fL[B + 5][B + 5][2], fR[B + 5][B + 5][2];
signed main() {
    cin >> m >> n;
    for (int i = 1, x; i <= m; i ++)
        cin >> x, num += !a[x], a[x] ++;
    if (num >= B) {
        cin >> q;
        while (q --) {cout << "No\n";}
        return 0;
    }
    num = 0;
    for (int i = 0; i <= n; i ++)
        if (a[i])
            num ++, w[num] = i, qz[num] = qz[num - 1] + a[i];
    n = num;

    for (int i = 1; i <= n; i ++)
        for (int j = i; j <= n; j ++)
            fL[i][j][0] = fL[i][j][1] = fR[i][j][0] = fR[i][j][1] = INF;
    fL[1][n][0] = fR[1][n][1] = 0;
    for (int len = n - 1; len >= 1; len --) {
        for (int l = 1; l + len - 1 <= n; l ++) {
            int r = l + len - 1, nw = qz[l - 1] + qz[n] - qz[r] + 1;
            if (l > 1) {
                fL[l][r][0] = min(fL[l][r][0], fL[l - 1][r][0] + nw * (w[l] - w[l - 1]));
                fL[l][r][1] = min(fL[l][r][1], fL[l - 1][r][0] + nw * (w[r] - w[l - 1]));
                fR[l][r][0] = min(fR[l][r][0], fR[l - 1][r][0] + nw * (w[l] - w[l - 1]));
                fR[l][r][1] = min(fR[l][r][1], fR[l - 1][r][0] + nw * (w[r] - w[l - 1]));
            }
            if (r < n) {
                fL[l][r][0] = min(fL[l][r][0], fL[l][r + 1][1] + nw * (w[r + 1] - w[l]));
                fL[l][r][1] = min(fL[l][r][1], fL[l][r + 1][1] + nw * (w[r + 1] - w[r]));
                fR[l][r][0] = min(fR[l][r][0], fR[l][r + 1][1] + nw * (w[r + 1] - w[l]));
                fR[l][r][1] = min(fR[l][r][1], fR[l][r + 1][1] + nw * (w[r + 1] - w[r]));
            }
        }
    }
    
    cin >> q;
    while (q --) {
        int s, t, k, ans = INF;
        cin >> s >> t >> k;
        int p = lower_bound(w + 1, w + n + 1, t) - w;
        if (p <= n)
            ans = min({ans, fL[p][p][0] + abs(t - w[p]) * (m + 1) + abs(s - w[1])
                ,fR[p][p][0] + abs(t - w[p]) * (m + 1) + abs(s - w[n])});
        if (p > 1) {
            ans = min({ans, fL[p - 1][p - 1][0] + abs(t - w[p - 1]) * (m + 1) + abs(s - w[1])
                ,fR[p - 1][p - 1][0] + abs(t - w[p - 1]) * (m + 1) + abs(s - w[n])});
        }
        cout << (ans + m <= k ? "Yes\n" : "No\n");
    }
    return 0;
}
```
