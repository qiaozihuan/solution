硬控我 2 小时。

起初以为是博弈论，完全不会。

发现由于只能带走一件物品，所以凡人的策略其实是确定的，将数组按照 $v_{i}$ 升序排序后一个一个选择买还是不买。

证明：我们考虑带走的物品具有的性质，即它一定是你带走的序列的收益最大值，因为如果选择的序列确定，那么代价也就确定了，自然是收益越大越好。

所以我们只需要考虑恶魔的策略，可以 dp。

设 $dp_{i,j}$ 代表前 $i$ 个，恶魔用了 $j$ 次魔法的最大收益，注意，此时为从小到大排序。

于是有如下转移：$dp_{i,j}=\max(dp_{i-1,j},min(dp_{i-1,j-1}-c_{i},?))$。

打了问号的地方代表我不知道怎么转移（大雾）

我们先解释这个方程，如果不买当前物品就是 $dp_{i-1,j}$，如果选了，则恶魔在两个策略中选一个最优的使用。

但是，会发现一个很严重的问题，就是我们根本不知道，如果恶魔不把宝物变成灰我们的收益是多少，因为此时我们并不知道前面我们花了多少代价。

所以倒着转移，因为后面的花的代价对前面根本没有影响。

转移就是：$dp_{i,j}=\max(dp_{i-1,j},min(dp_{i-1,j-1}-c_{i},v_{i}-c_{i}))$。

后面那一项就是我们把当前物品带走的收益。

代码如下：

```cpp
#include<bits/stdc++.h>
#define int long long 
using namespace std;
int n,k,t,dp[150005][15];
struct node{
	int v,c;
}a[150005];
bool cmp(node a,node b)
{
	return a.v<b.v;
}
signed main()
{
	cin>>t;
	while(t--)
	{
		cin>>n>>k;
		for(int i=1;i<=n;i++) cin>>a[i].v>>a[i].c;
		sort(a+1,a+n+1,cmp);
		memset(dp,0,sizeof dp);
		for(int i=n;i>=1;i--) dp[i][0]=max(dp[i+1][0],a[i].v-a[i].c);
		for(int i=n;i>=1;i--)
		{
			for(int j=1;j<=k;j++)
			{
				dp[i][j]=max(dp[i+1][j],min(dp[i+1][j-1]-a[i].c,a[i].v-a[i].c));
			}
		}
		cout<<dp[1][k]<<"\n";
	}
	return 0;
}
