## solution

考虑到每次操作是将一段区间判断存不存在关键点，我们可以观察到，每次剩下的可能存在关键点的位置是一段区间。

证明就是你每次操作判断的是一段区间，最开始的区间是 $1$ 到 $n$ 的，最开始的点就在区间最边上的 $1$，你肯定没法做到出现当前位置左右两边都存在可能的区间的情况，肯定是将一边的区间全部消掉的。

并且，做完操作后我们要么在左边挨着，要么在右边挨着，但是两种情况是一样的。

我们想着枚举这个分割点，从分出来的两部分中被迫选最大的，从每种分割点中选最小的。至于这个转移的代价，通过最短路很好就算出来了。

这样子写出来是 $O(n^3)$ 的。

考虑到区间是相同的，把状态从维护左右端点变成长度即可。是 $O(n^2)$ 的。

update: 
好像要 $O(mn)$ 啊，考虑值域只有 $1000$，你最短路，转移只跑 $2000$ 那么大就行了。证明就是当值小于 $0$ 时就加，否则就减，保证使你这个值的变化不会超过 $2000$ 的范围。
## code
```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long 
const int N=5e4+9,M=5e4+9,P=5e7+9;
const ll inf=1e18;
#define endl "\n"
int n,m,a[M],b[M];
ll f[(N+4000)*2],dp[N],len;
bool vis[N];
inline void dfs(int l)
{
	ll ans=inf;
	for(int i=max(1,l-1000);i<=l-1;i++)
	{
		ans=min(ans,max(dp[i]+f[len+(l-i)],dp[l-i]+f[len+(l-i)]));
	}
	dp[l]=ans;
}
int e[4000][4000];
bool viss[4000][4000];
signed main()
{
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	int ccc,T;
	cin>>ccc>>T;
	while(T--)
	{
		cin>>n>>m;
		for(int i=1;i<=m;i++)
			cin>>a[i];
		for(int i=1;i<=m;i++)
			cin>>b[i];
		int all=(2000+2);
		len=1001;
		for(int i=0;i<=all;i++)
			f[i]=inf,vis[i]=0;
		for(int i=0;i<=all;i++)
			for(int j=0;j<=all;j++)
				viss[i][j]=0,e[i][j]=1e9;
		f[len]=0;
		for(int i=1;i<=m;i++)
		{
			for(int j=all;j>=a[i];j--)
			{
				e[j-a[i]][j]=min(e[j-a[i]][j],b[i]);
				viss[j-a[i]][j]=1;
				//向左边
			}
			for(int j=a[i];j<=all;j++)
			{
				viss[j][j-a[i]]=1;
				e[j][j-a[i]]=min(e[j][j-a[i]],b[i]);
				//向右边
			}
		}
		for(int i=0;i<=all;i++)
		{
			int id=0;
			ll maxx=inf;
			for(int j=0;j<=all;j++)
			{
//				cout<<f[j];
				if(maxx>f[j] &&  !vis[j])
				{
					maxx=f[j];
					id=j;
				}
			}
			if(vis[id]) continue;
			vis[id]=1;
			int cntt=0;
			for(int v=0;v<=all;v++)
			{
				if(!vis[v] && viss[id][v])
				{
					f[v]=min(f[v],f[id]+e[id][v]);
				}
			}
//			cout<<cntt<<"!";
		}
//		cout<<cnt<<endl;
//		return 0;
		for(int i=2;i<=n;i++)
			dfs(i);
		ll ans=dp[n];
		if(ans>=inf)
			cout<<-1<<endl;
		else
			cout<<ans<<endl;
		for(int i=1;i<=n*2;i++)
			dp[i]=0;
	}
	return 0;
}
```
