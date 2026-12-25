考虑目前有 $k$ 个强连通分量的情况。显然只有 $n-k$ 个点相连并且这 $n-k$ 个点最多可以消耗 $(n-k)(n-k-1)$ 条边的情况可以容纳最多的边。

然而，对于减少强连通分量的情况，减少 $x$ 个需要额外的 $x+1$ 条边。于是考虑状态还需要加入一个 $j$ 表示在一个大的 $n-k$ 个点的强连通分量外，还有一条长度为 $j-(n-k)$ 的链。

考虑 $dp_{i,j,k}$ 表示加了 $i$ 条边，有一条长度为 $j-(n-k)$ 的链（也就是说目前有边的点为 $j$），有 $k$ 个强连通分量的方案数。

考虑转移：

* $dp_{i,j,k}\to dp_{i+1,j+1,k}$；
* $k'<k$ 时，$dp_{i,j,k}\to dp_{i+1,j,k'}$；
* $j=n$ 且目前可容纳边数不小于 $i$ 时，$dp_{i,j,k}\to dp_{i+1,j,k}$。

初始状态 $dp_{0,1,n}=1$。

直接做是 $O(n^4)$ 的。

考虑优化，注意到每次要么让 $k$ 减少，要么让 $j$ 增加，要么 $j$ 是 $n$。$k$ 至多减少 $n$ 次，而 $j$ 至多增加 $n$ 次。也就是说，在加入 $2n$ 条边后，$j\neq n$ 的 $dp_{i,j,k}$ 一定是 $0$。故对于 $i\leq 2n$ 做单次 $O(n^2)$ 的转移，$i>2n$ 做单次 $O(n)$ 的转移即可。总复杂度 $O(n^3)$。

```cpp
#include <bits/stdc++.h>
#define int long long
#define double long double
#define mid ((l+r)>>1)
#define add(i,j) ((i+j>=mod)?i+j-mod:i+j)
using namespace std;
const int mod=1e9+7;
int dp[2][405][405];
int f[2][405];
signed main(){
	int n; cin>>n;
	if(n==1){
	    return 0;
	}
	if(n==2){
	    cout<<"1 1";
	    return 0;
	}
	dp[0][1][n]=1;
	for(int i=1;i<=2*n;i++){
		memset(dp[i&1],0,sizeof(dp[i&1]));
		for(int j=1;j<=n;j++){
			for(int k=1;k<=n;k++){
				dp[i&1][j+1][k]=dp[(i&1)^1][j][k];
			}
		}
		for(int j=1;j<=n;j++){
			int suf=0;
			for(int k=n;k>=n-j+1;k--){
				dp[i&1][j][k]=add(dp[i&1][j][k],suf);
				if(j==n&&(n-k+1)*(n-k)+(j-(n-k+1))*(j-(n-k+1)-1)/2+(j-(n-k+1))*(n-k+1)>=i) dp[i&1][j][k]=add(dp[i&1][j][k],dp[(i&1)^1][j][k]);
				suf=add(suf,dp[(i&1)^1][j][k]);
			}
		}
		int tot=0;
		for(int j=1;j<=n;j++) for(int k=1;k<=n;k++) tot=add(tot,dp[i&1][j][k]);
		cout<<tot<<" ";
	}
	for(int k=1;k<=n;k++) f[0][k]=dp[0][n][k];
	for(int i=2*n+1;i<=n*(n-1);i++){
		memset(f[i&1],0,sizeof(f[i&1]));
		int suf=0;
		for(int k=n;k>=1;k--){
			f[i&1][k]=add(f[i&1][k],suf);
			if((n-k+1)*(n-k)+(n-(n-k+1))*(n-(n-k+1)-1)/2+(n-(n-k+1))*(n-k+1)>=i) f[i&1][k]=add(f[i&1][k],f[(i&1)^1][k]);
			suf=add(suf,f[(i&1)^1][k]);
		}
		int tot=0;
		for(int k=1;k<=n;k++) tot=add(tot,f[i&1][k]);
		cout<<tot<<" ";
	}
	return 0;
}
```
