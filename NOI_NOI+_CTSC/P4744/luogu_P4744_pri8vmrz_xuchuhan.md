这为啥有紫？还有为啥要用模拟费用流？

直接做 DP，$dp_{i,j,0/1}$ 表示前 $i$ 个数，选了 $j$ 段，当前数选或不选的最大价值。那单次转移就是 $\mathcal{O(1)}$ 的。有：

$$\max(dp_{i-1,j-1,0},dp_{i-1,j-1,1},dp_{i-1,j,1})+a_i\to dp_{i,j,1}$$

$$\max(dp_{i-1,j,0},dp_{i-1,j,1})\to dp_{i,j,0}$$

但是你发现还有一个问题是处理环。这里有一个比断环成链更简单的做法，就是强制钦定 $1$ 和 $n$ 是否相连（成为一段）。不相连就正常线性做，相连就把初始状态设为 $dp_{1,0,1}=a_1$，然后答案强制选择 $n$ 也就是 $dp_{n,k,1}$，转移正常转。这样做两遍 DP 分别维护是否相连即可。

你发现 $k\le 50,n\le 10^5$，所以暴力转移直接就过了。所以这是紫？

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=1e5+5;
int n,k,ans,a[N],dp[N][55][2];
int main(){
	cin>>n>>k;
	for(int i=1;i<=n;i++)cin>>a[i];
	memset(dp,-0x3f,sizeof(dp));
	dp[0][0][0]=0;
	for(int i=1;i<=n;i++){
		for(int j=0;j<=k;j++){
			if(j>=1)dp[i][j][1]=max(dp[i-1][j-1][1],dp[i-1][j-1][0])+a[i];
			dp[i][j][1]=max(dp[i][j][1],dp[i-1][j][1]+a[i]);
			dp[i][j][0]=max(dp[i-1][j][0],dp[i-1][j][1]);
		}
	}
	ans=max(dp[n][k][0],dp[n][k][1]);
	memset(dp,-0x3f,sizeof(dp));
	dp[1][0][1]=a[1];
	for(int i=2;i<=n;i++){
		for(int j=0;j<=k;j++){
			if(j>=1)dp[i][j][1]=max(dp[i-1][j-1][1],dp[i-1][j-1][0])+a[i];
			dp[i][j][1]=max(dp[i][j][1],dp[i-1][j][1]+a[i]);
			dp[i][j][0]=max(dp[i-1][j][0],dp[i-1][j][1]);
		}
	}
	ans=max(ans,dp[n][k][1]);
	cout<<ans;
	return 0;
}
```
