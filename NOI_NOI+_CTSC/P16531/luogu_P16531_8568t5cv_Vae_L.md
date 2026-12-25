观察性质，很难不发现先手和后手之间的差距并不会很大，因为若超过某个值先手可以依次取掉后面的四个数让后手无路可走然后拿掉后面的全部权值，手玩一下发现距离至多为 $5$。

那这不得了，直接 $dp_{i,j,k}$ 代表先手的位置，先手后手的距离和先手后手之间的部分被取的状态，转移记搜即可。

注意对两者距离的正负性进行分讨。

转移本质 sg 函数，你直接考虑下一步是谁把他当做先手往下搜即可。

```cpp
#include<bits/stdc++.h>
#define int long long
#define lowbit(x) (x&(-x))
using namespace std;
int t,n,a[100005],dp[100005][13][(1<<5)+5],sum[100005];
int solve(int st,int pos,int dis)
{
	int ans=0;
	for(int i=0;i<dis-1;i++)
	{
		if((st>>i)&1) continue;
		ans+=a[i-dis+pos+1];
	}
	return ans;
}
int dfs(int pos,int dis,int st)
{
	if(dis<-5)
	{
		int ans=-(sum[n]-sum[pos-dis]);
		for(int i=1;i<=4;i++)
		{
			if((st>>(i-1))&1) continue;
			ans=max(ans,a[pos+i]-dfs(pos-dis,-dis-i,st>>i));
		}
		return ans;
	}
	if(dis>5) return sum[n]-sum[pos]-solve(st,pos,dis);
	if(dp[pos][dis+5][st]!=-1) return dp[pos][dis+5][st];
	if(dis>0)
	{
		int ans=-solve(st,pos,dis);
		for(int i=1;i<=4&&pos+i<=n;i++) ans=max(ans,a[pos+i]-dfs(pos-dis,-dis-i,st|(1<<(dis-1))));
		dp[pos][dis+5][st]=ans;
		return ans;
	}
	else
	{
		int ans=-(sum[n]-sum[pos-dis]);
		for(int i=1;i<=4&&pos+i<=n;i++)
		{
			if(((st>>(i-1))&1)==0&&i!=-dis) ans=max(ans,a[pos+i]-dfs(pos-dis,-dis-i,st>>i));
		}		
		dp[pos][dis+5][st]=ans;	
		return ans;
	}	
}
signed main()
{
	ios::sync_with_stdio(false);
	cin.tie(nullptr);
	cin>>t;
	while(t--)
	{
		cin>>n;
		for(int i=3;i<=n;i++) cin>>a[i],sum[i]=sum[i-1]+a[i];
		for(int i=0;i<=n;i++)
		{
			for(int j=0;j<=10;j++)
			{
				for(int k=0;k<=(1<<5);k++) dp[i][j][k]=-1;
			}
		}
		cout<<dfs(1,-1,0)<<"\n";
	}
	return 0;
}
