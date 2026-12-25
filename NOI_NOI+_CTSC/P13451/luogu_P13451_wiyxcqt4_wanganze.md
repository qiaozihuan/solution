## 题意
你需要分出 $A,B$ 两种协议的信号塔，让所有 $B$ 协议的塔覆盖到的塔都是 $B$ 协议。使用 $B$ 协议有一个得分（可以为负），你要让得分最大。
## 分析
显然是最大权闭合子图。

负权用类似 [P2805 [NOI2009] 植物大战僵尸](https://www.luogu.com.cn/problem/P2805) 的方式处理。

正权可以先加到答案里，向汇点连边，割掉表示放弃收益。从源点向负权点连边，割掉表示接受花费。从一座塔向所有被它覆盖的塔连边，流量 $\infin$。

答案减去最小割，Dinic 一跑没了。

## 实现
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N = 510;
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
int x[N],y[N],z[N],w[N];
int main()
{
	int tt;
	cin>>tt;
	for(int id = 1; id <= tt; id ++)
	{
		cin>>n;
		LL res = 0;
		s = 0,t = n + 1;
		for(int i = s; i <= t; i ++) e[i].clear();
		for(int i = 1; i <= n; i ++) cin>>x[i]>>y[i]>>z[i]>>w[i];
		for(int i = 1; i <= n; i ++)
		{
			if(w[i] > 0) res += w[i],add(s,i,w[i]);
			else add(i,t,-w[i]);
			for(int j = 1; j <= n; j ++)
				if(i != j && (x[i] - x[j]) * (x[i] - x[j]) + (y[i] - y[j]) * (y[i] - y[j]) <= z[i] * z[i]) add(i,j,1e9);
		}
		cout<<"Case #"<<id<<": "<<res - dinic()<<'\n';
	}
	return 0;
}
```
