一道好题。

## 题目描述

题面说的很清楚了，我要解释一点：如果有两个排列 $p$ 生成同一个数组 $a$，最后只算一种（因为题目问的是 $a$ 的数量不是 $p$ 的数量）。

## 思路

首先观察到可能有多个 $p$ 对应同一个 $a$，所以考虑计算 $p$ 而不是计算 $a$。

发现一个性质：如果一个 $a$ 可以由一个（或多个）$p$ 生成得出，那么 $a$ 一定满足 $\forall i\in[1,n], i\ge x_{a_i} \lor \max_{1\le j< i} a_j \ge y_{a_i}$。

容易发现，如果一个 $a$ 满足以上条件，那么这个 $a$ 一定可以由一个（或多个）$p$ 生成得出，这是可以证明的。

:::info[证明]

如果一个 $a$ 满足以上条件，那么可以构造一个 $p$，满足 $p_i=a_i$。

不难发现，这个 $p$ 生成的结果就是 $a$。因为在$p_i(i>1)$ 放进 $a$ 的时候 $1\sim i-1$ 已经放满了，所以 $p_i$ 只能放在 $a_i$，而 $p_1$ 会放在 $a_1$。

所以可以得到 $a$ 满足以上条件和 $a$ 可以由一个（或多个）$p$ 生成得出是等价的。

:::

那么问题变为了：求有多少个**排列** $a$，使得 $a$ 满足以上性质。

发现一个数 $t$ 要想放在 $i$ 的限制只和 $i$ 与 $\max_{1\le j<i}a_j$ 有关。

很自然地能想到一个 dp：往 $a$ 里依次填数，记 $dp_{i,j}$ 为当前填了 $i$ 个数，当前填的数最大值为 $j$。

转移分两类情况即可。

第一类：填的数 $t$ 大于 $j$，即$j<t$。此时 $dp_{i,t}=\sum_{j\in S}dp_{i-1,j}$，其中 $S=\{j\in [1,n] \mid j<t \land(i\ge x_t\lor j\ge y_t)\}$。不难发现 $S$ 中的元素是连续的，分类讨论并前缀和一下即可。

:::success[code]
```cpp
pre[0]=f[i][0];
for(int j=1;j<=n;j++)pre[j]=(pre[j-1]+f[i][j])%mod;
for(int j=1;j<=n;j++)   
    if(x[j]<=i+1)f[i+1][j]=pre[j-1];
    else if(y[j]<j)f[i+1][j]=(pre[j-1]-pre[y[j]-1]+mod)%mod;
```
:::

第二类：填的数 $t$ 小于 $j$，即 $j>t$。此时转移后$j$ 不变，转移方程为 $dp_{i,j}=dp_{i-1,j}\times \operatorname{f}(i,j)$，其中 $\operatorname{f}(i,j)$ 表示在位置 $i$ 且最大值为 $j$ 时，下一步能填多少个 $t(t<j)$。

记 $\operatorname{s}(i,j)=\{ t\in[1,n] \mid x_t< i \lor y_t < j \}$。发现 $\operatorname{f}(i,j)$ 不等于 $|\operatorname{s}(i,j)|$，因为填的 $t$ 有可能会和前 $i-1$ 个填的数重复，就不满足 $a$ 是排列的条件。

不难发现，前 $i-1$ 个填的数一定都在 $\operatorname{s}(i,j)$ 中，因为 $i>i-1$ 且 $\max_{1<k<i}a_k$ 单调递增。

于是就有 $\operatorname{f}(i,j)= |\operatorname{s}(i,j)|-(i-1)$，即从 $\operatorname{s}(i,j)$ 中去掉前 $i-1$ 个填的数。

:::success[code]
代码中的 `s[i][j]` 指 $| \operatorname{s}(i,j) |$。
```cpp
for(int j=1;j<=n;j++)
    if(s[i+1][j]>i)
        (f[i+1][j]+=1ll*f[i][j]*(s[i+1][j]-i)%mod)%=mod;
```
:::

不难 $O(n^2)$ 预处理$|\operatorname{s}(i,j)|$，然后就做完了。

时间复杂度 $O(n^2)$，空间复杂度 $O(n^2)$。

## Code

:::success[code]
```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;

const int N=5010,mod=998244353;
int x[N],y[N];
int f[N][N],cnt[N],s[N][N],pre[N];
void run(){
    int n;cin>>n;
    for(int i=1;i<=n;i++)cin>>x[i];
    for(int i=1;i<=n;i++)cin>>y[i];
    for(int j=1;j<=n;j++){
        memset(cnt,0,sizeof(cnt));
        int sum=0;
        for(int i=1;i<=j;i++)
            if(y[i]<=j)sum++;
            else cnt[x[i]]++;
        int ans=0;
        for(int i=1;i<=n;i++){
            ans+=cnt[i];
            s[i][j]=sum+ans;
        }
    }
    memset(f,0,sizeof(f));
    f[0][0]=1;
    for(int i=0;i<n;i++){
        pre[0]=f[i][0];
        for(int j=1;j<=n;j++)pre[j]=(pre[j-1]+f[i][j])%mod;
        for(int j=1;j<=n;j++)   
            if(x[j]<=i+1)f[i+1][j]=pre[j-1];
            else if(y[j]<j)f[i+1][j]=(pre[j-1]-pre[y[j]-1]+mod)%mod;
        for(int j=1;j<=n;j++)
            if(s[i+1][j]>i)
                (f[i+1][j]+=1ll*f[i][j]*(s[i+1][j]-i)%mod)%=mod;
    }
    cout<<f[n][n]<<'\n';
}
int main(){
    int t = 1;
    cin >> t;
    while (t--)run();
    return 0;
}
```
:::
