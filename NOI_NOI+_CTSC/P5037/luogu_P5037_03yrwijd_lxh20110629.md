**题目简介**
---
有一个有 $n$ 个点的无向图，把互质的两个点连边，注意 $1$ 不能与其他的点连边，然后从 $x$ 到 $y$ 做最短路，求出耗费体力最小为多少。

**思路**
---
建边可以使用暴力建边，这个是完全可以的，但你要是直接跑 dijkstra 的话，可以荣幸的通知你可以获得一半的分数

那应该怎么办呢？很简单由于 dijkstra 的特征可以得知每次都是向最小值移动，所以我们可以由此得知当我们第一次松弛到点 $y$ 的时候的值就一定是答案了。

然后还有最后一点就是怎么加上体力值，也很简单直接在每次压入优先队列的时候加上这个体力值就可以了。

还有一个重要的事情就是 $n$ 一开始就给出了不要像我一样因为这个改了一下午。

代码如下 ：
```cpp
#include <bits/stdc++.h>
using namespace std;
int T,n,qw[100000],s,t,vis[100000],dis[100000];
vector<int> g[5010];
void dijstra()
	{
		priority_queue<pair<int,int>,vector<pair<int,int>>,greater<pair<int,int>>> q;
		q.push({qw[s],s});
		dis[s]=0;
		while(q.size()!=0)
			{
				int u=q.top().second;
				int val=q.top().first;
				q.pop();
				if(vis[u]!=0)continue;
				vis[u]=1;
				for(int i=0;i<g[u].size();i++)
					{
						int v=g[u][i];
						dis[v]=val;
						if(v==t)
							{
								printf("%d\n",dis[v]);
								return ;
							}
						q.push({qw[v]+dis[v],v});
					}
			}
		return ;
	}
int main()
{
	scanf("%d%d",&T,&n);
	for(int i=2;i<=n;i++)
		for(int j=i;j<=n;j++)
			if(__gcd(i,j)==1)g[i].push_back(j),g[j].push_back(i);
	while(T--)
		{
			scanf("%d%d",&s,&t);
			for(int i=1;i<=n;i++)scanf("%d",&qw[i]),vis[i]=0,dis[i]=INT_MAX;
			dijstra();
		}
	return 0;
}
```
