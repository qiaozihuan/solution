# [P9197](https://www.luogu.com.cn/problem/P9197)   

对于这种问题有一个经典的处理方式，按值排序后从大往小扫，同时确定每一个数的位置。这时候，一个排列的总贡献就是 $\sum_{i=1}^{n-1}(a_{i+1}-a_i)\times s(i+1)$，这里 $s(x)$ 指的是将下标在 $[x,n]$ 的数加入后，连续段的个数（因为两头没有贡献，所以还要考虑两头是否被选中）。令 $dp_{i,j,k,0/1,0/1}$ 表示选了下标在 $[i,n]$ 的数，当前有 $j$ 个连续段，当前权值和为 $k$，左/右两头选/不选的方案数。注意这里记的只是连续段，并没有钦定它们的具体位置，所以限制会松很多，也很方便转移。于是每次考虑加入一个元素，考虑它是自成一段还是续上一段，或者将两段连起来，同时再考虑是否占据两头即可。    

~~丑陋的~~代码:    

```cpp
#include<bits/stdc++.h>
#define int long long
#define MOD 1000000007
using namespace std;
int n,l,a[500003],dp[103][103][1003][2][2],ans;
signed main(){
	scanf("%lld%lld",&n,&l);
	for(int i=1;i<=n;i++)scanf("%lld",&a[i]);
	if(n==1){
		puts("1");
		return 0;
	}
	sort(a+1,a+n+1);
	dp[n][1][0][0][0]=1;
	dp[n][1][0][1][0]=1;
	dp[n][1][0][0][1]=1;
	for(int i=n-1;i;i--){
		for(int j=1;j<=n-i+1;j++){
			for(int u=0;u<=l;u++){
				if(u-2ll*j*(a[i+1]-a[i])>=0){
					dp[i][j][u][0][0]+=dp[i+1][j][u-2ll*j*(a[i+1]-a[i])][0][0]*(2ll*j);
					dp[i][j][u][0][1]+=dp[i+1][j][u-2ll*j*(a[i+1]-a[i])][0][0];
					dp[i][j][u][1][0]+=dp[i+1][j][u-2ll*j*(a[i+1]-a[i])][0][0];
				}
				if(u-(2ll*j-1ll)*(a[i+1]-a[i])>=0){
					dp[i][j][u][0][1]+=dp[i+1][j][u-(2ll*j-1ll)*(a[i+1]-a[i])][0][1]*(2ll*j-1ll);
					dp[i][j][u][1][0]+=dp[i+1][j][u-(2ll*j-1ll)*(a[i+1]-a[i])][1][0]*(2ll*j-1ll);
					dp[i][j][u][1][1]+=dp[i+1][j][u-(2ll*j-1ll)*(a[i+1]-a[i])][0][1];
					dp[i][j][u][1][1]+=dp[i+1][j][u-(2ll*j-1ll)*(a[i+1]-a[i])][1][0];
				}
				if(u-(2ll*j-2ll)*(a[i+1]-a[i])>=0){
					dp[i][j][u][0][0]+=dp[i+1][j-1][u-(2ll*j-2ll)*(a[i+1]-a[i])][0][0]*j;
					dp[i][j][u][0][1]+=dp[i+1][j-1][u-(2ll*j-2ll)*(a[i+1]-a[i])][0][0];
					dp[i][j][u][1][0]+=dp[i+1][j-1][u-(2ll*j-2ll)*(a[i+1]-a[i])][0][0];
					dp[i][j][u][1][1]+=dp[i+1][j][u-(2ll*j-2ll)*(a[i+1]-a[i])][1][1]*(2ll*j-2ll);
				}
				if(u-(2ll*j-3ll)*(a[i+1]-a[i])>=0){
					dp[i][j][u][0][1]+=dp[i+1][j-1][u-(2ll*j-3ll)*(a[i+1]-a[i])][0][1]*(j-1ll);
					dp[i][j][u][1][0]+=dp[i+1][j-1][u-(2ll*j-3ll)*(a[i+1]-a[i])][1][0]*(j-1ll);
					dp[i][j][u][1][1]+=dp[i+1][j-1][u-(2ll*j-3ll)*(a[i+1]-a[i])][0][1];
					dp[i][j][u][1][1]+=dp[i+1][j-1][u-(2ll*j-3ll)*(a[i+1]-a[i])][1][0];
				}
				if(u-(2ll*j)*(a[i+1]-a[i])>=0)dp[i][j][u][1][1]+=dp[i+1][j+1][u-(2ll*j)*(a[i+1]-a[i])][1][1]*j;
				if(u-(2ll*j+1ll)*(a[i+1]-a[i])>=0)dp[i][j][u][1][0]+=dp[i+1][j+1][u-(2ll*j+1ll)*(a[i+1]-a[i])][1][0]*j;
				if(u-(2ll*j+1ll)*(a[i+1]-a[i])>=0)dp[i][j][u][0][1]+=dp[i+1][j+1][u-(2ll*j+1ll)*(a[i+1]-a[i])][0][1]*j;
				if(u-(2ll*j+2ll)*(a[i+1]-a[i])>=0)dp[i][j][u][0][0]+=dp[i+1][j+1][u-(2ll*j+2ll)*(a[i+1]-a[i])][0][0]*j;
				if(u-(2ll*j-4ll)*(a[i+1]-a[i])>=0)dp[i][j][u][1][1]+=dp[i+1][j-1][u-(2ll*j-4ll)*(a[i+1]-a[i])][1][1]*(j-2);
				dp[i][j][u][0][0]%=MOD;
				dp[i][j][u][0][1]%=MOD;
				dp[i][j][u][1][0]%=MOD;
				dp[i][j][u][1][1]%=MOD;
				if((n-i+1)+(j+1)>n)dp[i][j][u][0][0]=0;
				if((n-i+1)+j>n)dp[i][j][u][0][1]=dp[i][j][u][1][0]=0;
				if((n-i+1)+(j-1)>n)dp[i][j][u][1][1]=0;
			}
		}
	}
	for(int j=0;j<=l;j++)ans=(ans+dp[1][1][j][1][1])%MOD;
	ans+=MOD;
	ans%=MOD;
	printf("%lld",ans);
	return 0;
}
```
