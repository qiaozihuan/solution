观察数据范围，发现可以使用分块解决。

因为 $k\le 5$，$1\le n\le 50000$，考虑 $ 240\times 240 = 57600>50000$，且 $1\sim 5$ 中的所有数都可以被 $240$ 整除，所以以 $240$ 作为一个块的固定大小是比较合适的。

在每个块内，因为实际是 DAG，可以以 $O(\sqrt{n}^2)$ 的复杂度递推处理每个块内多源最短路，然后考虑如何合并各个块。

如果询问在同一个块，直接查表解决即可。否则考虑在经过每个块的时候只有前一个块的后 $k$ 个点会与下一个块的前 $k$ 个点连接。我们可以先找出 $x$ 到它自己的块的后 $k$ 个点的值的最短路，然后再递推到下一个块的前 $k$ 个点最短路，依此类推。

时间复杂度 $O(n\sqrt n +k^2\sqrt n )$。

```c++
#include <bits/stdc++.h>
using namespace std;
#define int long long
#define pr pair<int, int>
#define fi first
#define se second
int const INF = 0x3f3f3f3f3f3f3f3f;
int const MAX = 50500;
int const lg = 240;
bool st;
int dp[245][245][245];
vector<pr> V[MAX];
int dp2[2][7];
bool ed;
signed main() {
    auto qind = [&](int t1) { return t1 / lg; };
    auto qid = [&](int t1) { return t1 % lg; };
    auto toy = [&](int t1, int t2) { return t1 * lg + t2; };
    // cerr<<(&ed-&st)/1024.0/1024.0;
    int k, n, m, o;
    cin >> k >> n >> m >> o;
    for (int i = 1; i <= m; i++) {
        int u, v, w;
        cin >> u >> v >> w;
        V[u].push_back({ v, w });
    }
    memset(dp, 0x3f, sizeof(dp));
    for (int i = 0; i <= n / lg; i++) {
        for (int j = 0; j < lg; j++) {
            if (toy(i, j) >= n)
                break;
            dp[i][j][j] = 0;
            for (int k = j; k < lg; k++) {
                if (toy(i, k) >= n)
                    break;
                for (auto qw : V[toy(i, k)]) {
                    int it = qw.fi;
                    if (qind(it) != i)
                        continue;
                    dp[i][j][qid(it)] = min(dp[i][j][qid(it)], dp[i][j][k] + qw.se);
                }
            }
        }
    }
    // for(int i=0;i<=n;i++){
    //	for(int j=0;j<=n;j++){
    //		cerr<<dp[0][i][j]<<" ";
    //	}
    //	cerr<<"\n";
    //}
    while (o--) {
        int x, y;
        cin >> x >> y;
        if (qind(x) == qind(y)) {
            int ans = dp[qind(x)][qid(x)][qid(y)];
            cout << (ans == INF ? -1 : ans) << "\n";
        } else {
            int l = qind(x), r = qind(y);
            memset(dp2, 0x3f, sizeof(dp2));
            for (int i = 0; i < k; i++) {
                dp2[l % 2][i] = dp[l][qid(x)][lg - (k - i)];
            }
            for (int i = l + 1; i < r; i++) {
                memset(dp2[i % 2], 0x3f, sizeof(dp2[i % 2]));
                int ls = i - 1;
                for (int j = 0; j < k; j++) {
                    if (dp2[ls % 2][j] == INF)
                        continue;
                    int tp = (ls + 1) * lg - (k - j);
                    for (auto it : V[tp]) {
                        for (int l = 0; l < k; l++) {
                            dp2[i % 2][l] =
                                min(dp2[i % 2][l], dp2[ls % 2][j] + it.se + dp[i][qid(it.fi)][lg - (k - l)]);
                        }
                    }
                }
            }
            int ans = INF;
            for (int i = 0; i < k; i++) {
                int ls = (r - 1);
                int tp = (ls + 1) * lg - (k - i);
                for (auto it : V[tp]) {
                    ans = min(ans, dp2[ls % 2][i] + it.se + dp[r][qid(it.fi)][qid(y)]);
                }
            }
            cout << (ans == INF ? -1 : ans) << "\n";
        }
    }
    return 0;
}
```
