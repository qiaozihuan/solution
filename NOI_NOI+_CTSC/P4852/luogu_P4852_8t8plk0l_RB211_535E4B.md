使用算法：动态规划和单调队列优化。

首先先来翻译一下题目，我们可以把连抽 $i$ 到 $i+c-1$ 看成取出 $i+1$ 到 $i+c-1$ 这一段数，问最后剩下最大总和是多少，剩下最大总和也就是想让取出来的更少。

翻译之后的题面：对于 $a_i$ 请你选出 $n$ 个长度为 $c-1$ 的区间，使得任意两个区间之间相隔的元素个数小于等于 $d+1$ 且大于等于 $1$，问如何取使得取出来数的总和最少？

这种区间选取就是模板啦，先说状态，$dp_{i,j}$ 代表目前讨论到 $i$ 且 $i$ 是最后一个区间的结尾，已经选取了 $j$ 个区间。

再说转移，除枚举前两维以外，还要枚举一下上一个区间的结尾，在所有离左端点距离大于 $0$ 且小于等于 $d+1$ 的之前的点的 dp 值加上左端点到右端点的数值和来转移。

求答案就是枚举一下最后一个区间的结尾，注意最后一个区间的结尾的最小点是 $c \times n + m - d$。

至于方案边 dp 边算就行。

以下是暴力代码。

```
#include <bits/stdc++.h>
using namespace std;
#define int long long
const int N = 2*1e5+5;
int n,m,c,d;
int a[N],sum[N];
int dp[N][65];
int lst[N][65];
int ansf[N];
signed main(){
    cin >> n >> m >> c >> d;
    int len = c*n+m;
    memset(dp,0x3f,sizeof dp);
    dp[0][0] = 0;
    for (int i = 1;i <= len; i++) cin >> a[i],sum[i] = sum[i-1]+a[i];
    for (int r = 1; r <= len; r++){
        int l = r-c+2;
        if (l < 1) continue;
        for (int j = 1; j <= n; j++){
            if (j*c > r) continue;
            for(int lstr = max(l-d-2,0LL); lstr <= l-2;lstr ++){
                int num = dp[lstr][j-1]+sum[r]-sum[l-1];
                dp[r][j] = min(num,dp[r][j]);
                if (min(num,dp[r][j]) == num) lst[r][j] = lstr;
            }
        }
    }
    int min_ = 2147483647,id;
    for (int i = max(n*c,len-d);i <= len; i++) {
        if (min_ > dp[i][n]) id = i;
        min_ = min(dp[i][n],min_);
    }
    cout << sum[len]-min_ << "\n";
    int x = id;
    for (int y = n; y >= 1; y--){
        ansf[y] = x-c+1;
        x = lst[x][y];
    }
    for (int i = 1;i <= n; i++) cout << ansf[i] << " ";
    return 0;
}
```

但是这会 TLE，就正常用单调队列维护一下区间就可以 AC 了。

```
#include <bits/stdc++.h>
using namespace std;
#define int long long
const int N = 2*1e5+5;
int n,m,c,d;
int a[N],sum[N];
int dp[N][65];
int lst[N][65];
int ansf[N];
int q[N],l=1,r=0;
signed main(){
    cin >> n >> m >> c >> d;
    int len = c*n+m;
    memset(dp,0x3f,sizeof dp);
    dp[0][0] = 0;
    for (int i = 1;i <= len; i++) cin >> a[i],sum[i] = sum[i-1]+a[i];
    for (int j = 1; j <= n; j++){
        l=1,r=0;
        for (int lstr = 0; lstr <= len;lstr ++){
            if (dp[lstr][j-1] != 0x3f3f3f3f3f3f3f3f){
                while (l <= r && dp[lstr][j-1]<=dp[q[r]][j-1]) r--;
                q[++r] = lstr;
            }
            if (l <= r && lstr-q[l] > d) l ++;
            int dpl = lstr+2,dpr = dpl+c-2;
            if (dpr>len) break;
            if (l <= r){
                dp[dpr][j] = dp[q[l]][j-1]+sum[dpr]-sum[dpl-1];
                lst[dpr][j] = q[l];
                //cout << dpr << " " << sum[dpr] << ' ' << dp[q[l]][j-1] << " " <<dp[dpr][j] << " " << j << "\n";
            }
        }
    }
    int min_ = 1e18,id;
    for (int i = max(n*c,len-d);i <= len; i++) {
        if (min_ > dp[i][n]) id = i;
        min_ = min(dp[i][n],min_);
    }
    if (min_ == 1e18){
        cout << "0\n";
        for (int i = 1;i <= n; i++) cout << i<< " ";
    }
    cout << sum[len]-min_ << "\n";
    int x = id;
    for (int y = n; y >= 1; y--){
        ansf[y] = x-c+1;
        x = lst[x][y];
    }
    for (int i = 1;i <= n; i++) cout << ansf[i] << " ";
    return 0;
}
```
