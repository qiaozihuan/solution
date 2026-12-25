## [P1285](https://www.luogu.com.cn/problem/P1285) 二分图染色 + 背包 dp

虽然本题理论上没有很大的难度，但是不少细节调起来并不那么容易。

题面并不难理解，用数学模型来表述，就是给出一张图 $G \in \{V,E\}$，将 $G$ 分成两个完全子图 $G_1$ 和 $G_2$，求两个子图节点数量的最小差值（注意，按照题目，必须是两个完全子图，而不仅是两个强连通分量，即任意两点应直接有边连接）。

~~刚开始看到最小差值以为是二分~~，题目要求分成两组，不难看出**二分图**的感觉。不过，平常的二分图是同一组内应该不存在连边，而本题是同一组内应该两两连边，那么，我们应该针对原图建一个补图（不是反图哦），具体实现请看代码。

建完图后，要判断这张图是不是二分图以及给二分图里的节点分组，我们采用很好理解的二分图**染色算法**实现。本人用 dfs 分别给每个节点染上 $1$ 和 $2$ 两种颜色，并以一个连通块为单位进行统计。

最后，我们已经有了多个处理好的连通块（多个小二分图），如何把这些小二分图合并起来，使得最后的大二分图左右部节点数量差值最小呢？

没错！这不 **0/1 背包**吗？我们用 $f_{i,j}$ 表示前 $i$ 个连通块是否存在 “选出一组 $j$ 人，另一组 $(n-j)$ 人”的方案。dp 完之后，我们查找距离 $n/2$ 最近的可实现的方案，就是我们的答案了。

对于如何输出具体分组有点小麻烦，不过不用考察思路全靠码力，我们可以在 dp 过程中记录前驱，最后输出时再倒着找回去，拿一个桶统计答案。

说了这么多，具体实现请看代码和注释~

## Code Time

```
#include<bits/stdc++.h>
using namespace std;

int n;
bool e[105][105];//是否相互认识，为0则必须分在两组

struct node{
	bool v;//是否存在方案
	int c,las;//c 表示做出这个选择是哪种颜色；las 记录前驱
}f[205][205];
vector<int> mp[105];//每个连通块有哪些点
int cnt1,cnt2;//用于临时统计每个连通块中不同颜色的数量
int tot;//连通块的数量
int c[105];//每个点染的颜色

int g[105];//输出时记录分组

void dfs(int u,int C)//二分图染色模板
{
	c[u] = C;
	mp[tot].push_back(u);//顺便记录一下这个点属于哪个连通块，方便输出答案
	if(C == 1)cnt1++;
	else cnt2++;
	for(int v = 1;v <= n;v++)
	{
		if(!e[u][v] && u != v && c[v] != 3-C)
		{
			if(c[v] == 0)dfs(v,3-C);
			else if(c[v] == c[u])printf("No solution"),exit(0);//无解情况
		}
	}
}

void print()
{
	int ans = n/2+1;
	while(!f[tot][--ans].v);//从中位开始贪心查找，第一个合法答案即为最优
	int i = tot,j = ans;
	while(i && j)//根据之前记录的前驱，倒着往回统计答案
	{
		int C = f[i][j].c;
		for(int k:mp[i])
			if(c[k] == C)g[k] = 1;
		j = f[i--][j].las;
	}
	
	printf("%d ",ans);
	for(i = 1;i <= n;i++)if(g[i] == 1)printf("%d ",i);
	printf("\n%d ",n-ans);
	for(i = 1;i <= n;i++)if(g[i] != 1)printf("%d ",i);
}

int main()
{
	scanf("%d",&n);
	for(int u = 1;u <= n;u++)
	{
		int v;
		while(scanf("%d",&v),v)e[u][v] = 1;
	}
	for(int u = 1;u <= n;u++)
		for(int v = u+1;v <= n;v++)
			if(e[u][v] != e[v][u])e[u][v] = e[v][u] = 0;//特判，单相思的两人按照题意是不能分在同一组的
	f[0][0].v = 1;//01背包的初始化
	tot = 0;//连通块统计初始化
	for(int i = 1;i <= n;i++)//一边进行染色 dfs 一边进行背包 dp
	{
		if(c[i] == 0)//查找到新的未处理的连通块
		{
			++tot;
			cnt1 = 0,cnt2 = 0;
			dfs(i,1);
			for(int j = n/2;j+1;j--)//小优化，因为最后只用查找前半部分
			{
				if(j-cnt1 >= 0 && f[tot-1][j-cnt1].v)
				{
					f[tot][j].v = 1;
					f[tot][j].las = j - cnt1;
					f[tot][j].c = 1;
				}
				if(j-cnt2 >= 0 && f[tot-1][j-cnt2].v)
				{
					f[tot][j].v = 1;
					f[tot][j].las = j - cnt2;
					f[tot][j].c = 2;
				}
			}
		}
	}
	print();
	return 0;//完结撒花！
}
```
