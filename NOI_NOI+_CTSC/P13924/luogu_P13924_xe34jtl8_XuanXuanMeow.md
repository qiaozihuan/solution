# 题目大意
给定 $n$ 颗有很多树枝的树，树枝上覆盖有雪，保留 $k$ 棵树，剩下的全部删去，雪垂直落下，直到落在其他未删去的树上或地上，最大化没有落到地上雪的数量。

# 思路

由于题目保证每根树枝所占据的方格不包含任何其他树枝或树干。所以可以知道，一棵树删去后留下的雪只跟前后的树有关。

$n$ 选 $k$，带有数量限制，非常自然想到 `wqs二分`。

`wqs二分` 具体而言就是通过赋予保留操作一定代价，从而使保留的物品更多不一定更优从而满足数量限制。

`wqs二分` 需要满足答案具有凸性，凸性可以通过观察，打表发现，但严格证明不是很简单。

在本题中，可以赋予留树操作一个额外代价 $d$。容易发现，随着 $d$ 的不断增大，留下的树会越来越少，满足单调递减，具有凸性。

而 $d$ 又从何而来，直接二分 $d$ 后跑出本代价下最优解选择的个数，如果大于 $k$ 就增大 $d$，小于则减少 $d$。

求出满足选择 $k$ 个的 $d$ 之后，只需要在原答案的基础上加回额外扣去的代价即可，即 $kd$。（选择了 $k$ 个，每个多扣了 $d$。）

综上所述，先预处理出每棵树与前一颗树是否保留所对应的雪增量，在下文本增量用 $v_{i,0/1,0/1}$ 表示，代表第 $i-1$ 颗树保留/不保留，第 $i$ 颗树保留/不保留的增量，之后定义 $dp_{i,0/1}$ 表示处理到第 $i$ 颗树，这棵树是否保留，转移时记录从那个状态转移过来，可以列转移方程如下。
$$
dp_{i,0} = \max (dp_{i-1,0} + v_{i,0,0},dp_{i-1,1} + v_{i,1,0})
$$
$$
dp_{i,1} = \max (dp_{i-1,0} + v_{i,0,1},dp_{i-1,1} + v_{i,1,1}) - k
$$
之后从 $dp_{n,0}$ 和 $dp_{n,1}$ 选取优解，根据转移状态记录不断回跳记录保留的个数后二分即可。

代码如下：
```cpp
#include <bits/stdc++.h>
using namespace std;
const int N = 1e5 + 5;
const int T = 15;
const int inf = 1e9 + 5;
int n,k,t[N][2],pos[N],s[N],lg,rg,ans;
long long dp[N][2],v[N][2][2],sum,l[2][T],h[2][T];
inline int check(int k){
    for (int i = 1;i <= n;++i) t[i][0] = ((dp[i - 1][0] + v[i][0][0] > dp[i - 1][1] + v[i][1][0])?0:1),t[i][1] = ((dp[i - 1][0] + v[i][0][1] > dp[i - 1][1] + v[i][1][1])?0:1),dp[i][0] = dp[i - 1][t[i][0]] + v[i][t[i][0]][0],dp[i][1] = dp[i - 1][t[i][1]] + v[i][t[i][1]][1] - k;
    int pos = 0,v = (dp[n][1] > dp[n][0]?1:0);
    for (int i = n;i >= 1;--i) pos += v,v = t[i][v];
    return pos;
}
//v 0 0 0
//v 0 1 本树全部+前树部分
//v 1 0 本树部分
//v 1 1 本树全部
int main(){
    cin >> n >> k;
    for (int i = 1;i <= n;++i) cin >> pos[i];
    for (int i = 1;i <= n;++i) cin >> s[i];
    for (int i = 1;i <= n;++i){
        for (int j = 1;j <= s[i];++j) cin >> h[i & 1][j];
        sum = 0;
        for (int j = 1;j <= s[i];++j){
            cin >> l[i & 1][j];
            sum += abs(l[i & 1][j]);
        }
        v[i][1][1] = v[i][0][1] = sum;
        for (int j = 1;j <= s[i - 1];++j){
            if (l[!(i & 1)][j] < 0) continue;
            long long ml = inf;
            for (int k = 1;k <= s[i];++k) if (h[i & 1][k] < h[!(i & 1)][j] && l[i & 1][k] < 0) ml = min(ml,l[i & 1][k]);
            v[i][0][1] += max(0ll,pos[i - 1] + l[!(i & 1)][j] -  pos[i] - ml + 1);
        }
        for (int j = 1;j <= s[i];++j){
            if (l[i & 1][j] > 0) continue;
            long long ml = -inf;
            for (int k = 1;k <= s[i - 1];++k) if (h[i & 1][j] > h[!(i & 1)][k] && l[!(i & 1)][k] > 0) ml = max(ml,l[!(i & 1)][k]);
            v[i][1][0] += max(0ll,pos[i - 1] + ml - pos[i] - l[i & 1][j] + 1);
        }
    }
    lg = 0,rg = 1e9;
    while (lg <= rg){
        int mid = (lg + rg) >> 1,mider = check(mid);
        if (mider >= k) ans = mid,lg = mid + 1;
        else rg = mid - 1;
    }
    check(ans);
    cout << max(dp[n][1],dp[n][0]) + k * ans;
}
```
