# [[TOPC 2023] Introversion](https://www.luogu.com.cn/problem/P15925)

安利一下[我的博客](https://blog.csdn.net/weixin_46785057/article/details/168946676)！

## 思路

紫在哪里？容斥在哪里？直接做其实很简单的。

考虑最终的答案相同的菜一定不会相邻，如果我们把相同的菜所在的位置连一条边，那么最终的图相邻的位置一定没有连边。我们计数这样的图的数量，最后再乘上颜色的数量的阶乘即可。

题目给定了一些位置已经放好了菜品，我们考虑这样会对图有什么限制：

- 如果一个菜品的两个位置都已经被固定了，那么这两个位置之间一定要连一条边。
- 如果一个菜品只被固定了一个位置，那么这个位置可以向别的位置连边，**但是不能向已经有菜品的位置连边。**

设 $dp_{i,j,k,0/1/2}$ 表示考虑前 $i$ 个位置，其中有 $j+k$ 个位置还没有连边，这些位置要向 $i$ 后面的位置连边，这 $j+k$ 个位置中有 $j$ 个位置是空位（即这些位置初始时没有被放置菜品），有 $k$ 个位置初始时已经被固定了菜品。$0/1/2$ 表示第 $i$ 个位置是向前连边/向后连边且初始时没有被放置菜品/向后连边且初始时已经被放置了菜品。

转移很简单，分类讨论一下当前位置向哪里连边即可。

```cpp
//bj[a[i]] 表示 a[i] 出现的次数
if(a[i]&&bj[a[i]]==2) dp[i][j][k][0]=
	dp[i-1][j][k][0]+dp[i-1][j][k][1]+dp[i-1][j][k][2];
else if(a[i])
{
	dp[i][j][k][0]=
		dp[i-1][j+1][k][1]*j+
		(dp[i-1][j+1][k][0]+dp[i-1][j+1][k][2])*(j+1);
	if(k) dp[i][j][k][2]=
		dp[i-1][j][k-1][1]+dp[i-1][j][k-1][0]+dp[i-1][j][k-1][2];
}
else
{
	dp[i][j][k][0]=
		dp[i-1][j+1][k][1]*j+
		(dp[i-1][j+1][k][0]+dp[i-1][j+1][k][2])*(j+1)+
		(dp[i-1][j][k+1][0]+dp[i-1][j][k+1][1])*(k+1)+
		dp[i-1][j][k+1][2]*k;
	if(j) dp[i][j][k][1]=
		dp[i-1][j-1][k][1]+
		dp[i-1][j-1][k][0]+
		dp[i-1][j-1][k][2];
}
```

## 代码
时间复杂度 $O(Tn^3)$。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int mod=1e9+7;
int t,n,a[205],bj[205];
long long dp[205][105][105][3];
int main()
{
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin>>t;
	while(t--)
	{
		cin>>n;
		for(int i=1;i<=n*2;i++) cin>>a[i];
		for(int i=1;i<=n;i++) bj[i]=0;
		for(int i=1;i<=n*2;i++) bj[a[i]]++;
		memset(dp,0,sizeof(dp));
		dp[0][0][0][0]=1;
		for(int i=1;i<=n*2;i++)
			for(int j=0;j<=i&&j<=n;j++)
				for(int k=0;k+j<=i&&k<=n;k++)
				{
					if(a[i]&&bj[a[i]]==2) dp[i][j][k][0]=(dp[i-1][j][k][0]+dp[i-1][j][k][1]+dp[i-1][j][k][2])%mod;
					else if(a[i])
					{
						dp[i][j][k][0]=(dp[i-1][j+1][k][1]*j+(dp[i-1][j+1][k][0]+dp[i-1][j+1][k][2])*(j+1))%mod;
						if(k) dp[i][j][k][2]=(dp[i-1][j][k-1][1]+dp[i-1][j][k-1][0]+dp[i-1][j][k-1][2])%mod;
					}
					else
					{
						dp[i][j][k][0]=(dp[i-1][j+1][k][1]*j+(dp[i-1][j+1][k][0]+dp[i-1][j+1][k][2])*(j+1)+(dp[i-1][j][k+1][0]+dp[i-1][j][k+1][1])*(k+1)+dp[i-1][j][k+1][2]*k)%mod;
						if(j) dp[i][j][k][1]=(dp[i-1][j-1][k][1]+dp[i-1][j-1][k][0]+dp[i-1][j-1][k][2])%mod;
					}
				}
		int cnt=0,ans=dp[n*2][0][0][0];
		for(int i=1;i<=n;i++) if(!bj[i]) cnt++;
		for(int i=1;i<=cnt;i++) ans=ans*1ll*i%mod;
		cout<<ans<<"\n";
	}
	return 0;
}
```
