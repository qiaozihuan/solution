## 题意

给一个地图，起点和终点，有的位置有障碍，每次朝一个方向走直到遇到障碍，移动起点变成障碍，求最短路。

## 思路

第一眼先考虑广搜，但不好处理“移动后起点变成障碍”。

看到求最小移动次数，考虑建边跑最短路。

容易想到每个点向朝上下左右移动后到达的位置连一条长度为 $1$ 的边，直接暴力连边会超时，我们可以用四个数组分别记录每个点上下左右第一个障碍的位置，用递推即可优化。

这段代码如下：

```cpp
for (int i=1;i<=n;i++)
		lf[id(i,1)]=id(i,1),rt[id(i,m)]=id(i,m);
	for (int j=1;j<=m;j++)
		up[id(1,j)]=id(1,j),dw[id(n,j)]=id(n,j);
	for (int i=2;i<n;i++)
		for (int j=2;j<m;j++)
		{
			up[id(i,j)]=(mp[i][j]=='#'?id(i,j):up[id(i-1,j)]);
			lf[id(i,j)]=(mp[i][j]=='#'?id(i,j):lf[id(i,j-1)]);
		}
	for (int i=n-1;i>=2;i--)
		for (int j=m-1;j>=2;j--)
		{
			dw[id(i,j)]=(mp[i][j]=='#'?id(i,j):dw[id(i+1,j)]);
			rt[id(i,j)]=(mp[i][j]=='#'?id(i,j):rt[id(i,j+1)]);
		}
```
到这里并没有结束，我们想想“移动后起点变成障碍”这个条件怎么用。

我们从一个点移动到另一个点，再移动回来，此时会停在与该点相邻的点。

所以每个点再向相邻点连一条长度为 $2$ 的边即可。

因为题目说最外层都是障碍，所以省去了一些边界情况的特判。

## 代码

```cpp
#include<bits/stdc++.h>
using namespace std;
int n,m,sx,sy,tx,ty,dis[1000005],vis[1000005],up[1000005],dw[1000005],lf[1000005],rt[1000005];
char mp[1005][1005];
vector<int> g[1000005],w[1000005];
struct node
{
	int pos,dis;
};
bool operator<(node x,node y)
{
	return x.dis>y.dis;
}
priority_queue<node> q;
int id(int x,int y)
{
	return (x-1)*m+y;
}
void dij()
{
	memset(dis,0x3f,sizeof(dis));
	dis[id(sx,sy)]=0;
	q.push({id(sx,sy),0});
	while(!q.empty())
	{
		int x=q.top().pos;
		q.pop();
		if(vis[x])
			continue;
		vis[x]=1;
		for (int i=0;i<g[x].size();i++)
			if(dis[g[x][i]]>dis[x]+w[x][i])
			{
				dis[g[x][i]]=dis[x]+w[x][i];
				if(!vis[g[x][i]])
					q.push({g[x][i],dis[g[x][i]]});
			}
	}
}
int main()
{
	cin>>n>>m;
	for (int i=1;i<=n;i++)
		for (int j=1;j<=m;j++)
			cin>>mp[i][j];
	cin>>sx>>sy>>tx>>ty;
	for (int i=1;i<=n;i++)
		lf[id(i,1)]=id(i,1),rt[id(i,m)]=id(i,m);
	for (int j=1;j<=m;j++)
		up[id(1,j)]=id(1,j),dw[id(n,j)]=id(n,j);
	for (int i=2;i<n;i++)
		for (int j=2;j<m;j++)
		{
			up[id(i,j)]=(mp[i][j]=='#'?id(i,j):up[id(i-1,j)]);
			lf[id(i,j)]=(mp[i][j]=='#'?id(i,j):lf[id(i,j-1)]);
		}
	for (int i=n-1;i>=2;i--)
		for (int j=m-1;j>=2;j--)
		{
			dw[id(i,j)]=(mp[i][j]=='#'?id(i,j):dw[id(i+1,j)]);
			rt[id(i,j)]=(mp[i][j]=='#'?id(i,j):rt[id(i,j+1)]);
		}
	for (int i=2;i<n;i++)
		for (int j=2;j<m;j++)
			if(mp[i][j]=='.')
			{
				g[id(i,j)].push_back(up[id(i,j)]+m);
				w[id(i,j)].push_back(1);
				g[id(i,j)].push_back(dw[id(i,j)]-m);
				w[id(i,j)].push_back(1);
				g[id(i,j)].push_back(lf[id(i,j)]+1);
				w[id(i,j)].push_back(1);
				g[id(i,j)].push_back(rt[id(i,j)]-1);
				w[id(i,j)].push_back(1);
				if(mp[i-1][j]=='.')
					g[id(i,j)].push_back(id(i-1,j)),w[id(i,j)].push_back(2);
				if(mp[i+1][j]=='.')
					g[id(i,j)].push_back(id(i+1,j)),w[id(i,j)].push_back(2);
				if(mp[i][j-1]=='.')
					g[id(i,j)].push_back(id(i,j-1)),w[id(i,j)].push_back(2);
				if(mp[i][j+1]=='.')
					g[id(i,j)].push_back(id(i,j+1)),w[id(i,j)].push_back(2);
			}
	dij();
	if(dis[id(tx,ty)]>1e9)
		cout<<-1<<endl;
	else
		cout<<dis[id(tx,ty)]<<endl;
	return 0;
}
```
点个赞再走吧。
