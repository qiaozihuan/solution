## 题意
无向图有边权表示边上的圆片数量，每条边可以给两端分配若干圆片也可以留在边上，要求每个点分到的圆片数量都是 $x$。求剩余在边上的圆片的最小值。
## 分析
看到这个数据范围以及这是一个分配类的问题，我们可以考虑网络流。

但是直接做网络流不好控制每个点的圆片数量相同，所以考虑二分给每个点分的圆片数量 $x$。

那么问题就是每个点最终想要 $x$ 的流量才能满流，每条边发出边权的流量给两个端点分配。

那么建立一个超级源点向所有原图的边发出边权的流量，建立一个超级汇点统计一下总流量是否为 $x\times n$ 就好了。
## 实现
方便起见直接存了一个图的备份然后加后面的边。
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N = 1010;
typedef long long LL;
struct edge
{
	LL x,cap,rev;
};
vector<edge> e[N],e1[N];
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
bool check(int x)
{
	for(int i = s; i <= t; i ++) e[i] = e1[i];
	for(int i = 1; i <= n; i ++) add(i,t,x);
	return dinic() == n * x;
}
int main()
{
	cin>>n>>m;
	s = 0,t = n + m + 1;
	LL res = 0;
	for(int i = 1,x,y,z; i <= m; i ++) cin>>x>>y>>z,add(s,i + n,z),add(i + n,x,z),add(i + n,y,z),res += z;
	for(int i = s; i <= t; i ++) e1[i] = e[i];
	int l = 0,r = res / n;
	while(l < r)
	{
		int mid = l + r + 1 >> 1;
		if(check(mid)) l = mid;
		else r = mid - 1;
	}
	cout<<res - l * n<<'\n';
	return 0;
}
```
