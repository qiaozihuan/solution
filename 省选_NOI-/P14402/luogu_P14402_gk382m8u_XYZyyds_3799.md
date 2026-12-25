> 图论建模好闪，拜谢图论建模。

（注：以下复杂度均视为 $n,m$ 同阶）

## 题意

在一个 $R \times C$ 的网格中，每次朝一个方向滑到冰块停下，滑完后起点变成冰块，求从起点到出口的最少滑行次数，无解输出 $-1$。

## 思路

观察标签得知需要图论建模。（什）

考虑对每个非冰块点，预处理出从它出发往四个方向滑行能到达的点，并在两点之间建一条边权为 $1$ 的边。

直接算的时间复杂度为 $O(n^3)$，对于 $n \le 1000$ 不可取。

考虑从不同方向遍历每一行（列），用一个变量 `last` 记录上一个非冰块位置，遍历的同时在当前点和 `last` 间建边，遇到冰块时更新 `last` 即可达到 $O(n^2)$ 复杂度。

接下来考虑滑行完后新增的冰块。

手玩一下样例可以发现唯一用处是滑完后反弹，利用新增的冰块停在与起点相邻的格子。

简单证明一下：

以下“终点”定义为与起点相邻的目标格子，箭头表示移动方向。

上述操作方式如下图，需要 $2$ 步：

![](https://cdn.luogu.com.cn/upload/image_hosting/9mr9gsxv.png)

如下图，如果从其它方向到达终点，那么至少需要 $4$ 步（特殊情况 $3$ 步），必不为最优：

![](https://cdn.luogu.com.cn/upload/image_hosting/zbzn9k6x.png)

![](https://cdn.luogu.com.cn/upload/image_hosting/fqfoorl1.png)

证毕。

那么可以对每个非冰块的点再与它周围四个格子中的非冰块格子建一条边权为 $2$ 的边。

然后跑一个最短路就行了。

## 代码实现

特别长但是 461ms 最优解 rk5 喵。

```cpp
#include <iostream>
#include <algorithm>
#include <cstring>
#include <vector>
#include <queue>
using namespace std;
int dx[]={0,1,0,-1};
int dy[]={1,0,-1,0};
int n,m,xs,ys,xd,yd,dis[1000001];
char mp[1001][1001];
vector<pair<int,int>> g[1000001];
bool vis[1000001];
int getid(int x,int y)
{
	return (x-1)*m+y;
}
int SPFA(int s,int t)
{
	memset(dis,0x3f,sizeof(dis));
	queue<int> q;
	dis[s]=0;
	q.push(s);
    vis[s]=true;
	while(!q.empty())
	{
		int u=q.front();
		q.pop();
        vis[u]=false;
		for(auto e:g[u])
		{
            int v=e.first,w=e.second;
			if(dis[v]>dis[u]+w)
			{
				dis[v]=dis[u]+w;
                if(!vis[v])
                {
				    q.push(v);
                    vis[v]=true;
                }
			}
		}
	}
	return ((dis[t]==0x3f3f3f3f)?-1:dis[t]);
}
signed main()
{
    ios::sync_with_stdio(0);
    cin.tie(0);cout.tie(0);
    cin>>n>>m;
    for(int i=1;i<=n;i++)
    {
    	for(int j=1;j<=m;j++)
		{
			cin>>mp[i][j];
		}
	}
    for(int i=1;i<=n;i++)
    {
        for(int j=1;j<=m;j++)
        {
            if(mp[i][j]!='.') continue;
            for(int d=0;d<4;d++)
            {
                int nx=i+dx[d];
                int ny=j+dy[d];
                if(1<=nx&&nx<=n&&1<=ny&&ny<=m&&mp[nx][ny]=='.')
                {
                    g[getid(i,j)].emplace_back(getid(nx,ny),2);
                }
            }
        }
    }
	for(int i=1;i<=n;i++)
	{
		int last=1;
		for(int j=1;j<=m;j++)
		{
			if(mp[i][j]=='.')
			{
				if(j!=last)
				{
					g[getid(i,j)].emplace_back(getid(i,last),1);
				}
			}
			else
			{
				last=j+1;
			}
		}
		last=m;
		for(int j=m;j>=1;j--)
		{
			if(mp[i][j]=='.')
			{
				if(j!=last)
				{
					g[getid(i,j)].emplace_back(getid(i,last),1);
				}
			}
			else
			{
				last=j-1;
			}
		}
	}
	for(int j=1;j<=m;j++)
	{
		int last=1;
		for(int i=1;i<=n;i++)
		{
			if(mp[i][j]=='.')
			{
				if(i!=last)
				{
					g[getid(i,j)].emplace_back(getid(last,j),1);
				}
			}
			else
			{
				last=i+1;
			}
		}
		last=n;
		for(int i=n;i>=1;i--)
		{
			if(mp[i][j]=='.')
			{
				if(i!=last)
				{
					g[getid(i,j)].emplace_back(getid(last,j),1);
				}
			}
			else
			{
				last=i-1;
			}
		}
	}
    cin>>xs>>ys>>xd>>yd;
	cout<<SPFA(getid(xs,ys),getid(xd,yd))<<"\n";
    return 0;
}
```
