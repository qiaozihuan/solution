设 $dp_{i,j,k}$ 表示现在高度为 $i$，有 $j$ 个未使用的连接设施，向将 $k$ 个点的高度增加到 $i+1$ 的最小值。

显然，对于未使用的连接设施，肯定能使用就使用，且每使用一个连接设施，自己都会创造一个连接设施，所以 $j$ 是不变的。

想要增加连接设施的数量，增加一个的代价是 $\min\limits_{h_j\le i}c_j$，因为肯定优先连接 $c_j$ 小的节点。

```cpp
#include <bits/stdc++.h>
#define int long long 
using namespace std;
const int N=305,inf=1e18;
int n,m,h[N],c[N],p[N],dp[N][N][N],ans=inf;
map<int,int>cnt;
signed main(){
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	cin >>n>>m;
	for(int i=1;i<=n;i++)cin >>h[i]>>c[i],p[i]=h[i],cnt[h[i]]++;
	sort(p+1,p+1+n);
	for(int i=2;i<=n;i++)p[i]=max(p[i],p[i-1]+1);
	memset(dp,0x3f,sizeof(dp));
	dp[0][1][0]=0;
	for(int i=1;i<=n;i++){
		for(int j=0;j<=n;j++)for(int k=0;k<=n;k++){
			int now=max(0ll,cnt[p[i]]+k-j);
			if((__int128)(p[i]-p[i-1])*k*m+dp[i-1][j][k]>inf)continue;
			dp[i][j][now]=min(dp[i][j][now],dp[i-1][j][k]+(p[i]-p[i-1])*k*m);
		}
		int now=inf;
		for(int j=1;j<=n;j++)if(h[j]<=p[i])now=min(now,c[j]);
		for(int j=1;j<=n;j++)for(int k=0;k<=n;k++){
			dp[i][j][k]=min(dp[i][j][k],dp[i][j-1][k]+now);
		}
	}
	for(int i=0;i<=n;i++)ans=min(ans,dp[n][i][0]);
	cout <<ans;
	return 0;
}

```
