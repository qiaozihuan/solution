## 背景
刚学网络流，写篇题解加深印象，如有错误还请指出。

前置知识：

- [P3376 【模板】网络最大流](https://www.luogu.com.cn/problem/P3376)
- [P14578 【模板】无源汇上下界可行流](https://www.luogu.com.cn/problem/P14578)，可以看我的[题解](https://www.luogu.com.cn/article/p0c2i96q)
- [P14579 【模板】有源汇上下界最大流
](https://www.luogu.com.cn/problem/P14579)，可以看我的[题解](https://www.luogu.com.cn/article/pp77pb4v)
## 算法介绍
### 简介
有源汇上下界最小流和有源汇上下界最大流很相似，判断有解也用到了有源汇上下界可行流。下面再放一次可行流的做法。
:::info[背景知识：有源汇上下界可行流]
就是问除了题目给的源点 $a$ 和汇点 $b$ 外所有点能否流量平衡。

想到同样是流量平衡的无源汇上下界可行流。我们从 $b$ 向 $a$ 连一条容量为 $\infin$ 的附加边，然后建立新的源点 $S$、汇点 $T$，跑无源汇上下界可行流即可。

正确性：根据**无**源汇上下界**可行流**问题的定义化归为无源汇上下界可行流问题。
:::
### 大致过程
1. 跑一次有源汇上下界可行流，判断是否有解。
2. 删去源点和汇点之间的附加边。
3. 在**残余网络**上反着跑一次最大流，用可行流的平衡流量减去结果。
### 详细做法
先根据上一条判断是否有解。

如果有解，考虑怎么求最小的解。

我们可以将残量网络中不需要的流**退掉**。

我们可以在求可行流的时候求出 $a$ 到 $b$ 的平衡流量 $res$（就是我们额外添加的附加边流量），然后直接在跑完可行流的**残余网络**中继续求最小流，因为相当于整个图减去满足流量平衡的情况。

然后我们删去 $a$ 和 $b$ 之间的附加边，在残余网络上跑 $b$ 到 $a$ 的最大流，用 $res$ 减去为答案。
## 正确性证明
为什么要求 $b$ 到 $a$ 的最大流然后减去？

因为我们相当于尽可能多地退回一些流。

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
int dinic() 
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
int main()
{
	LL sum = 0,a,b;
	cin>>n>>m>>a>>b;
	s = 0,t = n + 1;
	add(b,a,1e18);
	for(int i = 1; i <= m; i ++)
	{
		int x,y,z,w;
		cin>>x>>y>>z>>w;
		f[x] -= z,f[y] += z;
		add(x,y,w - z);
	}
	for(int i = 1; i <= n; i ++)
		if(f[i] > 0) add(s,i,f[i]),sum += f[i];
		else if(f[i] < 0) add(i,t,-f[i]);
	if(dinic() < sum)
	{
		puts("N");
		return 0;
	}
	LL res = e[a][0].cap;
	e[a][0].cap = e[b][0].cap = 0;
	s = b,t = a;
	cout<<res - dinic()<<endl;
	return 0;
}
```
