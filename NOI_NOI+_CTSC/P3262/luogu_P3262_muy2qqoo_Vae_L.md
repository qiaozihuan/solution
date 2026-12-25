难以理解为什么是紫。

dp 状态是容易想到的，$dp_{i,j}$ 代表以 $i$ 为根的子树中，有 $j$ 个可怜的平民参加了战争。

但由于该题很特殊，是由儿子向父亲贡献价值，所以你会发现这不好转移。

但数据范围实在是太有提示性了。

考虑直接状压，从根节点一路暴搜到叶子结点，之后叶子结点的状态与答案就可以确定了。

之后向上做树形 dp 就可以了。

代码如下:（有些丑）
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
int dp[2000][2000],w[2000][50],f[2000][50];
int n,m;
void dfs(int p,int dep,int state)
{
	int dep1=n-dep;
	for(int i=0;i<=(1ll<<dep1);i++) dp[p][i]=0;
	if(dep==n)
	{
		for(int i=0;i<n-1;i++)
		{
			if(state>>i&1) dp[p][1]+=w[p][i+1];
			else dp[p][0]+=f[p][i+1];
		}
		return ;
	}
	dfs(p*2,dep+1,state<<1ll);
	dfs(p*2+1,dep+1,state<<1ll);
	dep1=n-dep;
	for(int i=0;i<=min(m,(1ll<<(dep1-1)));i++)
	{
		for(int j=0;j<=min(m,(1ll<<(dep1-1)));j++)
		{
			dp[p][i+j]=max(dp[p][i+j],dp[p*2][i]+dp[p*2+1][j]);
		}
	}
	dfs(p*2,dep+1,state<<1ll|1ll);
	dfs(p*2+1,dep+1,state<<1ll|1ll);
	dep1=n-dep;
	for(int i=0;i<=min(m,(1ll<<(dep1-1)));i++)
	{
		for(int j=0;j<=min(m,(1ll<<(dep1-1)));j++)
		{
			dp[p][i+j]=max(dp[p][i+j],dp[p*2][i]+dp[p*2+1][j]);
		}
	}
}
signed main() 
{
	cin>>n>>m;
	for(int i=(1ll<<(n-1));i<(1ll<<n);i++)
	{
		for(int j=1;j<n;j++) 
		{
			cin>>w[i][j];
		}
	}
	for(int i=(1ll<<(n-1));i<(1ll<<n);i++)
	{
		for(int j=1;j<n;j++) 
		{
			cin>>f[i][j];
		}
	}
	dfs(1,1,0);
	int ans=0;
	for(int i=0;i<=m;i++) ans=max(ans,dp[1][i]);
	cout<<ans;
    return 0;
}
