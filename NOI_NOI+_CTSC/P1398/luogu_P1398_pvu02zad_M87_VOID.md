非常阴间的一道 DP 题，令人窒息的代码量。

## Part 1 : 状态定义

根据本题为最优解问题，且满足无后效性，那极有可能是 DP。然后发现 $N$ 和 $M$ 好像都挺小的不到 $1000$，那应该是三维 DP。滚动数组优化一下空间和时间都是没问题的。

可以发现这个图案可以分成 $11$ 种情况，而且全部都是宽度为 $1$ 矩形，从左到右搜一遍总共就是 $11$ 种情况，~~已经开始头疼了~~，分别是：$N$ 左边和右边的两个矩形，$N$ 中间的一堆矩形，$N$ 和 $O$ 中间的空白部分，$O$ 的上下左右和中间 $5$ 个矩形，$O$ 和 $I$ 中间的空白部分，$I$ 上下和中间的矩形。

所以我们可以定义 $11$ 个 DP， $dp[l][r]$ 为在上界为 $L$ 下界为 $R$ 时的最大幸运度。则数据范围为 $1 \leq l \leq r \leq 150$。

那么 dp 的状态就定义好了。

## Part 2 : 状态转移方程

最麻烦的地方来了，总共 $11$ 种情况，也就是 $11$ 个 DP，所以分类讨论。

基本上所有情况都可以由前面的一种情况和自己转移来的，除了两种：第五种只能由第四种转过来，第七种只能由第六种转过来，因为他俩都只有一列。其他就都可以由前面一种转过来或者自己新开一列了。

那么可以发现，能用前缀和数组优化，所以把每个 dp 的 $l$ 和 $r$ 都枚举一遍求值就可以了，**记得初始化！**

## AC code

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N=154;
const int M=504;
ll n,m,dp4,dp8,ans,INF;
ll a[M][N],s[N];
ll dp1[N][N],dp2[N][N],dp3[N][N];
ll dp5[N][N],dp6[N][N],dp7[N][N];
ll dp9[N][N],dp10[N][N],dp11[N][N];
ll s1[N][N],s2[N][N];
int main(){
    ios::sync_with_stdio(false);
    cin.tie(0);
    cout.tie(0);
    cin>>n>>m;
    for(int i=1;i<=n;i++){
        for(int j=1;j<=m;j++){
            cin>>a[j][n-i+1];
        }
    }
    memset(dp1,-63,sizeof(dp1));
    memset(dp2,-63,sizeof(dp2));
    memset(dp3,-63,sizeof(dp3));
    memset(dp5,-63,sizeof(dp5));
    memset(dp6,-63,sizeof(dp6));
    memset(dp7,-63,sizeof(dp7));
    memset(dp9,-63,sizeof(dp9));
    memset(dp10,-63,sizeof(dp10));
    memset(dp11,-63,sizeof(dp11));
    memset(s1,-63,sizeof(s1));
    memset(s2,-63,sizeof(s2));
    INF=-dp1[0][0];
    dp4=dp8=ans=-INF;
    for(int j=1;j<=m;j++){
        for(int i=1;i<=n;i++){
            s[i]=s[i-1]+a[j][i];
        }
        for(int l=1;l<=n;l++){
            for(int r=l+2;r<=n;r++){
                ans=max(ans,dp11[l][r]=max(dp11[l][r],dp10[l][r])+a[j][l]+a[j][r]);
            }
        }
        for(int l=1;l<=n;l++){
            for(int r=l+2;r<=n;r++){
                dp10[l][r]=max(dp10[l][r],dp9[l][r])+s[r]-s[l-1];
            }
        }
        for(int l=1;l<=n;l++){
            for(int r=l+2;r<=n;r++){
                dp9[l][r]=max(dp9[l][r],dp8)+a[j][l]+a[j][r];
            }
        }
        for(int l=1;l<=n;l++){
            for(int r=l+2;r<=n;r++){
                dp8=max(dp8,dp7[l][r]);
            }
        }
        for(int l=1;l<=n;l++){
            for(int r=l+2;r<=n;r++){
                dp7[l][r]=dp6[l][r]+s[r]-s[l-1];
            }
        }
        for(int l=1;l<=n;l++){
            for(int r=l+2;r<=n;r++){
                dp6[l][r]=max(dp6[l][r],dp5[l][r])+a[j][l]+a[j][r];
            }
        }
        for(int l=1;l<=n;l++){
            for(int r=l+2;r<=n;r++){
                dp5[l][r]=dp4+s[r]-s[l-1];
            }
        }
        for(int l=1;l<=n;l++){
            for(int r=l+1;r<=n;r++){
                dp4=max(dp4,dp3[l][r]);
            }
        }
        for(int l=1;l<=n;l++){
            ll tmp=-INF;
            for(int r=l+1;r<=n;r++){
                tmp=max(tmp,dp2[l][r-1]);
                dp3[l][r]=max(dp3[l][r],tmp)+s[r]-s[l-1];
            }
        }
        for(int r=1;r<=n;r++){
            ll tmp=s2[r+1][r];    
            for(int l=r;l;l--){
                tmp=max(tmp,s2[l][r]);
                dp2[l][r]=max(s1[l-1][r],tmp)+s[r]-s[l-1];
            }
        }  
        for(int l=1;l<=n;l++){
            for(int r=l;r<=n;r++){
                dp1[l][r]=max(0ll,dp1[l][r])+s[r]-s[l-1];
            }
        }
        for(int l=1;l<=n;l++){
            for(int r=n;r;r--){
                s2[l][r]=max(dp2[l][r],s2[l][r+1]);
            }
        }
        for(int r=1;r<=n;r++){
            for(int l=1;l<=n;l++){
                s1[l][r]=max(dp1[l][r],s1[l-1][r]);
            }
        }
    }    
    cout<<ans;
}
```

#### Tips : 

1. 程序中也可以使用一个三维 dp，但是会浪费亿些空间所以我直接定义了 $11$ 个 dp。

1. 程序有那么亿点大，仔细检查别出毛病，~~也别写到一半写崩了不写了~~。

最后祝各位 AC 这道题！
