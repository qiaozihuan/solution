# 前置知识
需掌握 floyd 算法，0/1 分数规划，以及 SPFA 判正（负）环等知识。

可以先去尝试[P3199最小圈](https://www.luogu.com.cn/problem/P3199)，[P3385负环](https://www.luogu.com.cn/problem/P3385)等题。

# 解法
~~调了好几个小时才调出来~~，写完后发现和 @[hegm](https://www.luogu.com.cn/user/331947) 的思路比较相似。

根据题目中盈利效率的定义，我们可以知道，本题即要求我们找到某个环上的所有点的点集 $V$，使得 $\sum \frac{w(V_{i},V_{i+1})}{dis(V_{i},V_{i+1})}$ 最大。

其中 $w(i,j)$ 从 $i$ 点购买一件商品，并在 $j$ 点卖掉此商品所能获取的最大利润，$dis(i,j)$ 指从点 $i$ 到点 $j$ 的最短距离，因为只有这样才能使上述分数的值最大。

$w(i,j)$ 容易求解，直接三重循环枚举即可；$dis(i,j)$ 直接用 floyd 求全源点最短路即可。

接下来就和最小圈那一题的思路类似，进行二分答案，通过二分出的值构建一个完全图，如果图中存在正环，则答案可以更大，反之更小。边权求法如下：

$$\begin{aligned} dist(i,j)=w(i,j)-mid\times dis(i,j) \end{aligned}$$

具体细节见代码：
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
int n,m,k,b[105][1005],s[105][1005],w[105][105],dis[105][105],flag[105],dist[105],cnt[105],G[105][105];

int SPFA(int mid)
{
	memset(flag,0,sizeof(flag));
	memset(cnt,0,sizeof(cnt));
	memset(dist,-0x3f,sizeof(dist));
	queue<int> Q;
	Q.push(1);flag[1]=1;dist[1]=0;
	for(int i=1;i<=n;i++)
	{
		for(int j=1;j<=n;j++)
		{
			G[i][j]=w[i][j]-mid*dis[i][j];
		}
	}
	while(!Q.empty())
	{
		int x=Q.front();
		Q.pop();
		flag[x]=0;
		if(cnt[x]>=n) return 1;
		for(int i=1;i<=n;i++)
		{
			if(dist[i]<=dist[x]+G[x][i])
			{
				dist[i]=dist[x]+G[x][i];
				cnt[i]=cnt[x]+1;
				if(flag[i]==0)
				{
					Q.push(i);
					flag[i]=1;
				}
			}
		}
	}
	return 0;
}//SPFA判正环

signed main()
{
	scanf("%lld%lld%lld",&n,&m,&k);
	for(int i=1;i<=n;i++)
	{
		for(int j=1;j<=k;j++)
		{
			scanf("%lld%lld",&b[i][j],&s[i][j]);
		}
	}
	for(int i=1;i<=n;i++)
	{
		for(int j=1;j<=n;j++)
		{
			dis[i][j]=1e9;
			for(int t=1;t<=k;t++)
			{
				if(b[i][t]==-1||s[j][t]==-1) continue;
				w[i][j]=max(s[j][t]-b[i][t],w[i][j]);
			}
		}
	}
	for(int i=1;i<=m;i++)
	{
		int u,v,val;
		scanf("%lld%lld%lld",&u,&v,&val);
		dis[u][v]=min(val,dis[u][v]);//防止重边
	}
	for(int p=1;p<=n;p++)
	{
		for(int i=1;i<=n;i++)
		{
			for(int j=1;j<=n;j++)
			{
				dis[i][j]=min(dis[i][j],dis[i][p]+dis[p][j]);//floyd求最短路
			}
		}
	}
	int l=0,r=1e9;
	while(l<r)
	{
		int mid=(l+r+1)/2;//注意是选择左偏还是右偏
		if(SPFA(mid)) l=mid;
		else r=mid-1;
	}
	printf("%lld",l);
	return 0;
}
```
