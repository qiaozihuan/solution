update：添加复杂度更优做法。

---

好怪的题。更怪的是题解区现有题解。

题意：给定一张有向图，求一条从 $1$ 到 $2$ 的路径和一条从 $2$ 到 $1$ 的路径，使得两条路径上点集的并集最小。

观察一下最优的情况下两条路径长啥样吧！

![好菜的画图](https://cdn.luogu.com.cn/upload/image_hosting/zugjer17.png)

如图，红色的是 $1$ 到 $2$ 的路径，蓝色的是 $2$ 到 $1$ 的路径。

我们把从 $1$ 到 $2$ 的路径拉直，会发现从 $2$ 到 $1$ 的路径一定是形如，从 $2$ 往回跳到一个位置（走不在 $1$ 到 $2$ 的路径上的边），然后借用 $1$ 到 $2$ 的路径走一段（可能退化成一个点），再往回跳，重复这个过程直到走回 $1$。并且由最优性可知，每次借用的部分（上图中红蓝重合的部分）是不交的。

容易发现只需要记录每一次借用的路径的起点和终点，用 Floyd 预处理任意两点间最短路就可以刻画这个转移。具体地，设 $f(x,y)$ 为 $x$ 到 $y$ 的最短路，$g(x,y)$ 表示我们现在考虑到一条 $x$ 到 $y$ 的路径，其中已经计算的贡献如下图标绿的部分。然后枚举一条 $i$ 到 $j$ 的路径，转移的贡献是下图中黄色的部分。

![好抖的手](https://cdn.luogu.com.cn/upload/image_hosting/1p6f1uvy.png)

可以列出转移方程：

$$g(x,y)+f(y,i)+f(i,j)+f(j,x)-1\rightarrow g(i,j)$$

注意我们计算的是点的贡献，对着图毛估估一下发现需要减一。

我们发现这个东西的转移是形如最短路的，用 Dijkstra 维护即可。注意不能转移到自己，不然在 $x=y$ 的时候会爆炸。初始状态为 $g(1,1)=1$，其他位置设为无穷大，答案为 $g(2,2)$（把起点和终点看成退化的路径）。

稠密图 Dijkstra 不用堆优化时间复杂度更优，为 $O(N^4)$（别急着走，后面还有）。

```cpp
#include<bits/stdc++.h>
#define ll long long
#define INF 0x3f3f3f3f
using namespace std;
int n,m,f[205][205],g[205][205];
bool vis[205][205];
int main()
{
	scanf("%d%d",&n,&m);
	memset(f,0x3f,sizeof f);
	for(int i = 1;i <= n;i++)
		f[i][i] = 0;
	for(int i = 1;i <= m;i++)
	{
		int u,v;
		scanf("%d%d",&u,&v);
		f[u][v] = 1;
	}
	for(int k = 1;k <= n;k++)
		for(int i = 1;i <= n;i++)
			for(int j = 1;j <= n;j++)
				f[i][j] = min(f[i][j],f[i][k] + f[k][j]);
	memset(g,0x3f,sizeof g);
	g[1][1] = 1;
	for(int t = 1;t <= n * n;t++)
	{
		int x = 0,y = 0;
		for(int i = 1;i <= n;i++)
			for(int j = 1;j <= n;j++)
				if(!vis[i][j] && g[i][j] < g[x][y])
					x = i,y = j;
		if(!x)
			break;
		vis[x][y] = 1;
		for(int i = 1;i <= n;i++)
			for(int j = 1;j <= n;j++)
				if(!vis[i][j])
					g[i][j] = min((ll)g[i][j],(ll)g[x][y] + f[y][i] + f[i][j] + f[j][x] - 1);
	}
	printf("%d\n",g[2][2]);
	return 0;
}
```

但是这个做法看上去不太聪明！感觉枚举了很多没用的东西。

我们再看一眼上面那个图，能不能不记录一条路径这样糟糕的信息，去用路径上的一些点刻画呢？

是可以的。具体地，如下图，我们用 $f(x,y,z)$ 表示路径 $x\rightarrow z\rightarrow 2\rightarrow y$ 的答案，黄色部分对答案产生贡献。记录 $z$ 是为了维护重合部分的贡献。

![不小心把上面的图搞没了只能重新画了QAQ](https://cdn.luogu.com.cn/upload/image_hosting/j6liqhjk.png)

考虑从 $f(2,2,2)=1$ 开始转移，$f(1,1,*)$ 就是答案。因为我们改用点刻画状态，每次转移的时候只需要枚举 $x$ 的入边或 $y$ 的出边转移。具体地，枚举 $x$ 的前驱 $v$，有转移：

$$f(x,y,z)+[v\neq y]\rightarrow f(v,y,z)$$

枚举 $y$ 的后继 $v$，有转移：

$$f(x,y,z)+[v\neq x]\rightarrow f(x,v,z)$$

更新 $z$，有转移：

$$f(x,y,z)\rightarrow f(x,y,x)$$

当 $x=y$ 时，让 $y$ 跳到 $z$，有转移（由上一个做法的分析我们不妨把新的 $z$ 设为 $x$）：

$$f(x,y,z)\rightarrow f(x,z,x)$$

注意到转移可以 01 最短路优化，时间复杂度 $O((N+M)N^2)$。

我猜这个题的数据弱爆了，各种地方写错都可能过，所以代码仅供参考，实现和转移方程也有点不一样的。

```cpp
#include<bits/stdc++.h>
#define ll long long
#define INF 0x3f3f3f3f
using namespace std;
struct node{
	int x,y,z;
};
deque<node> q;
int n,m;
vector<int> e1[205],e2[205];
int f[205][205][205];
bool vis[205][205][205];
void update(int x,int y,int z,int w,int op)
{
	if(x == y)
		op = 0;
	f[x][y][z] = min(f[x][y][z],w + op);
	if(op)
		q.push_back({x,y,z});
	else
		q.push_front({x,y,z});
}
int main()
{
	scanf("%d%d",&n,&m);
	for(int i = 1;i <= m;i++)
	{
		int u,v;
		scanf("%d%d",&u,&v);
		e1[u].push_back(v),e2[v].push_back(u);
	}
	memset(f,0x3f,sizeof f);
	f[2][2][2] = 1;
	q.push_back({2,2,2});
	while(!q.empty())
	{
		node t = q.front();
		q.pop_front();
		int x = t.x,y = t.y,z = t.z,w = f[x][y][z];
		if(vis[x][y][z])
			continue;
		vis[x][y][z] = 1;
		if(x == 1 && y == 1)
		{
			printf("%d\n",f[x][y][z]);
			return 0;
		}
		if(x == y)
			update(x,z,x,w,0);
		for(auto v : e2[x])
			update(v,y,z,w,1),update(v,y,x,w,1);
		for(auto v : e1[y])
			update(x,v,z,w,1);
	}
	return 0;
}
```
