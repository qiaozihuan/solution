## 题意
1. 在 $n$ 天中拍摄 $m$ 个少女的照片。
2. 为第 $i$ 个少女拍摄至少 $G_i$ 张照片。
3. 在第 $i$ 天的时候有 $C_i$ 位少女可以拍，且在这一天中对少女 $j$ 拍的照片数量在 $[L_{i,j},R_{i,j}]$ 中。（注意编号从 $0$ 开始！）
4. 第 $i$ 天的拍照数量不能超过 $D_i$ 张。
5. 求拍到照片数的最大值。
## 分析
前置知识：

- [P3376 【模板】网络最大流](https://www.luogu.com.cn/problem/P3376)
- [P14578 【模板】无源汇上下界可行流](https://www.luogu.com.cn/problem/P14578)，可以看我的[题解](https://www.luogu.com.cn/article/p0c2i96q)
- [P14579 【模板】有源汇上下界最大流](https://www.luogu.com.cn/problem/P14579)，可以看我的[题解](https://www.luogu.com.cn/article/pp77pb4v)

这里就讲建图。

首先，我们发现这个问题可以用上下界网络流解决。

可以对每天和每个少女都建一个点，再建一个源点、一个汇点。拍的照片数就是流量，从源点到每天再到少女再到汇点流。

1. 从源点出发，向每天连一条边，下界为 $0$，上界为 $D_i$，表示第 $i$ 天最多拍摄 $D_i$ 张。
2. 每个少女向汇点连一条边，下界为 $G_i$，上界为 $\infin$，表示第 $i$ 个少女至少拍 $G_i$ 张。
3. 对于第 $i$ 天的 $C_i$ 个少女，从这一天向她们连边，下界为 $L_{i,k}$，上界为 $R_{i,k}$。

然后跑有源汇上下界最大流即可。
## 实现
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N = 1510;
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
LL f[N];
void add1(int x,int y,LL z,LL w)
{
	f[x] -= z,f[y] += z;
	add(x,y,w - z);
}
int main()
{
	while(cin>>n>>m)
	{
		LL sum = 0,a,b;
		a = n + m + 1,b = n + m + 2;
		s = 0,t = n + m + 3;
		memset(f,0,sizeof f);
		for(int i = s; i <= t; i ++) e[i].clear();
		add(b,a,1e18);
		for(int i = 1,x; i <= m; i ++) cin>>x,add1(i + n,b,x,1e18);
		for(int i = 1,x,y,z,w; i <= n; i ++)
		{
			cin>>x>>y;
			add1(a,i,0,y);
			while(x --) cin>>y>>z>>w,add1(i,y + n + 1,z,w);
		}
		for(int i = 1; i <= n + m + 2; i ++)
			if(f[i] > 0) add(s,i,f[i]),sum += f[i];
			else if(f[i] < 0) add(i,t,-f[i]);
		if(dinic() < sum)
		{
			puts("-1\n");
			continue;
		}
		LL res = e[a][0].cap;
		e[a][0].cap = e[b][0].cap = 0;
		s = a,t = b;
		cout<<res + dinic()<<endl<<endl;
	}
	return 0;
}
```
