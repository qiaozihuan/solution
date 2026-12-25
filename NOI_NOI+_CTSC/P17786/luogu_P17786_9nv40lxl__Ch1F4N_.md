$val_x \gets val_x+1$，贡献即为从每条重链上选一个点再将这些点的 $val$ 乘起来。

从 $n$ 到 $1$ 去 dp，我们不记录有多少条重链还没确定父亲而是记录这些没确定父亲的重链构成的**儿子集合**。

设 $dp_{i,j,k}$ 表示考虑点 $[i,n]$ 没有确定父亲的重链构成了 $j$ 个儿子集合，其中 $k$ 个儿子集合的重儿子链上还没选出一个点将其的 $val$ 乘进答案的带权方案和。

转移形如考虑点 $i$ 是否为一个叶子即是否需要花费一个儿子集合，然后讨论点 $i$ 是否将自己的 $val$ 乘进答案并考虑点 $i$ 是单开一个儿子集合（这样这个儿子集合的重儿子一定是 $i$）还是合并到别的儿子集合上（这样点 $i$ 一定不会成为父亲的重儿子）。容易做到 $O(1)$ 转移即总时间复杂度做到 $O(n^3)$。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int mod = 998244353;
const int maxn = 514;
int dp[maxn][maxn];
int g[maxn][maxn];
int val[maxn];
int n;
signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);
    cin>>n;
    for(int i=1;i<=n;i++){
        cin>>val[i];
        val[i]++;
        val[i]%=mod;
    }
    dp[0][0]=1;
    for(int i=n;i>=2;i--){
        for(int j=0;j<=n-i;j++){
            for(int k=0;k<=j;k++){
                g[j][k]=(g[j][k]+dp[j][k]*j%mod*val[i])%mod;
                g[j+1][k]=(g[j+1][k]+dp[j][k])%mod;
                g[j+1][k+1]=(g[j+1][k+1]+dp[j][k]*val[i])%mod;
                if(j>0) g[j-1][k]=(g[j-1][k]+dp[j][k]*(j-k)%mod*(j-1)%mod*val[i])%mod;
                g[j][k]=(g[j][k]+dp[j][k]*(j-k))%mod;
                g[j][k+1]=(g[j][k+1]+dp[j][k]*(j-k)%mod*val[i])%mod;
                if(j>0&&k>0) g[j-1][k-1]=(g[j-1][k-1]+dp[j][k]*k%mod*(j-1))%mod;
                g[j][k]=(g[j][k]+dp[j][k]*k)%mod;
            }
        }
        for(int j=0;j<=n-i+1;j++){
            for(int k=0;k<=j;k++){
                dp[j][k]=g[j][k];
                g[j][k]=0;
            }
        }
    }
    cout<<(dp[1][0]*val[1]+dp[1][1])%mod<<"\n";
    return 0;
}
```
