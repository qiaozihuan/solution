题出的太好了，膜拜出题人。

尝试一些贪心策略后发现都是假的，又发现数据范围比较小，考虑 DP。

将操作序列反过来，进行刻画：

- 如果说 $a_i=0$，那么就将 `now` 累加一个。
- 如果说 $a_i>0$，此时有两种选择。第一种就是选择把自己删掉，你需要保证此时 `now` 不为 $0$，然后 `now` 就会减少一个。第二种就是啥都不干，此时 `now` 会被清空。

有的同学就会问了，你删队首的操作哪里去了？我们发现最后保留的数量是一定的。所以当你选够了数量，直接结束就行，这个思路来自 [Deepsick](https://www.luogu.com.cn/user/2004018) 大佬。

有了这个视角，DP 设计就很简单了，设 $dp_{i,j}$ 表示到了 $i$ 保留了 $j$ 个数的最大和。我们随便转移一下，答案其实就是 $\max_{i=1}^n dp_{i,m}$，其中 $n$ 为非零个数，$m$ 为最后保留的数量。

时间复杂度 $O(n^2)$，跑得非常快。

## Code

```cpp
#include <iostream>
#include <queue>
#include <cstring>
#define int long long
using namespace std;

const int N = 1e3 + 5;
int a[N], b[N];
int dp[N][N];

signed main()
{
    int m;
    cin >> m;
    int cur = 0, num = m;
    while (m--)
    {
        int x;
        cin >> x;
        if (x == 0) b[cur]++, num -= 2;
        else a[++cur] = x;
    }
    int n = cur;
    memset(dp, -0x3f, sizeof(dp));
    dp[n+1][0] = 0;
    int ans = 0;
    for (int i = n; i >= 1; i--)
    {
        for (int j = 1; j <= num; j++) dp[i][j] = dp[i+1][j-1] + a[i];
        int c = i, now = 1-b[c];
        while (now > 0 && c < n) now += 1-b[++c];
        if (now <= 0) for (int j = 0; j <= num; j++) dp[i][j] = max(dp[i][j], dp[c+1][j]);
        ans = max(ans, dp[i][num]);
    }
    cout << ans << endl;
    
    return 0;
}
```
