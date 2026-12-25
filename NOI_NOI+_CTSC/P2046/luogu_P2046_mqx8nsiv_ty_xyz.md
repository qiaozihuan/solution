看到这道题的题解已经相当多了，所以就来讲一下自己对于这道题的理解。

首先关于这道题的几个结论（当答案最优时原图的情况）：

1. 路口的高度必然全为 $0$ 或 $1$。

2. 左上角的路口与任意一个高度为 $0$ 的路口，都必然存在一条路径，满足这条路径上经过的所有路口的高度都为 $0$，反之也必然。

这两个结论都已经被发了题解的大佬们提及并证明过了，这里就不再赘述。

那么我们可以由这两个结论，得到结论 3：整个图被一条分割线分成两部分，一部分的高度为 $0$（左上角的部分），一部分的高度为 $1$（右下角的部分），如下图：

![](https://cdn.luogu.com.cn/upload/image_hosting/mozhpp03.png)

其中黑色点为路口，旁边标着的数字就是路口的高度，横穿红色网格的弯曲黑线就是“割线”。（当然这张图是在不考虑边权的情况下画的）

那么问题就转化为求最小割，但在 $n=500$ 的情况下肯定会超时。

考虑优化，可以想到将四个路口围成的每一个区域都抽象为一个点，再在这些点的外面加一圈点，然后十字连边建成一张图，如下图：

![](https://cdn.luogu.com.cn/upload/image_hosting/h6xkiq8q.png)

于是问题就变成求左下角到右上角的最短路。

那么怎么给这张图赋上边权呢？

首先标绿的边边权为 $0$，因为它们所连接的点都属于“左下角”或“右上角”。那么不画左上角和右下角的点的理由就是：若添加这两个点，则“左下角”和“右上角”就连在一起，跑最短路就失去了意义。

而如果跑完一遍最短路，则形成的最短路径即为上文的“割线”。若给割线标上按最短路的方向，则若割线向上穿过网格边线，则海拔左边低，右边高，反之亦然；若割线向右穿过网格边线，则海拔上边低，下边高，反之亦然。

因此我们只要给建出的图按照“（若）割线从这里穿过的方向”预处理边权再跑最短路即可，建图细节见代码。

时间复杂度：建图 $\mathcal{O}(n^2)$，最短路 $\mathcal{O}(n^2\log n)$，总时间复杂度 $\mathcal{O}(n^2\log n)$。

空间复杂度 $\mathcal{O}(n^2)$。

在 $n=500$ 的情况下，可以通过评测。

代码：

```cpp
#include<bits/stdc++.h>
using namespace std;
struct stu
{
	int id,d;
	bool operator<(stu a)const
	{
		return d>a.d;
	}
};
int n,d[300001];
vector<stu>g[300001];
bool vis[300001];
priority_queue<stu>q;
void dijsktra()
{
	for(int i=0;i<=(n+1)*(n+1)-1;i++)d[i]=2147483647;
	d[(n+1)*n]=0;//左下角起点
	q.push((stu){(n+1)*n,d[(n+1)*n]});
	while(!q.empty())
	{
		int u=q.top().id;
		q.pop();
		vis[u]=1;
		for(int i=0;i<g[u].size();i++)
		{
			int v=g[u][i].id,w=g[u][i].d;
			if(!vis[v]&&d[u]+w<d[v])
			{
				d[v]=d[u]+w;
				q.push((stu){v,d[v]});
			}
		}
	}
}
signed main()
{
	cin>>n;//建图时，为每个点(x,y)赋上单一键值x*(n+2)+y
	for(int i=0;i<=n;i++)//西向东
	{
		for(int j=1,x;j<=n;j++)
		{
			scanf("%d",&x);
			g[(i+1)*(n+2)+j].push_back((stu){i*(n+2)+j,x});//图中下往上
		}
	}
	for(int i=1;i<=n;i++)//北向南
	{
		for(int j=0,x;j<=n;j++)
		{
			scanf("%d",&x);
			g[i*(n+2)+j].push_back((stu){i*(n+2)+j+1,x});//图中左往右
		}
	}
	for(int i=0;i<=n;i++)//东向西
	{
		for(int j=1,x;j<=n;j++)
		{
			scanf("%d",&x);
			g[i*(n+2)+j].push_back((stu){(i+1)*(n+2)+j,x});//图中上往下
		}
	}
	for(int i=1;i<=n;i++)//南向北
	{
		for(int j=0,x;j<=n;j++)
		{
			scanf("%d",&x);
			g[i*(n+2)+j+1].push_back((stu){i*(n+2)+j,x});//图中右往左
		}
	}
	for(int i=1;i<=n;i++)//建图中绿色边
	{
		g[i].push_back((stu){i+1,0});
		g[i+1].push_back((stu){i,0});
		g[(n+2)*(n+1)+i-1].push_back((stu){(n+2)*(n+1)+i,0});
		g[(n+2)*(n+1)+i].push_back((stu){(n+2)*(n+1)+i-1,0});
		g[i*(n+2)].push_back((stu){(i+1)*(n+2),0});
		g[(i+1)*(n+2)].push_back((stu){i*(n+2),0});
		g[n+1+(i-1)*(n+2)].push_back((stu){n+1+i*(n+2),0});
		g[n+1+i*(n+2)].push_back((stu){n+1+(i-1)*(n+2),0});
	}
	++n;
	dijsktra();
	cout<<d[n];//右上角终点
	return 0;
}
```
