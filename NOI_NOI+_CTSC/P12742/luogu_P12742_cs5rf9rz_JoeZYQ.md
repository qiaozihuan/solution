我晚自习咋这么颓（

### 题意简述

给定一个有向图，$q$ 次询问，每次求 $u$ 到 $v$ 长度为 $d$ 且 $u,v$ 不重复经过的路径方案数。

### 思路分析

我们先不考虑限制，设 $dp_{i,j,b}$ 表示 $i$ 到 $j$ 经过 $b$ 条边的方案数。

初始状态就是 $dp_{i,i,0}=1$。

转移就是枚举一个中转点，然后第三维从 $b-1$ 转移到 $b$ 确保不重：

$$
dp_{i,j,b}=\sum_{k=1}^n dp_{i,k,b-1}\times v_{k,j}
$$

其中 $v$ 是邻接矩阵。

然后我们先考虑一个限制，定义 $dp2_{i,j,b}$ 表示 $i$ 到 $j$ 经过 $b$ 条边且不重复经过 $i$ 的方案数。

转移类似，然后要特判 $i=j$ 的时候不转移，这样可以保证不回到起点，从而避免算错。

接下来定义 $dp3_{i,j,b}$ 表示从 $i$ 到 $i$ 经过 $b$ 条边且不经过 $j$ 的方案数。

我们可以考虑容斥，转化为强制经过 $j$ 的方案数。

转化之后好做了，方案形如为强制 $i$ 到 $j$ 然后走回来，记得走回来的时候一定要用 $dp2$ 防止算重：

$$
\sum_{b'=1}^{b-1} dp_{i,j,b'}\times dp2_{j,i,b-b'}
$$

转移就是用 $dp_{i,i,b}$ 减去上式。

最后考虑算答案，定义 $dp4_{i,j,b}$ 表示 $i$ 到 $j$ 经过 $b$ 条边且不重复经过 $i,j$ 的方案数。

依旧容斥，强制重复经过 $j$，方案形如强制 $i$ 到 $j$，然后 $j$ 转圈最后回到自己，注意都要保证不重复经过 $i$，转移如下：

$$
dp4_{i,j,b}=dp2_{i,j,b}-\sum_{b'=1}^{b-1} dp4_{i,j,b'}\times dp3_{j,i,b-b'}
$$

然后实现是简单的，时间复杂度 $O(n^3d+n^2d^2+q)$。
### 代码实现
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=100+5;
int dp[N][N][N],dp2[N][N][N],dp3[N][N][N],dp4[N][N][N],h[N][N];
//dp[i][j][k] 表示 i->j 经过 k 边
//dp2[i][j][k] 表示 i->j 经过 k 边不重复经过 i
//dp3[i][j][k] 表示 i->i 经过 k 边不重复经过 j
//dp4[i][j][k] 表示 i->j 经过 k 边不重复经过 i,j
int n,m,q,mod;
void _main(){
    cin>>n>>m>>mod;
    for(int i=1;i<=m;i++){
        int x,y,z;
        cin>>x>>y;
        h[x][y]=1;
    }
    for(int i=1;i<=n;i++)dp[i][i][0]=dp2[i][i][0]=1;
    for(int B=1;B<=50;B++){
        for(int i=1;i<=n;i++){
            for(int j=1;j<=n;j++){
                for(int k=1;k<=n;k++){
                    (dp[i][j][B]+=dp[i][k][B-1]*h[k][j])%=mod;
                    if(i==j)continue;
                    (dp2[i][j][B]+=dp2[i][k][B-1]*h[k][j])%=mod;
                }
            }
        }
    }
    // for(int B=0;B<=50;B++)
    //         for(int i=1;i<=n;i++){
    //             for(int j=1;j<=n;j++){
    //                 cout<<dp[i][j][B]<<" ";
    //             }
    //             cout<<"\n";
    //         }
    for(int B=1;B<=50;B++){
        for(int i=1;i<=n;i++){
            for(int j=1;j<=n;j++){
                if(i==j)continue;
                dp3[i][j][B]=dp[i][i][B];
                for(int b=1;b<B;b++){
                    dp3[i][j][B]-=dp[i][j][b]*dp2[j][i][B-b]%mod;
                    (dp3[i][j][B]+=mod)%=mod;
                }
            }
        }
    }
    for(int B=1;B<=50;B++){
        for(int i=1;i<=n;i++){
            for(int j=1;j<=n;j++){
                if(i==j)continue;
                dp4[i][j][B]=dp2[i][j][B];
                for(int b=1;b<B;b++){
                    dp4[i][j][B]-=dp4[i][j][b]*dp3[j][i][B-b]%mod;
                    (dp4[i][j][B]+=mod)%=mod;
                }
            }
        }
    }
    cin>>q;
    while(q--){
        int x,y,z;
        cin>>x>>y>>z;
        cout<<dp4[x][y][z]<<"\n";
    }
}
signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);
    // freopen("a.in","r",stdin);
    // freopen("a.out","w",stdout);
    int T=1;
    _main();
    return 0;
}
```
