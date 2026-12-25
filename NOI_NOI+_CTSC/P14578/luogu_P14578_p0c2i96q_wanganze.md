## 背景
刚学网络流，写篇题解加深印象，如有错误还请指出。

前置知识：[P3376 【模板】网络最大流](https://www.luogu.com.cn/problem/P3376)。
## 算法介绍
### 简介
无源汇上下界可行流是最基本的上下界网络流。有源汇上下界可行流、有源汇上下界最大流等都要用到本题的模型。
### 大致过程
用最大流解决问题。

先给每条边 $l_e$ 的初始流，流量上限 $r_e-l_e$。

建立源点 $S$ 和 $T$ 与初始状态下不平衡的点连附加边。

跑最大流，用附加边是否满流判断有无解。
### 详细做法
先把问题转化成 $0\le f'_e=f_e-l_e\le r_e-l_e$。

此时要满足点 $x$ 的流量平衡，需要满足：

$$\sum\limits_{e_v=x} {f'_e+l_e}-\sum\limits_{e_u=x} {f'_e+l_e}=0$$

我们可以建立一个源点 $S$ 和一个汇点 $T$。

最开始 $f'_e=0$，如果 $M_x=\sum\limits_{e_v=x} l_e-\sum\limits_{e_u=x} l_e\ne0$，需要向 $S$ 或 $T$ 连附加边。如果附加边满流，说明 $x$ 可以平衡，否则不能平衡，问题无解。

如果 $M_x>0$ 就向 $S$ 连一条流量为 $M_x$ 的附加边。如果 $M_x<0$ 就向 $T$ 连一条流量为 $-M_x$ 的附加边。

然后跑 $S$ 和 $T$ 之间的最大流即可。

最后求方案就把 $f'_e$ 加上 $l_e$ 还原回 $f_e$。
## 正确性证明
感觉知道了要建立附加边还是比较显然的。

跑最大流才能尽可能实现满流。

如果附加边满流了，那么根据上面的式子，$x$ 就平衡了。

复杂度取决于最大流的算法，我用的是 Dinic。
## 代码实现
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N = 1010,M = 10010;
typedef long long LL;
struct edge
{
	LL x,cap,rev;
};
vector<edge> e[N];
int n,m,s,t;
int d[N],it[N];
void add(int a,int b,int c)
{
	e[a].push_back({b,c,e[b].size()});
	e[b].push_back({a,0,e[a].size() - 1});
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
int f[N];
pair<pair<int,int>,int> idx[M];
int main()
{
	LL sum = 0;
	cin>>n>>m;
	s = 0,t = n + 1;
	for(int i = 1; i <= m; i ++)
	{
		int x,y,z,w;
		cin>>x>>y>>z>>w;
		f[x] -= z,f[y] += z;
		add(x,y,w - z);
		idx[i] = {{y,e[y].size() - 1},z};
	}
	for(int i = 1; i <= n; i ++)
		if(f[i] > 0) add(s,i,f[i]),sum += f[i];
		else if(f[i] < 0) add(i,t,-f[i]);
	if(dinic() < sum)
	{
		puts("No");
		return 0;
	}
	puts("Yes");
	for(int i = 1; i <= m; i ++) cout<<e[idx[i].first.first][idx[i].first.second].cap + idx[i].second<<'\n';
	return 0;
}
```
