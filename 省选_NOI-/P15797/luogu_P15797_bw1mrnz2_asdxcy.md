考虑如何设计状态转移才是完备的。需要知道当前在第几列，连通块大小和前几列的状态。基于该分析，我们得知让连通块所占的信息越少对我们而言是越有利的。

因此，我们设计 $dp_{i, j, S}$ 表示第 $i$ **当前**连通块大小为 $j$ 前面状态为 $S$ 的染色方案。额外设计 $f_i$ 表示连通块大小**不超过** $i$ 的染色方案数。这样答案是便于统计的，为：

$$
\sum_{i = 1} ^ h f_i - f_{i - 1}
$$

另外考虑状态之间的转移即可。这个可以较为简单的手模出来。

可以给一个 Hint，我 dp 中的 $S$ 是这样设计的：

```
0:?0
1:?2
2:01
3:21
```

代码：

```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;

const int N = 305;
const int mod = 998244353;
int T, n, ans, sub, f[N << 1], dp[N][N << 1][4];
char s[3][N];
bool a[N][3];

inline int DP(int x) {
    int res = 0;

    memset(dp, 0, sizeof dp);

    dp[1][2][0] = a[1][0];
	dp[1][2][1] = a[1][2];
	dp[1][1][2] = a[1][1];

    /*
        0:?0
        1:?2
        2:01
        3:21
    */

    for(int i = 1 ; i <= n ; ++ i)
        for(int j = 1 ; j <= min(2 * i, x) ; ++ j) {
            if(a[i + 1][0]) {
                dp[i + 1][3][0] += dp[i][j][3];
                dp[i + 1][j + 2][0] += dp[i][j][1] + dp[i][j][2];

                if(dp[i + 1][3][0] > mod) dp[i + 1][3][0] -= mod;
                if(dp[i + 1][j + 2][0] > mod) dp[i + 1][j + 2][0] -= mod;
            }
            if(a[i + 1][1]) {
                dp[i + 1][j + 1][2] += dp[i][j][0];
                dp[i + 1][j + 1][3] += dp[i][j][1];

                if(dp[i + 1][j + 1][2] > mod) dp[i + 1][j + 1][2] -= mod;
                if(dp[i + 1][j + 1][3] > mod) dp[i + 1][j + 1][3] -= mod;
            }
            if(a[i + 1][2]) {
                dp[i + 1][3][1] += dp[i][j][2];
                dp[i + 1][j + 2][1] += dp[i][j][3] + dp[i][j][0];

                if(dp[i + 1][3][1] > mod) dp[i + 1][3][1] -= mod;
                if(dp[i + 1][j + 2][1] > mod) dp[i + 1][j + 2][1] -= mod; 
            }
        }

    for(int i = 1 ; i <= x ; ++ i)
        for(int j = 0 ; j <= 3 ; ++ j)
            res = (res + dp[n][i][j]) % mod;

    return res;
}

signed main() {
    ios_base :: sync_with_stdio(NULL);
    cin.tie(nullptr);
    cout.tie(nullptr);

    cin >> sub >> T;

    while(T --) {
        cin >> n;
        for(int i = 0 ; i <= 2 ; ++ i)
            for(int j = 1 ; j <= n ; ++ j)
                cin >> s[i][j];

        for(int i = 1 ; i <= n ; ++ i) {
            a[i][0] = (s[0][i] != '0' && s[1][i] != '1' && s[2][i] != '1');
            a[i][1] = (s[0][i] != '1' && s[1][i] != '0' && s[2][i] != '1');
            a[i][2] = (s[0][i] != '1' && s[1][i] != '1' && s[2][i] != '0');
        }

        for(int i = 1 ; i <= 2 * n ; ++ i)
            f[i] = DP(i);

        ans = 0;

        for(int i = 1 ; i <= 2 * n ; ++ i)
            ans = (ans + (i * (f[i] - f[i - 1] + mod) % mod)) % mod;

        cout << ans << '\n';
    }

    return 0;
}
```
