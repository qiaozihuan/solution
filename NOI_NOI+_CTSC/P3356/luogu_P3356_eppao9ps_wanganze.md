# 背景
这么老的题还可以写题解？
## 说明
**这也许是本题最详细的题解。**

本题解将从自己做出做一类题的角度讲解。

其中有一些个人总结的思维方法。
# 题意
由于习惯，这里设 $n$ 为行数，$m$ 为列数，$k$ 为探测车数，南为下，东为右。

有一个地图，有空地、障碍和岩石（收益，只能拿一次，要求送到终点），有 $k$ 辆探测车，从 $(1,1)$ 出发，向 $(n,m)$ 走，只能向右或向下。一个格子可以同时有多个探测车。要求到达终点的探测车的最多，然后要求采集的岩石标本的最多。要求输出方案。

:::warning[注意]{open}
**输入顺序是先 $m$ 再 $n$！**
:::
# 分析
## 问题识别
这是一个经典的“地图收益”类问题，可以看看同类题目，归纳一下共同特征。

同类经典题目：

- [P2045 方格取数加强版](https://www.luogu.com.cn/problem/P2045)
- [P4012 深海机器人问题](https://www.luogu.com.cn/problem/P4012)
## 问题建模
下面将介绍具体的做法，也是一种思维模式。
### 思考问题如何转化为网络流
首先把探测车看作流量，岩石看作费用。

易知是一个最大费用最大流问题（我下面将在建模时直接把收益当成负费用跑最小费用最大流）。

因为探测车只有 $k$ 辆，所以我们建立的每条边容量都不能超过 $k$。

:::info[另一种通用的做法]{open}
建立源点和汇点（其实一个就行，但是这类题目有些需要都建，视情况而定），源点向 $(1,1)$ 连一条流量为 $k$，费用为 $0$ 的边，$(n,m)$ 则向汇点连一条流量为 $k$，费用为 $0$ 的边。
:::
### 拆点
因为收益在点上，而费用流解决的是边的最大费用，所以我们先拆点，用入点和出点之间的边来表示收益。（既然拆了点，那么如果是建立源汇点的话，上面的边就是源点连入点和出点连汇点）

首先，如果一个点是空地，那么从入点到出点连一条流量为 $k$，费用为 $0$ 的边。

其次，如果一个点是岩石，那么从入点到出点连一条流量为 $1$，费用为 $-1$ 的边（因为只能有一次得到一个岩石标本的收益），再从入点到出点连一条流量为 $k-1$，费用为 $0$ 的边，因为当已经走过一次时，还可以不获得收益只经过。

否则就是障碍的情况，不建边。
### 处理格点之间的关系
当一个点**可以**往右走的时候（往下同理），我们从这个点的出点向右边点的入点连一条边，流量为 $k$，费用为 $0$。

:::warning[注意]{open}
这里的可以是指不是障碍且不超出边界，请读者注意。
:::
### 输出方案
我们可以根据实际的流量来 dfs 输出每辆探测车的路径。

具体地，如果这条边有流量，那么说明有探测车经过，我们一个一个探测车 dfs 过去，每次输出后，就将流量减一，可以参考下面实现中的代码。

:::warning[注意]{open}
我写的是 Dinic，如果使用预留推进等算法可能会不同。

如果是 Dinic，建立的反向边的流量这条边的实际流量。
:::

# 实现
## 一些关键部分
:::info[建图]
```cpp
int k;
cin>>k>>m>>n;
for(int i = 1; i <= n; i ++)
	for(int j = 1; j <= m; j ++)
	{
		cin>>a[i][j];
		if(a[i][j] == 0) add(2 * id(i,j) - 1,2 * id(i,j),k,0);
		else if(a[i][j] == 2) add(2 * id(i,j) - 1,2 * id(i,j),1,-1),add(2 * id(i,j) - 1,2 * id(i,j),k - 1,0);
		if(a[i][j] != 1)
		{
			if(i < n && a[i + 1][j] != 1)
			{
				add(2 * id(i,j),2 * id(i + 1,j) - 1,k,0);
				idx[0][i][j] = e[2 * id(i + 1,j) - 1].size() - 1;
			}
			if(j < m && a[i][j + 1] != 1)
			{
				add(2 * id(i,j),2 * id(i,j + 1) - 1,k,0);
				idx[1][i][j] = e[2 * id(i,j + 1) - 1].size() - 1;
			}
		}
	}
s = 1,t = 2 * n * m;
dinic();
for(int i = 1; i <= k; i ++) dfs1(i,1,1);
```
:::
:::info[输出方案]
```cpp
void dfs1(int x,int i,int j)
{
	if(i < n)
	{
		if(e[2 * id(i + 1,j) - 1][idx[0][i][j]].cap > 0)
		{
			e[2 * id(i + 1,j) - 1][idx[0][i][j]].cap --;
			cout<<x<<" 0\n";
			dfs1(x,i + 1,j);
			return;
		}
	}
	if(j < m)
	{
		if(e[2 * id(i,j + 1) - 1][idx[1][i][j]].cap > 0)
		{
			e[2 * id(i,j + 1) - 1][idx[1][i][j]].cap --;
			cout<<x<<" 1\n";
			dfs1(x,i,j + 1);
			return;
		}
	}
}
```
:::
## 完整代码
:::info[code]
```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long LL;
const int N = 4010,M = 50;
const LL INF = 0x3f3f3f3f3f3f3f3fll;
struct edge
{
	LL x,cap,cost,rev;
};
vector<edge> e[N];
int n,m,s,t;
bool st[N];
LL d[N];
int it[N];
void add(int a,int b,LL c,LL d)
{
	e[a].push_back({b,c,d,(LL)e[b].size()});
	e[b].push_back({a,0,-d,(LL)e[a].size() - 1});
}
void spfa()
{
	memset(d,0x3f,sizeof d);
	queue<int> q;
	d[s] = 0;
	q.push(s);
	st[s] = 1;
	while(!q.empty())
	{
		int u = q.front();
		q.pop();
		st[u] = 0;
		for(auto t : e[u])
			if(t.cap > 0 && d[t.x] > d[u] + t.cost)
			{
				d[t.x] = d[u] + t.cost;
				if(!st[t.x]) q.push(t.x),st[t.x] = 1;
			}
	}
}
LL res;
LL dfs(int u,LL f)
{
	if(u == t) return f;
	st[u] = 1;
	for(int &i = it[u]; i < e[u].size(); i ++)
	{
		edge &t = e[u][i]; 
		if(!st[t.x] && d[u] + t.cost == d[t.x] && t.cap > 0)
		{
			LL d = dfs(t.x,min(f,t.cap));
			if(d > 0)
			{
				t.cap -= d;
				e[t.x][t.rev].cap += d;
				res += d * t.cost;
				st[u] = 0; 
				return d;
			}
		}
	}
	st[u] = 0; 
	return 0;
}
LL dinic() 
{
	LL flow = 0;
	while(1)
	{
		spfa();
		if(d[t] == INF) break;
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
int a[M][M];
int idx[2][M][M];
int id(int x,int y)
{
	return (x - 1) * m + y;
}
void dfs1(int x,int i,int j)
{
	if(i < n)
	{
		if(e[2 * id(i + 1,j) - 1][idx[0][i][j]].cap > 0)
		{
			e[2 * id(i + 1,j) - 1][idx[0][i][j]].cap --;
			cout<<x<<" 0\n";
			dfs1(x,i + 1,j);
			return;
		}
	}
	if(j < m)
	{
		if(e[2 * id(i,j + 1) - 1][idx[1][i][j]].cap > 0)
		{
			e[2 * id(i,j + 1) - 1][idx[1][i][j]].cap --;
			cout<<x<<" 1\n";
			dfs1(x,i,j + 1);
			return;
		}
	}
}
int main()
{
	int k;
	cin>>k>>m>>n;
	for(int i = 1; i <= n; i ++)
		for(int j = 1; j <= m; j ++)
		{
			cin>>a[i][j];
			if(a[i][j] == 0) add(2 * id(i,j) - 1,2 * id(i,j),k,0);
			else if(a[i][j] == 2) add(2 * id(i,j) - 1,2 * id(i,j),1,-1),add(2 * id(i,j) - 1,2 * id(i,j),k - 1,0);
			if(a[i][j] != 1)
			{
				if(i < n && a[i + 1][j] != 1)
				{
					add(2 * id(i,j),2 * id(i + 1,j) - 1,k,0);
					idx[0][i][j] = e[2 * id(i + 1,j) - 1].size() - 1;
				}
				if(j < m && a[i][j + 1] != 1)
				{
					add(2 * id(i,j),2 * id(i,j + 1) - 1,k,0);
					idx[1][i][j] = e[2 * id(i,j + 1) - 1].size() - 1;
				}
			}
		}
	s = 1,t = 2 * n * m;
	dinic();
	for(int i = 1; i <= k; i ++) dfs1(i,1,1);
	return 0;
}
```
:::
