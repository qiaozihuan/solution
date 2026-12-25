[题目传送门](https://www.luogu.com.cn/problem/P7532)。

[提交记录](https://www.luogu.com.cn/record/298725301)。

# 题目思路

一道很有意思的 DP 分类讨论题。

不难发现这就是一个外凸的图形，若图形存在内凹，则根据性质 $3$ 和 性质 $4$，该构成该图形的点集一定不是一个「平衡的」的方格子集。

然后可以设计状态转移方程，定义 $dp_{i,l,r,o,p}$ 表示在前 $i$ 行，其中第 $i$ 行选择 $\{(i,y) \mid y \in [l,r] \}$ 加入集合，$o$ 和 $p$ 分别表示当前左右端点对于上一行是否收缩或扩大。不难发现，若先前收缩了，之后行都无法再次扩张。为方便表述，之后上一行的左右端点分别称为 $x$ 和 $y$。

- $dp_{i,l,r,0,0}$ 的状态转移：

![](https://cdn.luogu.com.cn/upload/image_hosting/tx7aklkn.webp)

发现 $x,y \in [l,r]$，上一行左右端点不能收缩，所以枚举上一行的状态，加入 $dp_{i,l,r,0,0}$ 之中。因为左右端点都是扩张，不受性质的限制，可以直接单开一行。

$$
dp_{i,l,r,0,0}=\sum_{l \le x,y \le r} dp_{i-1,x,y,0,0} + 1
$$

- $dp_{i,l,r,0,1}$ 的状态转移：

![](https://cdn.luogu.com.cn/upload/image_hosting/v0as8ofd.webp)

发现 $x \in [l,r]$，但此时右端点收缩，所以上一行右端点也可以收缩。注意 $y$ 在 $dp_{i-1,x,y,0,1}$ 的取值范围，因为上一行已经收缩，所以即使上一行 $y=r$ 也无所谓。

$$
dp_{i,l,r,0,1}=\sum_{l \le x \le r,r+1 \le y \le n} dp_{i-1,x,y,0,0} + \sum_{l \le x \le r,r \le y \le n} dp_{i-1,x,y,0,1}
$$

- $dp_{i,l,r,1,0}$ 的状态转移：

![](https://cdn.luogu.com.cn/upload/image_hosting/99k7y25k.webp)

其中 $y \in [l,r]$，此时左端点收缩，所以上一行左端点也可以收缩。此时边界和上一行极为相似，大家可以试着自行推导一下，此处直接放转移：

$$
dp_{i,l,r,1,0}=\sum_{1 \le x \le l-1,l \le y \le r} dp_{i-1,x,y,0,0} + \sum_{1 \le x \le l,l \le y \le r} dp_{i-1,x,y,1,0}
$$

- $dp_{i,l,r,1,1}$ 的状态转移：

![](https://cdn.luogu.com.cn/upload/image_hosting/0s9hrirh.webp)

此时左右端点均收缩，四种状态都可以，分别计算贡献：

$$
dp_{i,l,r,1,1}=\sum_{1 \le x \le l-1,r+1 \le y \le n} dp_{i-1,x,y,0,0} + \sum_{1 \le x \le l-1,r \le y \le n} dp_{i-1,x,y,0,1} + \sum_{1 \le x \le l,r+1 \le y \le n} dp_{i-1,x,y,1,0} + \sum_{1 \le x \le l,r \le y \le n} dp_{i-1,x,y,1,1}
$$

此时时间复杂度还不达标，发现这不是维护区间和吗~~直接线段树~~，我们可以使用二维前缀和维护每一个求和，本题就做完了。

# AC CODE:

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int maxn=155,mod=1e9+7;
char mp[maxn][maxn];
int sumG[maxn][maxn],dp[maxn][maxn][maxn][2][2],dpsum[maxn][maxn][maxn][2][2];
void SumChange(int n,int i){
    for(int j=1;j<=n;j++)
        for(int k=1;k<=n;k++){
            dpsum[i][j][k][0][0]=((((dpsum[i][j-1][k][0][0]+dpsum[i][j][k-1][0][0])%mod-dpsum[i][j-1][k-1][0][0])%mod+mod)%mod+dp[i][j][k][0][0])%mod;
            dpsum[i][j][k][1][0]=((((dpsum[i][j-1][k][1][0]+dpsum[i][j][k-1][1][0])%mod-dpsum[i][j-1][k-1][1][0])%mod+mod)%mod+dp[i][j][k][1][0])%mod;
            dpsum[i][j][k][0][1]=((((dpsum[i][j-1][k][0][1]+dpsum[i][j][k-1][0][1])%mod-dpsum[i][j-1][k-1][0][1])%mod+mod)%mod+dp[i][j][k][0][1])%mod;
            dpsum[i][j][k][1][1]=((((dpsum[i][j-1][k][1][1]+dpsum[i][j][k-1][1][1])%mod-dpsum[i][j-1][k-1][1][1])%mod+mod)%mod+dp[i][j][k][1][1])%mod;
        }
}
int dpSum(int i,int linf,int lsup,int rinf,int rsup,int j,int k){return (((((dpsum[i][lsup][rsup][j][k]-dpsum[i][linf-1][rsup][j][k])%mod+mod)%mod-dpsum[i][lsup][rinf-1][j][k])%mod+mod)%mod+dpsum[i][linf-1][rinf-1][j][k])%mod;}
signed main(){
    int n;cin>>n;
    for(int i=1;i<=n;i++)for(int j=1;j<=n;j++)cin>>mp[i][j],sumG[i][j]=sumG[i][j-1]+(mp[i][j]=='G');
    for(int i=1;i<=n;i++){
        for(int nowl=n;nowl>=1;nowl--)
            for(int nowr=nowl;nowr<=n;nowr++)
                if(sumG[i][nowr]-sumG[i][nowl-1]==nowr-nowl+1){
                    dp[i][nowl][nowr][0][0]=(dpSum(i-1,nowl,nowr,nowl,nowr,0,0)+1)%mod;
                    dp[i][nowl][nowr][1][0]=(dpSum(i-1,1,nowl-1,nowl,nowr,0,0)+dpSum(i-1,1,nowl,nowl,nowr,1,0))%mod;
                    dp[i][nowl][nowr][0][1]=(dpSum(i-1,nowl,nowr,nowr+1,n,0,0)+dpSum(i-1,nowl,nowr,nowr,n,0,1))%mod;
                    dp[i][nowl][nowr][1][1]=(((dpSum(i-1,1,nowl-1,nowr+1,n,0,0)+dpSum(i-1,1,nowl-1,nowr,n,0,1))%mod+dpSum(i-1,1,nowl,nowr+1,n,1,0))%mod+dpSum(i-1,1,nowl,nowr,n,1,1))%mod;
                }
        SumChange(n,i);
    }
    int cnt=0;
    for(int i=1;i<=n;i++)
        for(int j=1;j<=n;j++)
            for(int k=1;k<=n;k++)
                for(int s1=0;s1<=1;s1++)
                    for(int s2=0;s2<=1;s2++)
                        cnt=(cnt+dp[i][j][k][s1][s2])%mod;
    cout<<(cnt%mod+mod)%mod<<"\n";
    return 0;
}
```
