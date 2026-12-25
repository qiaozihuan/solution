十分有意思的一道题。

首先，我们考虑进行 dp 计数。不难想到一个粗暴的状态设置：令 $dp_{i,j,k}$ 表示从 $(1,1)$ 走到 $(i,j)$，且走过的路径乘积为 $k$ 的方案数。设 $r,s$ 同阶，则状态数和转移数为 $O(r^2n)$ 的，不能通过。

但是，我们关注到乘积的性质——其实能取到的乘积数量并不多。我们关注到 $\lceil\frac{n}{i} \rceil$ 的取值最多只有 $O(\sqrt{n})$ 种取值的性质，所以我们可以改进状态：$dp_{i,j,k}$ 表示 $(1,1)$ 到 $(i,j)$ 的乘积再乘上 $k$ 才能 $\ge n$ 的方案数。

那么到这里做法已经一目了然了。显然 $k$ 只有 $\sqrt {n}$ 级别，每次转移可以从左边来也可以从上面来，枚举当前所在行、列和 $k$。具体实现时，可以使用整除分块，使用 $O(\sqrt{n})$ 的复杂度快速求出 $\lceil\frac{n}{i} \rceil$ 的所有可能取值，然后将其离散化作为状态。注意要使用滚动数组把第一维缩掉。然后这题就做完了，复杂度 $O(rs\sqrt{n})$，可以通过。

代码如下：

```cpp
#include<bits/stdc++.h>
#define int long long
#define endl '\n'
#define N 306
#define M 2006
#define MOD 1000000007
using namespace std;
int n,m,k,a[N][N],b[M],id[M*M],bn,dp[2][N][M];
int divide(int x,int y){return x%y?x/y+1:x/y;}
void add(int &x,int y){x+=y,x-=x>=MOD?MOD:0;}
main()
{
	scanf("%lld%lld%lld",&n,&m,&k);
	for(int l=1,r,div;l<=k;l=r+1)
		div=(k+l-1)/l,r=(div==1?k:(k-1)/(div-1)),b[++bn]=div,id[div]=bn;
	for(int i=1;i<=n;i++)
		for(int j=1;j<=m;j++)scanf("%lld",&a[i][j]);
	dp[1][1][id[divide(k,a[1][1])]]=1;
	for(int i=1,cur=1,pre=0;i<=n;i++,pre=cur,cur^=1)
	{
		if(i!=1)memset(dp[cur],0,sizeof(dp[cur]));
		for(int j=1;j<=m;j++)
			for(int h=0;h<=bn;h++)
			{
				int pos=id[divide(b[h],a[i][j])];
				add(dp[cur][j][pos],dp[cur][j-1][h]);
				add(dp[cur][j][pos],dp[pre][j][h]);
			}
	}
	printf("%lld\n",dp[n&1][m][bn]);
	return 0;
}
```
