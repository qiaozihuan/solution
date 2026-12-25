## 做法
本题难点在于突破口的隐蔽性较高。

**我们考虑在原图的补图上推结论**。

我们假设现在有两点 $u,v$ 之间有连边。那么就可以将其他的点分为三类，分别是：只与 $u$ 联通、只与 $v$ 联通和与两者都联通。

那么与**只与 $u$ 联通的点集中的任意两点之间都没有连边**。因为它们都没有与 $v$ 相连，如果之间有连边。那么这条连边就会导致整个图不合法。

在补图上的表现就是，与 $v$ 相连的所有点之间都互相存在连边。那么我们将这个结论拓展一下就是，**在补图上任意的联通块都是团。那么这个图就合法**。

所以最终的结论就是。
> 合法图的补图一定是由若干个团组成。

因此问题就变成了，将一个图的补图变成若干个团的最小增删边数。原图删边就是补图加边，反之亦然。

---

观察点非常的少，考虑状压解决。我们定义。
> $dp_{msk}$ 表示，$msk$ 中的点在补图中，恰好形成若干个团的最小修改边数。

每次考虑上一次增加了那个团到达当前状态。

在一次考虑中，加入当前状态是 $msk$，它由 $lst$ 和 $A$ 组成。这次添加的是 $A$ 这个点集形成的整团。

那么代价就是由 $dp[lst]$，$A$ 内部形成团的最小增加边数（原图中就是删边），$lst$ 与 $A$ 之间的已有边数（在补图中要删去，在原图中就是将其连上）。

而 $A$ 内部形成团的方案数，就是点集 $A$ 内部在原图中的边数。而 $lst$ 与 $A$ 之间的删除边数，就是连上两者之间所有边的边数。加入 $lst$ 有 $x$ 个点，$A$ 有 $y$ 个点，那么增加边数就是 $x\cdot y$ 减去 $lst\cup A$（就是 $A$）点集在原图的边数。

::::info[喜欢看数学转移公式的小朋友看这里]
$$G_{msk}=\frac{1}{2}\times\sum_{u\in msk,v\in msk}1$$

$$\operatorname{f}(x)=\sum_k [\lfloor \frac{x}{2^k}\rfloor\ \equiv 1(\bmod 2)]$$

$$dp_{msk}=\min_{A\in msk}dp_{msk\oplus A}+G_A+\operatorname{f}(lst)\cdot \operatorname{f}(A)-[G_{msk}-(G_A+G_{msk\oplus A})]$$
::::
## 代码
::::success[AC代码]
```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
int n,m,dp[1<<16];//在补图中，恰好形成若干个团的最小修改边数
int G[1<<16];//该点集形内边数 
bool vis[25][25];
int count(int msk)
{
	int res=0;
	while(msk){
		res+=msk%2;
		msk>>=1;
	}
	return res;
}
signed main()
{
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	cin>>n>>m;
	for(int i=1;i<=m;i++)
	{
		int u,v;
		cin>>u>>v;
		vis[u][v]=vis[v][u]=1;
	}
	for(int msk=0;msk<(1<<n);msk++)
	{
		for(int cnt=msk;cnt;cnt-=(-cnt)&cnt)
		{
			int i=__builtin_ffs(cnt);
			for(int vnt=cnt-((-cnt)&cnt);vnt;vnt-=(-vnt)&vnt)
			{
				int j=__builtin_ffs(vnt);
				if(vis[i][j])G[msk]++;
			}
		}
	}
	memset(dp,0x3f,sizeof dp);
	dp[0]=0;
	for(int i=1;i<=n;i++)dp[1<<(n-1)]=0;
	for(int msk=0;msk<(1<<n);msk++)
	{
		for(int A=msk;A;A=(A-1)&msk)
		{
			int lst=msk^A;
			int c=lst,x=count(lst),y=count(A);
			dp[msk]=min(dp[msk],dp[lst]+G[A]+x*y-(G[msk]-G[lst]-G[A]));
		}
	}
	cout<<dp[(1<<n)-1];
	return 0;
}
```
::::
