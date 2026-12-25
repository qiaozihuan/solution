$|s_i|+\sum\limits_{x\in s_i}val_x$

只需要把 $val_x$ 加一，就等于 $\sum\limits_{x\in s_i}val_x$。

看到这个东西很想 dp。考虑一个点可以作为哪些点的轻儿子。令一个点的重儿子为 $son_i$。则 $j$ 可以作为 $i$ 轻儿子当且仅当 $i<j<son_i$。

$\prod\limits_{i=1}^{k}\sum\limits_{x\in s_i}val_x$ 等价于在每条链上选择一个点，再把每个贡献点的 $val$ 相乘。把这些选贡献点的方案和起来就是答案。

另 $dp_{i,j,k}$ 表示考虑前 $i$ 个点，有 $j$ 条链的末尾 $>i$ 且没选贡献点，有 $k$ 条链的末尾 $>i$ 且已经选择贡献点。

### 若 $i$ 作为一条链的开头，则可以链接到 $j,k$ 的链上（因为这些链末尾 $>i$，所以 $i$ 是可以做这些链目前的末尾的轻儿子）：

- $i$ 不是贡献点：$dp_{i+1,j+1,k}\gets dp_{i,j,k}(j+k)$。

- $i$ 是贡献点且不是叶子：$dp_{i+1,j,k+1}\gets dp_{i,j,k}(j+k)val_i$。

- $i$ 是贡献点且是叶子：$dp_{i+1,j,k}\gets dp_{i,j,k}(j+k)val_i$。

### $i$ 作为了 $j$ 中的一条链的末尾的重儿子：

- $i$ 不是贡献点：$dp_{i+1,j,k}\gets dp_{i,j,k}j$。

- $i$ 是贡献点且不是叶子：$dp_{i+1,j-1,k+1}\gets dp_{i,j,k}j val_i$。

- $i$ 是贡献点且是叶子：$dp_{i+1,j-1,k}\gets dp_{i,j,k}j val_i$。

### $i$ 作为了 $k$ 中的一条链的末尾的重儿子：

- $i$ 是叶子：$dp_{i+1,j,k-1}\gets dp_{i,j,k}k$。

- $i$ 不是叶子：$dp_{i+1,j,k}\gets dp_{i,j,k}k$。

代码：

```cpp
#include <bits/stdc++.h>
using namespace std;
int n;
long long a[505];
const long long mod=998244353;
long long dp[2][505][505];
int main(){
    scanf("%d",&n);
    for(int i=1;i<=n;i++) scanf("%lld",&a[i]),a[i]++;
    dp[1][1][0]=1; dp[1][0][1]=a[1]; dp[1][0][0]=a[1];
    for(int i=2,u=0;i<=n;i++,u^=1)
        for(int j=0;j<i;j++)
           for(int k=0;j+k<i;k++){
                dp[u][j+1][k]=(dp[u][j+1][k]+dp[u^1][j][k]*(j+k))%mod;
                dp[u][j][k+1]=(dp[u][j][k+1]+dp[u^1][j][k]*(j+k)%mod*a[i])%mod;
                if(j){
                    dp[u][j-1][k+1]=(dp[u][j-1][k+1]+dp[u^1][j][k]*j%mod*a[i])%mod;
                    dp[u][j-1][k]=(dp[u][j-1][k]+dp[u^1][j][k]*j%mod*a[i])%mod;
                }
                if(k) dp[u][j][k-1]=(dp[u][j][k-1]+dp[u^1][j][k]*k)%mod;
                dp[u][j][k]=(dp[u][j][k]+dp[u^1][j][k]*(j+k)%mod*(1+a[i]))%mod;
                dp[u^1][j][k]=0;
           }
    printf("%lld",dp[n&1][0][0]);
    return 0;
}

```
