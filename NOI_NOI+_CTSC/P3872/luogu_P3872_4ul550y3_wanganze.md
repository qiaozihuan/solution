### 题意
有一些电影，看了获得体验值（可能为负），但是一些有依赖关系的电影对只看前一部会降低体验值。
### 分析
建图：每部电影作为一个点。

1. 如果电影的体验值为正，则从源点往电影连一条流量为体验值的边；否则从电影往汇点连一条流量为体验值绝对值的边。如果割掉了源点出发的边，意味着放弃看这部电影的正体验值；如果割掉了连到汇点的边，意味着承担这部电影的负体验值。

2. 依赖关系：从 $x$ 向 $y$ 连一条流量为 $d_{x,y}$ 的边。如果割掉了这条边，意味着只看 $x$，不看 $y$，承担 $d_{x,y}$ 的代价。

然后我们求最小割，用所有正的体验值之和减去最小割就是答案。

根据最大流最小割定理，跑一次 Dinic 就出来了。
### 实现
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N = 110;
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
int main()
{
	cin>>n>>m;
	s = 0,t = n + 1;
	LL res = 0;
	for(int i = 1,x; i <= n; i ++)
	{
		cin>>x;
		if(x > 0) add(s,i,x),res += x;
		else add(i,t,-x);
	}
	while(m --)
	{
		int x,y,z;
		cin>>x>>y>>z;
		add(x,y,z);
	}
	cout<<res - dinic()<<endl;
	return 0;
}
```
