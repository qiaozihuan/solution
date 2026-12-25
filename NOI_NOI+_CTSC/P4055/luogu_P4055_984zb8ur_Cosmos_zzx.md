## [[JSOI2009] 游戏](https://www.luogu.com.cn/problem/P4055)

考虑没有障碍的情况和固定起点的情况：

**[谁能赢呢？](https://www.luogu.com.cn/problem/P4136)**

其实这一题是一个二分图博弈问题，每个网格图都可以被二分图染色：
![](https://cdn.luogu.com.cn/upload/image_hosting/1m3731he.png)

在这个图里，对于每一个点，去掉不能走的点，与它能走到的点都连一条边。

对于点 $(x,y)$，颜色就是 $x+y$ 的奇偶。

引用[这篇题解](https://www.luogu.com.cn/article/simbqsj9)的一句话：
> 首先给出一个大家都知道的结论：在这个博弈中，如果初始在二分图的所有最大匹配上，那么先手必胜，反之后手必胜。

再引用一句：
> 首先给出一个大家都知道的结论：在这个博弈中，**如果初始在二分图的所有最大匹配上**，**那么先手必胜，反之后手必胜**。

**为什么？**

![](https://cdn.luogu.com.cn/upload/image_hosting/aou6wkis.png)

粗圆圈的点为最大匹配点，由于这个是无向图，所以对于一条匹配边，其两点都为匹配点（为什么 $4,5$ 不是 $3$ 的匹配点？因为在所有最大匹配方案中，$3$ 可以跟 $4$ 匹配，又可以跟 $5$ 匹配，$4,5$ 没有在所有方案中出现，这是综合了所有最大匹配方案的图）。

我们称加粗的点为粗点，反之为细点。

如果先手选的起点是粗点，那么后手只需要随便选择一个在**任意一个最大匹配上**与**该点匹配**的匹配点，重复此操作，后手必赢。

反之，如果先手选的起点是细点，**则先手必胜**。

所以，题目的意思就变成了求**所有的细点**，如果这个图是个完美匹配，先手就**输了**。

那我们该怎么做？每次以每一个点为起点做一次匈牙利吗？显然不行。

我们可以发现，如果 $x$ 已经被证实是细点，那么 $x$ 的匹配点 $y$ 的另一些匹配点都为细点，做一遍 ```dfs```即可。

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=1e6+115;
int n,m,path[N],use[N],tim;
char aa[101][101];
int dx[4]={0,0,-1,1};
int dy[4]={-1,1,0,0};
vector<int> adj[N];
bool dfs(int x)
{
	for(auto i:adj[x])
	{
		if(use[i]!=tim)
		{
			use[i]=tim;
			if(!path[i] || dfs(path[i]))
			{
				path[i]=x;
				path[x]=i;
				return 1;
			}
		}
	}
	return 0;
}
bool flag[N];
int st[N],top;
void dfs2(int u)
{
	use[u]=tim;
	for(auto i:adj[u])
	{
		if(path[i]==0 || path[i]==u || use[path[i]]==tim)continue;
		st[++top]=path[i];
		dfs2(path[i]);
	}
}
signed main()
{
	cin>>n>>m;
	for(int i=1;i<=n;i++)
		for(int j=1;j<=m;j++)
			cin>>aa[i][j];
	int sum=0;
	for(int i=1;i<=n;i++)
	{
		for(int j=1;j<=m;j++)
		{
			if(aa[i][j]=='#')continue;
			sum++;
			if((i+j) & 1)continue;
			for(int k=0;k<4;k++)
			{
				int tx=i+dx[k];
				int ty=j+dy[k];
				if(tx>=1 && tx<=n && ty>=1 && ty<=m && aa[tx][ty]=='.')
				{
				adj[(i-1)*m+j].push_back((tx-1)*m+ty);
				adj[(tx-1)*m+ty].push_back((i-1)*m+j);
				}
			}
		}
	}
	int ans=0;
	for(int i=1;i<=n;i++)
	{
		for(int j=1;j<=m;j++)
		{
			if((i+j) & 1)continue;
			tim++;
			if(dfs((i-1)*m+j))
			{
				ans++;
			}
		}
	}
	if(ans==sum/2 && sum%2==0)cout<<"LOSE\n";
	else
	{
		tim++;
		cout<<"WIN\n";
		for(int i=1;i<=n;i++)
		{
			for(int j=1;j<=m;j++)
			{
				int ttt=(i-1)*m+j;
				if(path[ttt])flag[ttt]=1;
			}
		}
		for(int i=1;i<=n;i++)
		{
			for(int j=1;j<=m;j++)
			{
				int ttt=(i-1)*m+j;
				if(flag[ttt] || aa[i][j]=='#')continue;
				st[++top]=ttt;
				dfs2(ttt);
			}
		}
		sort(st+1,st+1+top);
		for(int i=1;i<=top;i++)
		{
			int tx=st[i]/m+1,ty=st[i]%m;
			if(ty==0)tx--,ty=m;
			cout<<tx<<' '<<ty<<endl;
		}
	}
	return 0;
}
```
