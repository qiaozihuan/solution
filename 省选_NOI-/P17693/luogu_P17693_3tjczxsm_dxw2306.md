## 题意

转换一下，就是求本质不同、且满足以下两个条件之一的排列数量，对 998244353 取模：

- $\forall i \in [1,n]$，有 $i \ge x_{p_i}$；
- $\forall i \in [1,n]$，存在 $k \in [1,i)$ 使 $p_k \ge y_{p_i}$。

## 做法

### 状态设计

看到这种排列计数就会想到 DP。观察题目中具有后效性的量只有当前最大值，我们考虑设计状态 $dp_{i,j}$，表示处理到第 $i$ 个数、当前最大值是 $j$ 的方案数，最后答案即为 $dp_{n,n}$。

### 转移方式

我们根据新插入的值是否为最大值分类转移。

- 第 $i$ 个值不是最大值：

  $$
  dp_{i,j} \gets dp_{i-1,j} \times \left(cnt_{i,j}-(i-1)\right)
  $$

  其中 $cnt_{i,j}$ 表示满足 $k \le j \land (x_k \le i \lor y_k \le j)$ 的 $k$ 的数量。

- 第 $i$ 个值是最大值：

  $$
  dp_{i,j} \gets \sum_{1 \le k < j} dp_{i-1,k} \left[ x_j \le i \lor y_j \le k \right]
  $$

  其中 $\left[P\right]$ 为艾弗森括号，命题 $P$ 成立时取 $1$，否则取 $0$。

于是有非常显然的 $O(n^3)$ 转移。

### 优化转移

对于第一种转移：

求 $cnt_{i,j}$ 显然可以转换成三维偏序来求解，但这太麻烦了，不多赘述，这里提供一种简单一点的方法。

再观察一下，发现每个数 $k$ 会贡献到满足下列条件之一的所有 $cnt_{i,j}$：

$$
i \in [x_k,n] \lor j \in [\max(y_k,k),n]
$$

那我们对于每个 $i$ 维护一个差分数组 $d$，$d_j$ 表示不满足 $i$ 限制、且 $\max(y_k,k) = j$ 的 $k$ 的数量和满足$x_k =j$的 $k$ 的数量之和。

于是第一种转移可以做到 $O(n^2)$。

对于第二种转移：

更新 $dp_{i,j}$ 时，能转移到它的 $dp_{i-1,k}$ 是一段连续的区间：若 $x_j \le i$，则 $k \in [1,j)$；否则 $k \in [y_j,j)$。容易想到前缀和维护。

综上，我们得到了本题的 $O(n^2)$ 做法。

## 参考实现
```
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int mx=5e3+100;
const int mod=998244353;
int dp[mx][mx],qsum[mx];
int cnt[mx];
int d[mx],vis[mx];
int x[mx],y[mx];
int n;
int fread()
{
    int x=0,w=1;char ch=getchar();
    while(ch<'0'||ch>'9') w=ch=='-'?-1:1,ch=getchar();
    while(ch>='0'&&ch<='9') x=x*10+ch-'0',ch=getchar();
    return x*w;
}
signed main()
{
    // freopen(".in","r",stdin);
    // freopen(".out","w",stdout);
    int T=fread();
    while(T--)
    {
        n=fread();
        for(int i=1;i<=n;i++) x[i]=fread();
        for(int i=1;i<=n;i++) y[i]=fread();
        dp[0][0]=1;
        for(int i=0;i<=n;i++) qsum[i]=1;
        for(int i=1;i<=n;i++)
        {
            for(int j=0;j<=n;j++) d[j]=0,dp[i][j]=0;
            for(int j=1;j<=n;j++)
            {
                if(x[j]<=i) d[j]++;
                else d[max(y[j],j)]++;
            }
            cnt[0]=d[0];
            for(int j=1;j<=n;j++) cnt[j]=cnt[j-1]+d[j],cnt[j]%=mod;
            for(int j=i;j<=n;j++)
            {
                dp[i][j]=0;
                cnt[j]=cnt[j-1]+d[j];
                dp[i][j]+=dp[i-1][j]*(cnt[j]-(i-1));
                dp[i][j]%=mod;
                if(x[j]<=i) dp[i][j]+=qsum[j-1],dp[i][j]%=mod;
                else if(j-1>y[j]-1) dp[i][j]+=qsum[j-1]-qsum[y[j]-1],dp[i][j]%=mod;
            }
            qsum[0]=0;
            for(int j=1;j<=n;j++)
            qsum[j]=(qsum[j-1]+dp[i][j])%mod;
        }
        cout<<(dp[n][n]+mod)%mod<<'\n';
    }
    return 0;
}
```
