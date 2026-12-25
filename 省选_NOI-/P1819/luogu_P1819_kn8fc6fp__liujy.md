## 零. 前言
- 前置知识：容斥原理，动态规划。
- 所用数组：$dp_{i,j,k}$ 表示第一个字符串前 $i$ 个，第二个字符串前 $j$ 个，第三个字符串前 $k$ 个所能组成的不重复的公共子序列数；$lsta_{i}$ 表示在第一个字符串中第 $i$ 个字符最后出现的位置，如果没有就为 $0$；$lstb_{i}$ 表示在第二个字符串中第 $i$ 个字符最后出现的位置，如果没有就为 $0$；$lstc_{i}$ 表示在第三个字符串中第 $i$ 个字符最后出现的位置，如果没有就为 $0$。
- 注意事项：下文中 $lsta_{i},lstb_{j},lstc_{k}$ 的值均不为 $0$；$a,b,c$ 分别为第一、二、三个字符串。
## 壹. 思路
考虑以下两种情况：

- $a_{i}=b_{j}=c_{k}$：有两种方式，第一种是在本来的字符串上都加上这一位，方案数为 $dp_{i-1,j-1,k-1} \times 2$；第二种就是直接另外开一个字符串，方案数为 $1$，综上所述 $dp_{i,j,k}=dp_{i-1,j-1,k-1} \times 2+1$。不过还有一种可能，就是有重复的，重复的部分就是和 $a_{i},b_{j},c_{k}$ 相同的部分，编号就是 $lsta_{i},lstb_{i},lstc_{i}$，就是要减去 $dp_{lsta_{i}-1,lstb_{i}-1,lstc_{i}-1}+1$，这个地方的推导与之前的类似。
- $a_{i},b_{j},c_{k}$ 这三个字符不完全相同：当前状态也就是需要继承上一个状态，因为有三个，因此会有重复的地方，需要用容斥计算，而上面的不用容斥是因为只有那一种，画不了。既然是继承上一个状态，那么所继承的状态就是 $dp_{i-1,j,k}+dp_{i,j-1,k}+dp_{i,j,k-1}$，但是这里面会有重复的，重复的和就是 $dp_{i-1,j-1,k}+dp_{i-1,j,k-1}+dp_{i,j-1,k-1}$，可是这个重复的里面又会有多减的，也就是 $dp_{i-1,j-1,k-1}$，综上所述 $dp_{i,j,k}=dp_{i-1,j,k}+dp_{i,j-1,k}+dp_{i,j,k-1}-(dp_{i-1,j-1,k}+dp_{i-1,j,k-1}+dp_{i,j-1,k-1})+dp_{i-1,j-1,k-1}$。
## 贰. 代码
```cpp
// P1819 公共子序列
#include<bits/stdc++.h>
const int MAXN=155;
typedef long long LL;
const LL MOD=1e8;
int n,lsta[MAXN],lstb[MAXN],lstc[MAXN];
char a[MAXN],b[MAXN],c[MAXN];
LL dp[MAXN][MAXN][MAXN];
inline void add(LL &x,LL y)
{ x=(((x%MOD)+(y%MOD))%MOD+MOD)%MOD; }
int main()
{
    scanf("%d",&n);
    while(a[1]<'a'||a[1]>'z')
        scanf("%s",(a+1));
    while(b[1]<'a'||b[1]>'z')
        scanf("%s",(b+1));
    while(c[1]<'a'||c[1]>'z')
        scanf("%s",(c+1));
    for(int i=1;i<=n;i++)
        for(int j=i-1;j>=1;j--)
            if(a[i]==a[j])
            { lsta[i]=j; break; }
    for(int i=1;i<=n;i++)
        for(int j=i-1;j>=1;j--)
            if(b[i]==b[j])
            { lstb[i]=j; break; }
    for(int i=1;i<=n;i++)
        for(int j=i-1;j>=1;j--)
            if(c[i]==c[j])
            { lstc[i]=j; break; }
    for(int i=1;i<=n;i++)
        for(int j=1;j<=n;j++)
            for(int k=1;k<=n;k++)
                if((a[i]==b[j])&&(b[j]==c[k]))
                {
                    add(dp[i][j][k],(dp[i-1][j-1][k-1]<<1LL)+1LL);
                    if((lsta[i]>0)&&(lstb[j]>0)&&(lstc[k]>0))
                        add(dp[i][j][k],-(dp[lsta[i]-1][lstb[j]-1][lstc[k]-1]+1));
                }
                else
                    add(dp[i][j][k],dp[i-1][j][k]+dp[i][j-1][k]+dp[i][j][k-1]),
                    add(dp[i][j][k],-(dp[i-1][j-1][k]+dp[i-1][j][k-1]+dp[i][j-1][k-1])),
                    add(dp[i][j][k],dp[i-1][j-1][k-1]);
    printf("%lld\n",dp[n][n][n]);
    return 0;
}
```
