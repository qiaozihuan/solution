全局的最小值（和最大值）问题，考虑 dp。

其实最小值不一定要 dp，因为对于其来说没有“配对是极大的”的限制。

但是因为要求解最大值，最大值与最小值的 dp 是相通的，所以考虑最小值的 dp。

设 $dp_{i,j}$ 表示前 $i$ 头奶牛在匹配队列中的有 $j$ 头，但这样时间空间都会炸，发现 $j$ 对最终答案无实际影响，只有 $j$ 的奇偶性对答案有实际影响，也就是前面奶牛中是否有未匹配的奶牛。

所以设 $dp_{i,0/1}$ 表示前 $i$ 头奶牛是否有未匹配的奶牛的答案。其中，$dp_{i,i\bmod2}$ 表示没有，另一个同理。

考虑当前的奶牛，可以选择加入匹配中，当然也可以不选择。

也就是说，牛只有 $2$ 种状态。

设 $l$ 表示距离当前奶牛 $i$ 超过 $k$ 的离奶牛 $i$ 最近的奶牛的编号。这个可以用双指针 $O(n)$ 维护。

 - 如果前面匹配了偶数头奶牛，那么它们一定都能互相匹配。
   - 如果当前奶牛不选择，答案为 $dp_{l,j\oplus 1}+y_{i}$。
   - 否则，这头奶牛要与后面的奶牛进行匹配，答案为 $dp_{i-1,j}$，要求第 $i$ 头奶牛必须与第 $i+1$ 头奶牛距离小于 $k$。
 - 不然，前面一定还空余一头奶牛。
   - 如果当前奶牛选择，它与前面一头奶牛距离必须小于 $k$，答案为 $dp_{i-1,j}$。
   - 否则，只能让空余的奶牛与下一头匹配，那么第 $i-1$ 头奶牛必须与第 $i+1$ 头奶牛距离小于 $k$。此时答案为 $dp_{l,j\oplus1}+y_{i}$。

计算最大值的话要先将所有 $y_{i}$ 取相反数，最后答案统计再取一遍相反数。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int maxn=1e5+5;
const int inf=0x3f3f3f3f3f3f3f3f;
const int mod=1e9+7;
int T=1,op,n,k,ans;
int dp[maxn][2],x[maxn],y[maxn];
void solve()
{
	scanf("%lld%lld%lld",&op,&n,&k);
	for(int i=1;i<=n;i++){
		scanf("%lld%lld",&x[i],&y[i]);
		if(op==2){
			y[i]=-y[i];
		}
	}
	x[0]=-inf;
	x[n+1]=inf;
	memset(dp,0x3f,sizeof dp);
	dp[0][0]=0;
	int l=0;
	for(int i=1;i<=n;i++){
		while(x[i]-x[l+1]>k){
			l++;
		}
		int j=i&1;
		int p=j^1;
		dp[i][j]=dp[l][p]+y[i];
		if(x[i+1]-x[i-1]<=k){
			dp[i][p]=dp[l][j]+y[i];
		}
		if(x[i]-x[i-1]<=k){
			dp[i][j]=min(dp[i][j],dp[i-1][j]);
		}
		if(x[i+1]-x[i]<=k){
			dp[i][p]=min(dp[i][p],dp[i-1][p]);
		}
	}
	if(n&1){
		ans=dp[n][1];
	}
	else{
		ans=dp[n][0];
	}
	if(op==2){
		ans=-ans;
	}
	printf("%lld\n",ans);
}
signed main()
{
//	freopen("1.in","r",stdin);
//	freopen("1.out","w",stdout);
	//scanf("%lld",&T);
	while(T--){
		solve();
	}
	return 0;
}
//dyyyyds
```
