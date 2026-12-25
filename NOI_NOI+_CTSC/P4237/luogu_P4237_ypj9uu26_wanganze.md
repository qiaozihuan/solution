## 题意
有 $n$ 个岛，每个岛上有一些猛兽，其中有 $m$ 座**双向**的桥，其中 $a$ 个岛上有一个雇佣兵，$b$ 个岛上有一个宝藏。购买雇佣兵要花费他的价格，雇佣兵过桥花费桥的长度，雇佣兵登岛花费岛上的猛兽数，获得宝藏得到奖赏。

如果能收集到所以宝藏，就输出收益；否则输出找到的宝藏数。
## 分析
我们把雇佣兵看成流量，花费和奖赏看成费用，那么这就是一个最小费用最大流问题。

因为有点（猛兽）的代价，所以拆点。

1. 对于每个岛，入点向出点连边，流量为 $\infin$，费用为猛兽的数量。
2. 对于每条座桥，建两条边，都从入点到出点，流量都 $\infin$，费用都为边长。
3. 对于每个雇佣兵，从源点向这个岛的入店连一条流量为 $1$，费用为价格。
4. 对于每个宝藏，从出点向汇点连一条流量为 $1$，费用为负收益的边。

跑最小费用最大流，如果流量为 $b$ 说明有解，输出负费用即可。否则输出流量。
## 实现
```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long LL;
const int N = 2010;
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
int main()
{
	ios::sync_with_stdio(false);
	cin.tie(0); 
	int a,b;
	cin>>n>>m>>a>>b;
	s = 0,t = 2 * n + 1;
	for(int i = 1,x; i <= n; i ++) cin>>x,add(2 * i - 1,2 * i,1e9,x);
	for(int i = 1,x,y,z; i <= m; i ++) cin>>x>>y>>z,add(2 * x,2 * y - 1,1e9,z),add(2 * y,2 * x - 1,1e9,z);
	for(int i = 1,x,y; i <= a; i ++) cin>>x>>y,add(s,2 * y - 1,1,x);
	for(int i = 1,x,y; i <= b; i ++) cin>>x>>y,add(2 * y,t,1,-x);
	LL f = dinic();
	if(f != b) cout<<"No\n"<<f<<endl;
	else cout<<"Yes\n"<<-res<<endl;
	return 0;
}
```
