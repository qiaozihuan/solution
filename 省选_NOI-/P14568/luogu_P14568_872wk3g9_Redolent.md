简单计数题。

首先如果有 $2$ 在 $0$，或 $3$  在 $1$ 之前，显然无解。

然后，我们把 $0$ 和 $1$，$2$ 和 $3$ 分别取出来，设分别有 $x,y$ 个，确定这些数之间的相对顺序。这是好做的。

然后要确定 $0,1$ 和 $2,3$ 的相对顺序。那么我们按两边原来的顺序将数一个个放入序列中，将放入序列的顺序作为这个位置最终的值。这一步相当于在一个 $(x+1)\times(y+1)$ 的网格图上从左下走到右上。

然后就是其他限制了。当一个 $op_i=2$ 在 $op_j=1$ 左侧时，限制为向上的第 $i$ 步要在向右的第 $j$ 步之前走，也就是左上的一块矩形不能走。对于 $3,0$ 是同理的，右下一块矩形不能走。直接打上标记之后做 $O(n^2)$ 的 dp 即可。

### 代码：

```cpp
#include <bits/stdc++.h>
using namespace std;
constexpr int N=5e3+3,mod=998244353;
int n,a[N],b[N],cnt0,cnt1,dp[N][N];
signed main(){
    ios::sync_with_stdio(false);
    cin.tie(0),cout.tie(0);
    cin>>n;
    for(int i=1;i<=n;i++)cin>>a[i];
    for(int i=1,t0=0,t1=1;i<=n;i++){
        if(a[i]&1){
            if(a[i]<t1){cout<<"0\n";return 0;}
            t1=a[i];
        }else{
            if(a[i]<t0){cout<<"0\n";return 0;}
            t0=a[i];
        }
    }
    int last0=0,last1=0;
    for(int i=1;i<=n;i++){
        if(a[i]==0){
            last0=i;
            for(int j=1;j<i;j++)if(a[j]==0||a[j]==1)b[j]++;
            ++cnt0,b[i]=1;
        }else if(a[i]==1)b[i]=++cnt0,last1=i;
    }
    for(int i=n;i>=1;i--){
        if(a[i]==2){
            for(int j=n;j>i;j--)if(a[j]==2||a[j]==3)b[j]++;
            ++cnt1,b[i]=1;
        }else if(a[i]==3)b[i]=++cnt1;
    }
    if(last0>last1){
        for(int i=1,last=0;i<=n;i++){
            if(a[i]==3)last=i;
            if(a[i]==0&&last)dp[b[i]-1][b[last]]=-1,last=0;
        }
        for(int i=cnt0;i>=0;i--){
            for(int j=0;j<=cnt1;j++){
                if(dp[i][j]==-1){
                    if(i)dp[i-1][j]=-1;
                    dp[i][j+1]=-1;
                }
            }
        }
        dp[0][0]=1;
        for(int i=0;i<=cnt0;i++){
            for(int j=(i==0);j<=cnt1;j++){
                if(dp[i][j]==-1)continue;
                if(i&&dp[i-1][j]!=-1)dp[i][j]+=dp[i-1][j];
                if(j&&dp[i][j-1]!=-1)dp[i][j]+=dp[i][j-1];
                if(dp[i][j]>=mod)dp[i][j]-=mod;
            }
        }
        cout<<dp[cnt0][cnt1]<<'\n';
    }else{
        for(int i=1,last=0;i<=n;i++){
            if(a[i]==2)last=i;
            if(a[i]==1&&last)dp[b[i]][b[last]-1]=-1,last=0;
        }
        for(int i=0;i<=cnt0;i++){
            for(int j=cnt1;j>=0;j--){
                if(dp[i][j]==-1){
                    dp[i+1][j]=-1;
                    if(j)dp[i][j-1]=-1;
                }
            }
        }
        dp[0][0]=1;
        for(int i=0;i<=cnt0;i++){
            for(int j=(i==0);j<=cnt1;j++){
                if(dp[i][j]==-1)continue;
                if(i&&dp[i-1][j]!=-1)dp[i][j]+=dp[i-1][j];
                if(j&&dp[i][j-1]!=-1)dp[i][j]+=dp[i][j-1];
                if(dp[i][j]>=mod)dp[i][j]-=mod;
            }
        }
        cout<<dp[cnt0][cnt1]<<'\n';
    }
    return 0;
}
```
