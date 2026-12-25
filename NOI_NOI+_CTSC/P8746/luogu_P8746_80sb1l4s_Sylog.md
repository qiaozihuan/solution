听说新的 C++23 跑的很快，今天试试，果然好快，点赞！

**题意**\
题目的意思就是，有 $n$ 包糖果，每包重量为 $w_i$，需要分给 $m$ 个小朋友。每个小朋友分到连续的糖果包，但可以购买额外的糖果，使得某些编号的糖果有两份（每个小朋友最多只能分到一份同一编号的糖果）。目标是让小朋友分到的糖果重量的最大值和最小值的差最小。

**解题思路**\
可以使用动态规划求解。关键思路是枚举可能的最小值 $minn$，然后对于每个 $minn$，计算最大值的最小可能值，最后取所有 $minn$ 对应的差值（最大值 - $minn$）中的最小值。

动态规划状态定义为：\
$dp_{i,j,k}$ 表示已经分配了 $i$ 个区间（即 $i$ 个小朋友），上一个使用一颗糖的位置在 $j$，上一个使用两颗糖的位置在 $k$（且满足 $j \ge k$），此时最大值的最小值。

状态转移有两种：不取新的两颗糖，即从 $dp_{i,j,k-1}$ 转移过来；从 $t \le k$ 的位置开始取一段，使得这段的和 $\ge \min n$，并取最大的 $t$ 使得转移的值最小。\
为了优化空间，可以使用滚动数组。为了减少枚举量，需要预处理所有可能的连续段和作为 $\min n$ 的候选值。

[AC 记录，第一篇紫题题解](https://www.luogu.com.cn/record/232036550)

:::success[代码实现]{open}
```cpp
#include<iostream>
#include<algorithm>
#include<cstring>
#include<set>
#include<vector>
using namespace std;
const int N=105,M=55;
const int INF=0x3f3f3f3f;
int n,m,w[N],s[N];
int dp[2][N][N];
int main(){
    cin>>n>>m;
    for(int i=1;i<=n;i++){
        cin>>w[i];
        s[i]=s[i-1]+w[i];
    }
    if(m==0){
        cout<<0<<endl;
        return 0;
    }
    set<int>mins;
    for(int i=0;i<=n;i++){
        for(int j=i+1;j<=n;j++){
            int seg=s[j]-s[i];
            mins.insert(seg);
        }
    }
    mins.insert(0);
    vector<int>minl(mins.begin(),mins.end());
    sort(minl.begin(),minl.end());
    int ans=INF;
    for(int minn:minl){
        if(minn*m>2*s[n])continue;
        memset(dp,0x3f,sizeof(dp));
        dp[0][0][0]=0;
        int cur=0;
        for(int i=1;i<=m;i++){
            cur^=1;
            memset(dp[cur],0x3f,sizeof(dp[cur]));
            for(int k=0;k<=n;k++){
                int t0=0;
                for(int j=k;j<=n;j++){
                    if(k>0){
                        dp[cur][j][k]=min(dp[cur][j][k],dp[cur][j][k-1]);
                    }
                    while(t0<k&&s[j]-s[t0+1]>=minn){
                        t0++;
                    }
                    if(s[j]-s[t0]>=minn){
                        if(dp[1-cur][k][t0]!=INF){
                            int new_val=max(dp[1-cur][k][t0],s[j]-s[t0]);
                            dp[cur][j][k]=min(dp[cur][j][k],new_val);
                        }
                    }
                }
            }
        }
        int max_val=INF;
        for(int k=0;k<=n;k++){
            if(dp[cur][n][k]<max_val){
                max_val=dp[cur][n][k];
            }
        }
        if(max_val!=INF){
            ans=min(ans,max_val-minn);
        }
    }
    cout<<ans<<endl;
    return 0;
}
```
:::
