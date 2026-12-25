来一篇时间复杂度 $O(n^5)$ 的题解。

首先这个仙力值的种数相当于每次删去序列值相同的一段，删完后两边拼接，将其删空的方案数。

那么我们很容易想到区间 DP，设 $dp_{i,j,times}$ 表示区间 $[i,j]$ 删了 $times$ 次删完的方案数。为什么要记录删除次数？后面会讲。

如何转移？枚举区间之后，再枚举一个 $k$，表示最后一次删除的第一个数下标是 $k$。那么 $k$ 左边的数要删完，$k$ 右边的数要么删完，要么只剩下一些颜色为 $a_k$ 的玉石。于是我们还要设 $f_{i,j,times,col}$ 表示区间 $[i,j]$ 删了 $times$ 次使区间内只剩下颜色为 $col$ 的方案数。

接下来我们枚举 $ta$ 和 $tb$，即左右两边删除次数。那么一旦确定，两边的删除方案还有 $C_{ta+tb}^{ta}$ 种方法穿插起来。于是得到状态转移方程：

$f_{i,j,ta+tb,a[k]}=dp_{i,k-1,ta}\times(f_{k+1,j,tb,a[k]}+dp_{k+1,j,tb})\times C_{ta+tb}^{ta}$

从 $f$ 推回 $dp$：$dp_{i,j,k}=\sum_{c=1}^n f_{i,j,k-1,c}$

答案即为 $\sum_{i=1}^n dp_{1,n,i}$。

不要忘了杨辉三角预处理组合数。

分析时间复杂度：枚举区间 $O(n^2)$，枚举 $k$ $O(n)$，枚举 $ta$ 和 $tb$ $O(n^2)$，总共 $O(n^5)$，常数很小。

code:

```cpp
#include<bits/stdc++.h> 
using namespace std;
int n,a[55];
long long dp[55][55][55],f[55][55][55][55],C[55][55];
const long long mod=1e9+7;
int main()
{
	scanf("%d",&n);
	for(int i=1;i<=n;i++) scanf("%d",&a[i]),f[i][i][0][a[i]]=1,dp[i][i][1]=1;
	C[0][0]=1;
	for(int i=1;i<=n;i++)
	{
		C[i][0]=1;
		for(int j=1;j<=i;j++)
			C[i][j]=(C[i-1][j]+C[i-1][j-1])%mod;
	}
	for(int i=1;i<=n+1;i++) dp[i][i-1][0]=1;
	for(int l=2;l<=n;l++)
		for(int i=1;i+l-1<=n;i++)
		{
			int j=i+l-1;
			for(int k=i;k<=j;k++)
				for(int ta=0;ta<=k-i;ta++)
					for(int tb=0;tb<=j-k;tb++)
						(f[i][j][ta+tb][a[k]]+=dp[i][k-1][ta]*(f[k+1][j][tb][a[k]]+dp[k+1][j][tb])%mod*C[ta+tb][ta]%mod)%=mod;
			for(int k=1;k<=l;k++)
				for(int c=1;c<=n;c++)
					(dp[i][j][k]+=f[i][j][k-1][c])%=mod;//注意这里是k-1,因为从颜色相同还要再删一次才删完
		}
	long long ans=0;
	for(int i=1;i<=n;i++) (ans+=dp[1][n][i])%=mod;
	printf("%lld\n",ans);
	return 0;
}
```
