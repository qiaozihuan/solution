玄学 DP 题。

首先是玄学的状态。我们定义 $f_{i,j,0/1}$ 为构造长度为 $i$ 且数的种类为 $j$，当前不合法或合法的序列总数。

然后是玄学的转移。

* $f_{i,j,1} = f_{i-1,j,1} \times j + f_{i-1,j,0} \times j$

前面那一项的意思是在原本合法的序列再插入一个出现过的数 $k$，由于原序列合法，一定存在一个长度 $ \ge 2$ 的 $k$ 连续段，把新的数插在那里就好了。后面那一项的意思是原本不合法的序列再插入一个出现过的数 $k$，由于原序列不合法，一定存在一个孤零零的 $k$，新的 $k$ 和它配对就能变得合法。

* $f_{i,j,0} = f_{i-1,j-1,1} \times (m - j + 1) + f_{i-1,j,0} \times (m - j)$

前面那一项的意思是在原本合法的序列再插入一个没有出现过的数，这会让这个序列变得不合法。对于后面那一项而言，序列只会变得更加不合法。

时间复杂度 $O(n^2)$。
# CODE
```cpp
#include<bits/stdc++.h>
#define int long long
#define void inline void
using namespace std;
const int maxn = 3e+3 + 3, mod = 1e+9 + 7;
int n, m;
int f[2][maxn][2];
signed main()
{
    ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
    cin >> n >> m;
    f[0][0][1] = 1;
    for (int i = 1; i <= n; i++)
    {
        memset(f[i & 1], 0, sizeof(f[i & 1]));
        for (int j = 1; j <= min(i, m); j++)
        {
            f[i & 1][j][1] = (f[(i & 1) ^ 1][j][1] * j % mod + f[(i & 1) ^ 1][j][0] * j % mod) % mod;
            f[i & 1][j][0] = (f[(i & 1) ^ 1][j - 1][1] * (m - j + 1) % mod + f[(i & 1) ^ 1][j][0] * (m - j) % mod) % mod;
        }
    }
    int ans = 0;
    for (int i = 0; i <= min(n, m); i++)
    {
        ans = (ans + f[n & 1][i][1]) % mod;
    }
    cout << ans;
    return 0;
}
```
