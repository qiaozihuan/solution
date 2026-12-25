# 背景
## 说明
**这也许是本题最详细的题解。**

本题解将从自己做出做一类题的角度讲解。相同性质的网络流题解：[“地图收益”类问题](https://www.luogu.com.cn/article/eppao9ps)、[“区间可重覆盖”类问题](https://www.luogu.com.cn/article/1k4u6o8f)。

其中有一些个人总结的思维方法。
# 题意
有一个地图，上面有墙、空地和门。每个空地最初有一个人，可以同时有很多人，每个门一秒能通过一个人。问让所有人最快撤离的时间。
# 分析
## 问题识别
这是一个经典的“最短用时”类问题，可以看看同类题目，归纳一下共同特征。

同类经典题目：

- [P2754 [CTSC1999] 家园 / 星际转移问题](https://www.luogu.com.cn/problem/P2754)
## 问题建模
下面将介绍具体的做法，也是一种思维模式。

把图按照时间分层，把每个时间的每个位置都建成一个点。如果遇到和时间有关的问题而且数据范围很小可以考虑这个方向。
### 思考问题如何转化为网络流
把人看成流量，格子看成点。

如果枚举时间并判断可行性，就可以求出最小用时，那么就可以用分层图网络流求解。

:::warning[适用范围]{open}
答案不会太大，导致空间或时间不够。

这种情况可能需要用二分判定或者用其他算法优化。

当然也可能正解并非网络流，需要转换思路。
:::
### 建模
先求出人数，设为 $k$，个人习惯原因最大流量不设 $\infin$ 而是 $k$。

1. 建立源点，向所有起点位置的 $0$ 时刻连一条流量为 $1$ 的边。含义为最开始有一个人。

2. 建立汇点，向每个时刻的门位置连一条流量为 $1$ 的边。含义为每个门每秒只能通过一个人。

3. 对于所有**可达位置**，从这个位置的上一秒向当前连一条流量为 $k$ 的边。含义为可以留在原地不动。

4. 对于所有**可达位置**添加**上一个时间**的相邻空地到当前位置的边，流量为 $k$。含义为可以从空地移动到当前位置（如果上一个位置是门的话就直接撤离了）。

5. 枚举时间，跑最大流直到流量达到 $k$，否则就继续增大时间。输出时间即可。

:::warning[无解的判断]{open}
当时间到达 $n\times m$ 时，如果还没有让流量达到 $k$，就说明无解。
:::

# 实现
## 关键部分的实现
:::info[建图]
```cpp
cin>>n>>m;
LL cnt = 0,f = 0,tt;
s = 0,t = n * m * n * m + 1;
for(int i = 1; i <= n; i ++) cin>>g[i] + 1;
for(int i = 1; i <= n; i ++)
	for(int j = 1; j <= m; j ++) cnt += g[i][j] == '.';
for(int i = 1; i <= n; i ++)
	for(int j = 1; j <= m; j ++)
		if(g[i][j] != 'X')
		{
			if(g[i][j] == '.') add(s,id(0,i,j),1);
			else add(id(0,i,j),t,1);
		}
f = dinic();
for(tt = 1; tt <= n * m; tt ++)
{
	if(f == cnt)
	{
		tt --;
		break;
	}
	for(int i = 1; i <= n; i ++)
		for(int j = 1; j <= m; j ++)
			if(g[i][j] != 'X')
			{
				add(id(tt - 1,i,j),id(tt,i,j),cnt);
				for(int k = 0; k < 4; k ++)
				{
					int x = i + dx[k],y = j + dy[k];
					if(g[x][y] == '.') add(id(tt - 1,x,y),id(tt,i,j),cnt);
				}
				if(g[i][j] == 'D') add(id(tt,i,j),t,1);
			}
	f += dinic();
}
if(f != cnt) cout<<"impossible\n";
else cout<<tt<<endl;
```
:::
## 完整代码
:::info[code]
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N = 160010;
typedef long long LL;
struct edge
{
	LL x,cap,rev;
};
vector<edge> e[N];
int n,m,s,t;
int d[N],it[N];
void add(int a,int b,LL c)
{
	e[a].push_back({b,c,(LL)e[b].size()});
	e[b].push_back({a,0,(LL)e[a].size() - 1});
}
void bfs()
{
	memset(d,-1,sizeof d);
	queue<int> q;
	d[s] = 0;
	q.push(s);
	while(!q.empty())
	{
		int u = q.front();
		q.pop();
		for(auto t : e[u])
			if(t.cap > 0 && d[t.x] < 0) d[t.x] = d[u] + 1,q.push(t.x);
	}
}
LL dfs(int u,LL f)
{
	if(u == t) return f;
	for(int &i = it[u]; i < e[u].size(); i ++)
	{
		edge &t = e[u][i]; 
		if(d[u] < d[t.x] && t.cap > 0)
		{
			LL d = dfs(t.x,min(f,t.cap));
			if(d > 0)
			{
				t.cap -= d;
				e[t.x][t.rev].cap += d;
				return d;
			}
		}
	}
	return 0;
}
LL dinic() 
{
	LL flow = 0;
	while(1)
	{
		bfs();
		if(d[t] < 0) break;
		memset(it,0,sizeof it);
		LL d = dfs(s,1e18);
		while(d > 0)
		{
			flow += d;
			d = dfs(s,1e18);
		}
	}
	return flow;
}
const int M = 30,dx[] = {1,0,-1,0},dy[] = {0,1,0,-1};
char g[M][M];
int id(int tm,int x,int y)
{
	return tm * n * m + (x - 1) * m + y;
}
int main()
{
	cin>>n>>m;
	LL cnt = 0,f = 0,tt;
	s = 0,t = n * m * n * m + 1;
	for(int i = 1; i <= n; i ++) cin>>g[i] + 1;
	for(int i = 1; i <= n; i ++)
		for(int j = 1; j <= m; j ++) cnt += g[i][j] == '.';
	for(int i = 1; i <= n; i ++)
		for(int j = 1; j <= m; j ++)
			if(g[i][j] != 'X')
			{
				if(g[i][j] == '.') add(s,id(0,i,j),1);
				else add(id(0,i,j),t,1);
			}
	f = dinic();
	for(tt = 1; tt <= n * m; tt ++)
	{
		if(f == cnt)
		{
			tt --;
			break;
		}
		for(int i = 1; i <= n; i ++)
			for(int j = 1; j <= m; j ++)
				if(g[i][j] != 'X')
				{
					add(id(tt - 1,i,j),id(tt,i,j),cnt);
					for(int k = 0; k < 4; k ++)
					{
						int x = i + dx[k],y = j + dy[k];
						if(g[x][y] == '.') add(id(tt - 1,x,y),id(tt,i,j),cnt);
					}
					if(g[i][j] == 'D') add(id(tt,i,j),t,1);
				}
		f += dinic();
	}
	if(f != cnt) cout<<"impossible\n";
	else cout<<tt<<endl;
	return 0;
}
```
:::
