牛逼题。

发现由于答案点不确定，所以只要答案点所在区间长度相同的状态都是一样的，这样就丢掉了下标影响。

设 $dp_{i}$ 代表当答案点在区间长度为 $i$ 的区间内，找到答案的最小代价。

我们转移考虑枚举最后一步选取的区间长度为 $j$，这样就将原问题分为了两个子问题，则易得转移如下。

$$dp_{i}=\min(\max(dp_{j},dp_{i-j})+dis_{j})$$

其中 $dis_{j}$ 代表我们走一步长度为 $j$ 的区间所需要的最小代价。

这个东西是好算的，当区间长度确定时，无论左端点和右端点是什么，$dis_{j}$ 都是确定的，所以可以直接跑从 $0$ 开始的单源最短路，就可以求出来了。

注意因为下标可能出现负数，具体实现里，我们将下标整体位移 1e4。

代码如下：

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
int c,t,dis[50000],n,m,a[50000],b[50000],dp[50000];
bool vis[50000];
priority_queue<pair<int,int>,vector<pair<int,int>>,greater<pair<int,int>>>q;
void dijkstra(int s)
{
	memset(dis,0x3f,sizeof dis);
	memset(vis,0,sizeof vis);
	dis[s]=0;
	q.push({0,s});
	while(!q.empty())
	{
		auto now=q.top();
		q.pop();
		if(vis[now.second]) continue;
		vis[now.second]=1;
		for(int i=1;i<=m;i++)
		{
			if(now.second+a[i]<=20000&&dis[now.second+a[i]]>dis[now.second]+b[i]) dis[now.second+a[i]]=dis[now.second]+b[i],q.push({dis[now.second+a[i]],now.second+a[i]});
			if(now.second-a[i]>=0&&dis[now.second-a[i]]>dis[now.second]+b[i]) dis[now.second-a[i]]=dis[now.second]+b[i],q.push({dis[now.second-a[i]],now.second-a[i]});
		}
	}
}
signed main()
{
    cin>>c>>t;
    while(t--)
    {
		cin>>n>>m;
		int ma=0;
		for(int i=1;i<=m;i++) cin>>a[i],ma=max(ma,a[i]);
		for(int i=1;i<=m;i++) cin>>b[i];
		dijkstra(10000);
		memset(dp,0x3f,sizeof dp);
		dp[0]=dp[1]=0;
		for(int i=2;i<=n;i++)
		{
			for(int j=1;j<=min(ma,i-1);j++) dp[i]=min(dp[i],max(dp[j],dp[i-j])+dis[j+10000]);
		}
		if(dp[n]>=0x3f3f3f3f3f3f3f3f) cout<<-1<<"\n";
		else cout<<dp[n]<<"\n";
	}
    return 0;
}
