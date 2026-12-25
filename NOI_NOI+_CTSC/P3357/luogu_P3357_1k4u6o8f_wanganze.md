# 背景
这么老的题还可以写题解？
## 说明
**这也许是本题最详细的题解。**

本题解将从自己做出做一类题的角度讲解。相同性质的网络流题解：[“地图收益”类问题](https://www.luogu.com.cn/article/eppao9ps)。

其中有一些个人总结的思维方法。
# 题意
~~这个题目描述太形式化了，我们不看它。~~

就是给你一个二维平面上的开线段（线段两端挖掉），问你最多选多少才能让所有垂直于 $x$ 的直线都只能截到小于等于 $k$ 条选定的直线。
# 分析
## 问题识别
这是一个经典的“区间可重覆盖”类问题，可以看看同类题目，归纳一下共同特征。

同类经典题目：

- [P3358 最长k可重区间集问题](https://www.luogu.com.cn/problem/P3358)
- [P3980 [NOI2008] 志愿者招募](https://www.luogu.com.cn/problem/P3980)
## 问题建模
下面将介绍具体的做法，也是一种思维模式。
### 思考问题如何转化为网络流
发现问题就是 $x$ 轴上有若干个开区间，每个区间有一个收益，你可以选若干个，每个点至多被 $k$ 个区间覆盖，求最大收益。

显然只有区间的端点有效，所以可以把端点离散化。

把重复次数看作流量，最大权值看作费用，易知是一个最大费用最大流问题（我下面将在建模时直接把收益当成负费用跑最小费用最大流）。

建立源点和汇点，源点向第一个点连一条流量为 $k$，费用为 $0$ 的边，最后一个点则向汇点连一条流量为 $k$，费用为 $0$ 的边。
### 建模
可以把每个端点作为一个点，然后再相邻的端点之间建立流量为 $k$，费用为 $0$ 的边。对于每个区间，我们从左端点向右端点连一条流量为 $1$，费用为负区间权值的边，有流量就说明选择了这个区间。

为什么这样可以限制每个点都最多被覆盖 $k$ 次？

因为当一个区间被选择了，那么它对应的边会多流 $1$ 的流量，那么在这两个端点之间相邻点的边都会多流 $1$ 的流量。而因为相邻点之间的边都不能超过 $k$ 的流量，所以可以符合题意。

### corner case
:::warning[注意]{open}
但是，本题的线段可以是垂直的，在 $x$ 轴相当于是一个点！如果有两条这样的线段而且在 $x$ 轴的投影重合，我们按照开区间建立的模型就会误判，会忽略单个点的流量限制。
:::
还好这并不是大问题，我们可以变换表示区间的方式：扩域。

如果 $l\ne r$，区间 $(l,r)$ 可以变成 $(2l+1,2r)$，如果遇到上面的情况就变成 $(2l,2l+1)$。讨论一下两种区间的相交情况可以证明这总是正确的。

这样就可以保证在极端情况下空的区间被误判的情况。
# 实现
**记得开 `long long`！**
## 关键部分的实现
:::info[建图]
```cpp
cin>>n>>m;
for(int i = 1; i <= n; i ++)
{
	cin>>a[i]>>x>>b[i]>>y;
	l[i] = sqrt((a[i] - b[i]) * (a[i] - b[i]) + (x - y) * (x - y));
	if(a[i] == b[i]) a[i] = 2 * a[i],b[i] = 2 * b[i] + 1;
	else a[i] = 2 * a[i] + 1,b[i] = 2 * b[i];
	c[2 * i - 1] = a[i],c[2 * i] = b[i];
}
sort(c + 1,c + 2 * n + 1);
int cnt = unique(c + 1,c + 2 * n + 1) - c - 1;
s = 0,t = cnt + 1;
for(int i = 0; i <= cnt; i ++) add(i,i + 1,m,0);
for(int i = 1; i <= n; i ++) a[i] = lower_bound(c + 1,c + cnt + 1,a[i]) - c,b[i] = lower_bound(c + 1,c + cnt + 1,b[i]) - c;
for(int i = 1; i <= n; i ++) add(a[i],b[i],1,-l[i]);
dinic();
cout<<-res<<endl;
```
:::
## 完整代码
:::info[code]
```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long LL;
const int N = 1010;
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
LL a[N],b[N],l[N],c[N],x,y;
int main()
{
	cin>>n>>m;
	for(int i = 1; i <= n; i ++)
	{
		cin>>a[i]>>x>>b[i]>>y;
		l[i] = sqrt((a[i] - b[i]) * (a[i] - b[i]) + (x - y) * (x - y));
		if(a[i] == b[i]) a[i] = 2 * a[i],b[i] = 2 * b[i] + 1;
		else a[i] = 2 * a[i] + 1,b[i] = 2 * b[i];
		c[2 * i - 1] = a[i],c[2 * i] = b[i];
	}
	sort(c + 1,c + 2 * n + 1);
	int cnt = unique(c + 1,c + 2 * n + 1) - c - 1;
	s = 0,t = cnt + 1;
	for(int i = 0; i <= cnt; i ++) add(i,i + 1,m,0);
	for(int i = 1; i <= n; i ++) a[i] = lower_bound(c + 1,c + cnt + 1,a[i]) - c,b[i] = lower_bound(c + 1,c + cnt + 1,b[i]) - c;
	for(int i = 1; i <= n; i ++) add(a[i],b[i],1,-l[i]);
	dinic();
	cout<<-res<<endl;
	return 0;
}
```
:::
