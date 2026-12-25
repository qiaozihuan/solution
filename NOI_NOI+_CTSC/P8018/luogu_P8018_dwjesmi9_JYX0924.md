建议添加 SPJ。

首先，每个点上的箭头都是固定的，那么这幅图就会构成一棵以第 $m$ 列为根的树，以及若干个环。有用的点只有树上的点。考虑将所有叶子节点按照 dfs 序重新编号，那么每个树上的点能够覆盖的就是一段连续的区间。令 $dp_{i,j}$ 表示考虑完前 $i$ 个叶子，用恰好 $j$ 个点是否可以完全覆盖。

考虑将所有点按照可以覆盖的区间右端点从小到大排序，这样就保证了 $dp_{i,j}$ 的更新顺序是从小到大的。输出方案时，如果用的点数量小于 $k$ 时，可以使用那些没用的节点使总结点数等于 $k$。

下面是我的代码，可以 AC 原题的数据，但是现在这道题没有 SPJ。再次建议添加 SPJ。

```cpp
#include<bits/stdc++.h>
#define ll long long 
#define maxn 1000005 
using namespace std;
struct node {ll l,r,id;} a[maxn];
ll n,m,k,dp[maxn][55],tot,vis[maxn],num,pre[maxn][55];
char s[maxn];
vector<ll> edge[maxn];
//dp[i][j]考虑完前i个点,用j个是否可以全覆盖(由k转移而来) 
void dfs(ll now)
{
	if(now%m==1) tot++,a[now].id=now,a[now].l=a[now].r=tot;
	for(auto to:edge[now])
	{
		dfs(to);
		a[now].l=min(a[now].l,a[to].l);
		a[now].r=max(a[now].r,a[to].r);
	}
}
ll cal(ll i,ll j) {return (i-1)*m+j;}
bool cmp(node x,node y) {return x.r<y.r;}
int main()
{
	ios::sync_with_stdio(false); cin.tie(0);
	cin>>n>>m>>k;
	for(int i=1;i<=n;i++) for(int j=1;j<=m;j++)
	{
		cin>>s[cal(i,j)]; if(j==m) continue;
		if(s[cal(i,j)]=='U') edge[cal(i-1,j)].push_back(cal(i,j));
		else if(s[cal(i,j)]=='D') edge[cal(i+1,j)].push_back(cal(i,j));
		else if(s[cal(i,j)]=='L') edge[cal(i,j-1)].push_back(cal(i,j));
		else edge[cal(i,j+1)].push_back(cal(i,j));
	}
	for(int i=1;i<=n*m;i++) a[i].l=1e18,a[i].id=i;
	for(int i=m;i<=n*m;i+=m) for(auto to:edge[i]) dfs(to);
	num=0; for(int i=1;i<=n*m;i++) if(a[i].l==1e18&&a[i].id%m) vis[i]=1,num++;
	sort(a+1,a+n*m+1,cmp); dp[0][0]=1;
	for(int i=1;i<=n*m;i++)
	{
		if(a[i].l==1e18) continue;
		for(int j=1;j<=k;j++)
		{
			dp[a[i].r][j]|=dp[a[i].l-1][j-1];
			if(dp[a[i].l-1][j-1]) pre[a[i].r][j]=i;
		}
	}
	for(int i=k;i>=1;i--)
	{
		if(dp[tot][i]&&i+num>=k)
		{
			ll x=tot,y=i;
			while(x)
			{
				ll tt=pre[x][y]; cout<<(a[tt].id-1)/m+1<<" "<<(a[tt].id-1)%m+1<<"\n";
				x=a[tt].l-1; y--;
			}
			x=k-i;
			for(int j=1;j<=n*m&&x;j++)
			{
				if(!vis[j]) continue;
				cout<<(j-1)/m+1<<" "<<(j-1)%m+1<<"\n"; x--;
			}
			return 0;
		}
	}
	cout<<-1;
	return 0;
}
```
