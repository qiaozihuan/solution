考虑先将 $1$ 到 $n$ 的系列按照 BFS 序大小划分成若干连续段，段数设为 $k$，则需要满足两个条件：  
1. 对于任意 $1\le i\le k-2$，不存在一条边的端点分别在第 $i$ 段和第 $i+2$ 段中，如果存在的话，那么这个划分的方案一定不合法。
2. 对于任意 $2\le i\le k$，第 $i$ 段的点都与第 $i-1$ 段的人有连边，如果没有则需要花费代价新修道路。  

考虑设 $dp_{i,j}$ 为将 $i$ 到 $j$ 划分为一段的答案。则 $dp_{j,k}$ 可以由 $dp_{i,j}$ 转移而来。

但是这样的时间复杂度很大，考虑一维的状态。$dp_i$ 表示将 $1$ 到 $i$ 划分成若干段的答案。受上面状态转移的启发，$dp_j$ 可以由 $dp_i$ 转移而来，即将 $i+1$ 到 $j$ 划分成一段。

关键是要满足以上的两个条件。由第一个条件可以得到不存在一条边跨过 $(i+1,j)$ 这个区间。设 $1$ 到 $i$ 中通过一条边能到达的点的最大编号，则有 $j\ge \max(mx_i,i+1)$。

设 $p=\max(mx_i,i+1)$。则有 $dp_p=\min(dp_p,dp_i+n-cnt)$，其中 $cnt$ 表示 $1$ 到 $i$ 中通过至多一条边能到达的点的数量。

对于 $p<j\le n$，则有 $dp_j=\max(dp_j,dp_{j-1}+1)$。显然不能枚举每一个 $j$，可以看出合法的 $j$ 是一段后缀。所以可以直接将前面的转移变成 $dp_i=\max(dp_i,dp_{i-1}+1)$。

初始化将 $dp_1$ 设为 $0$，其余均设为无穷大。转移时注意一下 $i=1$ 时的情况即可。

```cpp
#include<bits/stdc++.h>
using namespace std;
long long n,m,mx[200010],dp[200010],vis[200010],cnt;
vector<long long>g[200010];
int main(){
	scanf("%lld%lld",&n,&m);
	for(int i=1;i<=m;i++){
		long long u,v;
		scanf("%lld%lld",&u,&v);
		mx[u]=max(mx[u],v);
		mx[v]=max(mx[v],u);
		g[min(u,v)].push_back(max(u,v));
	}
	for(int i=2;i<=n;i++)mx[i]=max(mx[i-1],mx[i]);
	memset(dp,0x3f3f3f3f,sizeof(dp));
	dp[1]=0;
	for(int i=1;i<=n;i++){
		if(i>2)dp[i]=min(dp[i],dp[i-1]+1);
		if(vis[i]==0)cnt++,vis[i]=1;
		for(int j=0;j<g[i].size();j++){
			long long v=g[i][j];
			if(vis[v]==0)cnt++,vis[v]=1;
		}
		long long p=max(mx[i],(long long)i+1);
		dp[p]=min(dp[p],dp[i]+p-cnt);
	}
	printf("%lld",dp[n]);
	return 0;
} 
```
