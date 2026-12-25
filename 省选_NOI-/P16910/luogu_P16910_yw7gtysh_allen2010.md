首先，题目要求的总贡献似乎并不好处理，考虑转化为方案数，即统计 A 中某个数 $a_l$ 最终加入到 C 的方案数，再乘上 $a_l$。

想让 $a_l$ 进入 C 无非就两种情况：从 A 直接到 C，从 A 到 B 再到 C。总而言之必须让 $a_l$ 移出 A。注意到统计移出 A 的方案数是比较容易的，于是可以考虑这样一个容斥：总方案数等于 $a_l$ 移出 A 的方案数减去 $a_l$ 移出 A 进入 B 并且一直在 B 中的方案数。然后可以对这两种情况分别用 DP 统计。

设 $f_{i,j}$ 表示处理完前 $i$ 个操作后，A 中被移出了 $j$ 个数的方案数。初始条件为 $f_{0,0}=1$。转移是简单的，考虑每个可能操作对 $j$ 的影响即可。注意当 A 为空时，也就是 $j=n$ 时存在一种被忽略的操作 1 和操作 2。对于某个数 $a_l$ 被移出 A 的方案数，就是 $\sum_{i=l}^n f_{m,i}$。

对于 $a_l$ 被卡在 B 中的方案数，可以先考虑对每个 $l$ 分别统计。设 $dp_{i,j,k}$ 表示当前处理到第 $l$ 个数，考虑前 $i$ 个操作，A 中有 $j$ 个数被移出，B 中在 $a_l$ 上方有 $k$ 个数的方案数。特别的，当 $a_l$ 未入栈时，认为 $k$ 始终为 0。初始条件为 $dp_{0,0,0}=1$。只要考虑每个操作对 $j$ 和 $k$ 的影响即可，当 $j=l$ 时强制执行操作 2，注意 $k$ 必须非负。$a_l$ 被卡在 B 中的方案数就为 $\sum_{i=l}^n \sum_{j=0}^i dp_{m,i,j}$。

至此时间复杂度为 $O(n^3m)$，可得 60 分，考虑优化。注意到当 $a_l$ 未入栈时对于所有 $l$ DP 状态是一样的，而且与 $f$ 对应。考虑另设一个状态 $g$，从后往前推，并且始终满足 B 中底部的数不被移出。设 $g_{i,j,k}$ 表示考虑完 $i$ 到 $m$ 的所有操作，A 中还有 $j$ 个数**没有**被移出，B 中在顶部还有 $k$ 个数的方案数。这里有点抽象，其实 $k$ 可以理解为从某个操作开始 B 中数的**变化量**。初始状态是 $g_{m+1,j,k}=1$，其中 $0\le j\le n$，$0\le k\le n$。分类讨论转移即可。

最后是统计答案。对于每个 $l$，考虑它入栈的时刻 $i$。入栈前共进行了 $i-1$ 个操作，A 中恰好移出 $l-1$ 个数，方案数为 $f_{i-1,l-1}$；入栈要求 $i$ 可以为操作 2，且消耗 A 中的 1 个数；入栈后操作数从 $i+1$ 开始，A 中还有 $n-l$ 个数，同时栈中在 $a_l$ 之上没有数，方案数为 $g_{i+1,n-l,0}$。于是 $a_l$ 被卡在 B 中的方案数为 $\sum_{i=1}^m f_{i-1,l-1}\times [o_i \& 2 = 2]\times g_{i+1,n-l,0}$。

时间复杂度降至 $O(n^2m)$，空间充足不用滚动数组。

代码如下：
:::info[代码]
```cpp
#include <bits/stdc++.h>
using namespace std;
const int mod=998244353;
int a[207],o[407];
long long f[407][207];
long long g[407][207][207];
long long ans[207];
int main()
{
    int t,c;
    cin>>t>>c;
    while(t--)
    {
        int n,m;
        cin>>n>>m;
        for(int i=1;i<=n;i++) cin>>a[i];
        for(int i=1;i<=m;i++) cin>>o[i];
        memset(f,0,sizeof(f));
        f[0][0]=1;
        for(int i=1;i<=m;i++)
        {
            for(int j=0;j<=min(i,n);j++)
            {
                f[i][j]=0;
                if(o[i]&4) (f[i][j]+=f[i-1][j])%=mod;
                if((o[i]&1)&&j) (f[i][j]+=f[i-1][j-1])%=mod;
                if((o[i]&2)&&j) (f[i][j]+=f[i-1][j-1])%=mod;
                if((o[i]&1)&&j==n) (f[i][j]+=f[i-1][j])%=mod;
                if((o[i]&2)&&j==n) (f[i][j]+=f[i-1][j])%=mod;
                f[i][j]%=mod;
            }
        }
        memset(ans,0,sizeof(ans));
        for(int i=n;i>=1;i--) ans[i]=(ans[i+1]+f[m][i])%mod;
        long long ans1=0;
        for(int i=0;i<=m+1;i++)
        {
            for(int j=0;j<=n+1;j++)
            {
                for(int k=0;k<=n+1;k++) g[i][j][k]=0;
            }
        }
        memset(g,0,sizeof(g));
        for (int i=0;i<=n;i++)
        {
            for (int j=0;j<=n;j++)
            {
                g[m+1][i][j]=1;
            }
        }
        for(int i=m;i>=1;i--)
        {
            for(int j=0;j<=n;j++)
            {
                for(int k=0;k<=n;k++)
                {
                    g[i][j][k]=0;
                    if((o[i]&1)&&j) (g[i][j][k]+=g[i+1][j-1][k])%=mod;
                    if((o[i]&2)&&j&&k+1<=n) (g[i][j][k]+=g[i+1][j-1][k+1])%=mod;
                    if(j==0)
                    {
                        if(o[i]&1) (g[i][j][k]+=g[i+1][j][k])%=mod;
                        if(o[i]&2) (g[i][j][k]+=g[i+1][j][k])%=mod;
                    }
                    if((o[i]&4)&&k) (g[i][j][k]+=g[i+1][j][k-1])%=mod;
                    g[i][j][k]%=mod;
                }
            }
        }
        for(int i=1;i<=n;i++)
        {
            for(int j=1;j<=m;j++)
            {
                if(o[j]&2) ans[i]=(ans[i]+mod-(f[j-1][i-1]*g[j+1][n-i][0]%mod))%mod;
            }
            (ans1+=1ll*a[i]*ans[i]%mod)%=mod;
        }
        cout<<ans1<<endl;
    }
    return 0;
}
```

:::
