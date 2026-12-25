假设我们做完了第一步，分析一下答案的组成。每个人都需要连一个严格小于自己的，最小值也就只能是唯一的成为 KOI 酒店。

对于每一个点，显然要连所有高度小于自己的点当中，花费最小的。直接做显然是不好做的，考虑找性质来刻画。

这里我们定义 $h$ 为初始高度，$H$ 为后来的高度。

考虑升高海拔的目的显然是连接其他点，考虑连接了 $u\to v$，那么贪心的，我们得到 $C_u < C_v,h_u < h_v$，否则不升高更优。

考虑对于一个点 $x$，建立了 $x\to u$，那么显然 $H_x > H_u >H_v$，总连接贡献为 $C_u+C_v$。那不如不升高高度，建立 $x\to v\to u$，连接贡献不变，海拔升高更优了。

所以得到性质：**一个点不能同时进行两种花费**。

接着推，考虑一个点被升高过后不能提供设施了，所以说对于某一层，如果有其他点被提过来了，保留原本这个没有动的点显然是不劣的。那么层内只有原来的会影响，贪心的保留 $C$ 最小的。

我们发现这样做下来，根据高度扫是正确的。dp 第一维记录高度 $i$，第二维 $j$ 记录还能连接多少个边（接口数量），第三维记录有多少个点被提拔上来了而且还要接着提（复杂信息）。

那么只有两个转移。

一个是 $dp_{i,j,k}+minc(i)\to dp_{i,j+1,k}$。

另一个是 $dp_{i,j,k}+k\times K\times \Delta H\to dp_{i+1,j,p}$，其中 $p=\max(0,cnt_{i+1}+k-j)$。$cnt_i$ 表示高度为 $i$ 的点的数量。时间复杂度为 $n^2H$，期望得分 $86$。

这么高的部分分，感觉离正解不算远。果然，我们离散化一下就做完了。时间复杂度 $\mathcal O(N^3)$，期望得分 100。

::::success[Code]
```c++
#include<bits/stdc++.h>
#define int long long
using namespace std;

namespace hry{
	const int N=310;
	const int INF=1e18;
	int n,cntx;
	int h[N],tmp[N],cnt[N];
	int K,minc[N],c[N];
	int dp[N<<1][N][N];
	unordered_set<int>use;
	
	void main(){
		cin>>n>>K;
		for(int i=1;i<=n;i++){
			cin>>h[i]>>c[i];
			tmp[i]=h[i];
			while(use.find(tmp[i])!=use.end())tmp[i]++;
			use.insert(tmp[i]);
		}
		sort(tmp+1,tmp+1+n);
		tmp[cntx=n+1]=tmp[n]+1;
		for(int i=1;i<=cntx;i++)minc[i]=INF;
		for(int i=1;i<=n;i++){
			h[i]=lower_bound(tmp+1,tmp+1+cntx,h[i])-tmp;
			minc[h[i]]=min(minc[h[i]],c[i]);
			cnt[h[i]]++;
		}
		memset(dp,0x3f,sizeof(dp));
		dp[1][1][cnt[1]-1]=0;
		for(int i=1;i<cntx;i++){
			for(int j=1;j<=n;j++){
				for(int k=0;k<=n;k++){
					dp[i][j][k]=min(dp[i][j][k],INF);
					dp[i][j+1][k]=min(dp[i][j+1][k],dp[i][j][k]+minc[i]);
					int l=max(0ll,cnt[i+1]+k-j);
					if((__int128)K*k*(tmp[i+1]-tmp[i])<INF){
						dp[i+1][j][l]=min(dp[i+1][j][l],dp[i][j][k]+K*k*(tmp[i+1]-tmp[i]));
					}
				}
			}
		}
		int ans=INF;
		for(int i=0;i<=n;i++)ans=min(ans,dp[cntx][i][0]);
		cout<<ans<<'\n';
	}
}

signed main(){
	freopen("snow.in","r",stdin);
	freopen("snow.out","w",stdout);
	ios::sync_with_stdio(false);
	cin.tie(0),cout.tie(0);
	hry::main();
	return 0;
}
```
::::

## 后言

这个题作为我们比赛的 T3，考场没有时间做。下来看了一下确实是好题，但是这个思维难度给我时间我也做不出来。
