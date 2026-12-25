# 题解：P12704 Retribution
## 说明
本题解主要来补充一下 $O(nm+q)$ 做法的详细实现，感谢 @[cyffff](luogu://user/365127) 学长的讲解。

## 题目大意
给定给你一个 $n \times m$ 的棋盘，给出每个点**不能**移动的一个方向，其他三个方向都可以移动，不能走出棋盘外。

每次给出两个点 $S(sx,sy)$，$T(tx,ty)$，求问能否从 $S$ 走到 $T$。

## 题目分析
这里直接放出来两个结论，详细证明可以看 @[cyffff](luogu://user/365127) 学长的题解。

> 结论 1：b 不能到达 a 当且仅当存在一个包含 a，不包含 b 的矩形使得其上下左右边界分别为 D,U,R,L（转角随意）。

> 结论 2：合法矩形之间只可能存在不相交和包含两种关系。

我们只需要求出来每个矩形的位置即可，也就是矩形的四个顶点的坐标。

至于如何求呢？

不难想到跑一遍 tarjan，求出每个强连通分量内的最小的 $x$ 坐标，最大的 $x$ 坐标，最小的 $y$ 坐标，最大的 $y$ 坐标。

但是这是对的吗？

我们注意到矩形是可以包含的。

一般情况下是对的，比如这样。

![](https://cdn.luogu.com.cn/upload/image_hosting/djum36ka.png)

但是在一些特殊情况下就不行，直接给出一个 hack 数据

```latex
3 1
D
L
R
```

实际上的矩形情况是：
![](https://cdn.luogu.com.cn/upload/image_hosting/qc09lrrn.png)

但是你 tarjan 出的矩形情况是：
![](https://cdn.luogu.com.cn/upload/image_hosting/cuwegsjl.png)

这时我们就需要去尝试**扩大**一些矩形。

我们把原图 tarjan 后缩点成一个 DAG。

当一个矩形 A **实际上**包含另一个矩形  B，那么 A 是会在 DAG 上**直接或间接的**可以到达 B。

这时我们就可以通过这种可达性关系来**扩大**矩形。

当一个矩形 A 可以到达另一个矩形 B 时，我们让矩形 B 变为矩形 A 与矩形 B 的并。注意是变矩形 B。

这是我们就可以扩大矩形了。

我们按照拓扑排序来扩大即可，正确性和最优性很显然。

最后只需判断 $S$ 在不在 $T$ 所在的最小矩形里即可。

## AC code
```cpp
#include<bits/stdc++.h>
using namespace std;
int n,m,q,seed,dfn[2500000],low[2500000],tot,s[2500005],scc[2500000],tp,cnt;
int minx[2500005],miny[2500005],maxx[2500005],maxy[2500005],deg[2500000];
bool in_s[2500000],vis[2500000];
char a[1505][1505];
string ans = "";
vector<int> g[2500000],G[2500000];
mt19937_64 R;
inline void init(int seed){
    R=mt19937_64(seed);
}
inline int get(int l,int r){
    uniform_int_distribution<int> distribution(l,r);
    return distribution(R);
}
int f(int x,int y)
{
	return (x-1)*m+y;
}
struct pos{
	int x,y;
};
pos getpos(int x)
{
	return {(x-1)/m+1,(x-1)%m+1};
}
struct edge{
	int u,v;
};
vector<edge> e;
void add(int sx,int sy,int tx,int ty)
{
	if(tx <= 0 || tx > n || ty <= 0 || ty > m) return;
//	cout << sx << "," << sy << "to" << tx << "," << ty << endl;
//	cout << f(sx,sy) << "to" << f(tx,ty) << endl;
	g[f(sx,sy)].push_back(f(tx,ty));
	e.push_back({f(sx,sy),f(tx,ty)});
}
void dfs(int u)
{
//	cout << getpos(u).x << "," << getpos(u).y << endl;
	dfn[u] = low[u] = ++tot;
	s[++tp] = u;
	in_s[u] = true;
	for(int v : g[u])
	{
//		cout << u << " " << v << endl;
		if(!dfn[v])
		{
			dfs(v);
			low[u] = min(low[u],low[v]);
		}
		else if(in_s[v])
		{
			low[u] = min(low[u],dfn[v]);
		}
	}
	if(low[u] == dfn[u])
	{
//		cout << u << endl;
		cnt++;
		minx[cnt] = miny[cnt] = 1e9;
		do{
//			cout << s[tp] << " ";
			scc[s[tp]] = cnt;
			int x = getpos(s[tp]).x,y = getpos(s[tp]).y;
			minx[cnt] = min(minx[cnt],x),maxx[cnt] = max(maxx[cnt],x);
			miny[cnt] = min(miny[cnt],y),maxy[cnt] = max(maxy[cnt],y);
			in_s[s[tp]] = false;
		}while(s[tp--] != u);
//		cout << endl;
	}
}
signed main()
{
	cin >> n >> m >> q >> seed;
	init(seed);
	for(int i = 1; i <= n; i++)
	{
		for(int j = 1; j <= m; j++)
		{
			cin >> a[i][j];
			if(a[i][j] == 'U') add(i,j,i,j-1),add(i,j,i,j+1),add(i,j,i+1,j);
			if(a[i][j] == 'D') add(i,j,i,j-1),add(i,j,i,j+1),add(i,j,i-1,j);
			if(a[i][j] == 'L') add(i,j,i-1,j),add(i,j,i,j+1),add(i,j,i+1,j);
			if(a[i][j] == 'R') add(i,j,i-1,j),add(i,j,i,j-1),add(i,j,i+1,j);
		}
	}
	for(int i = 1; i <= n; i++)
	{
		for(int j = 1; j <= m; j++)
		{
			if(!dfn[f(i,j)])
			{
//				cout << "new one\n";
				dfs(f(i,j));
			}
		}
	}
	for(edge now : e)
	{
		int u = scc[now.u],v = scc[now.v];
		if(u != v) G[u].push_back(v),deg[v]++;
	}
	queue<int> Q;
	for(int i = 1; i <= cnt; i++)
	{
		if(!deg[i]) Q.push(i);
	}
	while(Q.size())
	{
		int u = Q.front();
//		cout << u << endl;
		Q.pop();
		for(int v : G[u])
		{
			maxx[v] = max(maxx[v],maxx[u]);
			minx[v] = min(minx[v],minx[u]);
			maxy[v] = max(maxy[v],maxy[u]);
			miny[v] = min(miny[v],miny[u]);
			if(!--deg[v]) Q.push(v);
		}
	}
//	for(int i = 1; i <= n; i++)
//	{
//		for(int j = 1; j <= m; j++)
//		{
//			cout << scc[f(i,j)] << " ";
//		}
//		cout << endl;
//	}
	while(q--)
	{
		int sx,sy,tx,ty;
//		cin >> sx >> sy >> tx >> ty;
		sx = get(1,n),sy = get(1,m),tx = get(1,n),ty = get(1,m);
//		cout << sx << " " << sy << " " << tx << " " << ty << endl;
		int to = scc[f(tx,ty)];
		if(minx[to] <= sx && sx <= maxx[to] && miny[to] <= sy && sy <= maxy[to])
		{
			ans += "1";
		}
		else ans += "0";
	}
	cout << ans << endl;
	return 0;
}
```
