## 题意
给一颗带边权仙人掌，询问两点之间路径的边权异或和的最小值。
## 分析
纯纯板。

我们首先建立圆方树，把问题转化到树上，方点权值为环上所有边的异或和，那么两点之间的路径的边权异或和就是树上的路径异或和（定值，直接处理）与路径上**方点**的线性基中的最小值。

我们考虑 [幸运数字](https://www.luogu.com.cn/problem/P3292) 的 trick。

不妨先考虑 $y$ 是 $x$ 的祖先，那么我们可以对树进行 dfs，遍历到 $x$ 时在 $fa_x$ 的前缀线性基的基础上，插入当前边的边权，时间戳为 $dep_x$，得到 $x$ 的前缀线性基。那么把 $x$ 的前缀线性基中时间戳 $\ge dep_y$ 的部分拿出来，就是 $(x,y)$ 的线性基。

所以我们可以将树上 $(x,y)$ 的线性基的查询变成 $(x,lca)$ 和 $(y,lca)$ 到根的线性基合并，合并完直接查询即可。

前缀线性基具体就是插入时维护一个时间戳（贪心，如果有一位时间戳比当前小就交换），查询把时间戳 $\ge dep$ 的拿出来。

建圆方树 $O(n\log V)$，查询 $O(q\log^2 V)$。
## 实现
常常爆。

由于线性基合并只能 $O(\log^2V)$，我们可以在合并的时候就只合并时间戳合法的，减小常数。然后就是用喜欢的方法求 LCA，稍微卡卡就能过。
```cpp
#include<bits/stdc++.h>
using namespace std;
typedef pair<int,int> PII;
const int N = 5e5 + 10,M = 30,K = 20;
int timestamp;
int dfn[N],low[N];
struct edge
{
	int x,w,id;
};
int a[N],s[2 * N],fa[N],d[N];
vector<edge> e[N],e1[2 * N];
int idx;
struct base
{
	int a[M],p[M];
	inline void insert(int x,int pos)
	{
		for(int i = 29; i >= 0; i --)
			if(x >> i & 1)
			{
				if(!a[i])
				{
					a[i] = x;
					p[i] = pos;
					return;
				}
				else if(p[i] < pos) swap(a[i],x),swap(p[i],pos);
				x ^= a[i];
			}
	}
	inline int friend merge(const base &x,base y,int res,const int &z)
	{
		for(int i = 29; i >= 0; i --)
			if(x.a[i] && x.p[i] >= z) y.insert(x.a[i],x.p[i]);
		for(int i = 29; i >= 0; i --)
			if(y.a[i] && y.p[i] >= z) res = min(res,res ^ y.a[i]);
		return res;
	}
}bs[2 * N];
inline void build(int u,int x,int w)
{
	for(int i = x; i != u; i = fa[i]) w ^= a[i];
	s[++ idx] = w;
	e1[u].push_back({idx,0});
	e1[idx].push_back({u,0});
	for(int i = x; i != u; i = fa[i]) e1[idx].push_back({i,0}),e1[i].push_back({idx,0});
}
void tarjan(int u,int f)
{
	dfn[u] = low[u] = ++ timestamp;
	for(auto x : e[u])
	{
		if(x.id == f) continue;
		if(!dfn[x.x])
		{
			fa[x.x] = u;
			a[x.x] = x.w;
			d[x.x] = d[u] ^ x.w;
			tarjan(x.x,x.id);
			low[u] = min(low[u],low[x.x]);
			if(low[x.x] > dfn[u]) e1[u].push_back({x.x,x.w}),e1[x.x].push_back({u,x.w});
		}
		else
		{
			low[u] = min(low[u],dfn[x.x]);
			if(dfn[x.x] < dfn[u]) build(x.x,u,x.w);
		}
	}
}
int lg[2 * N];
int n,m,q;
int dfn1[2 * N],st[2 * N][K],dep[2 * N],ix;
inline int get(int x,int y)
{
	return dfn1[x] < dfn1[y] ? x : y;
}
inline int lca(int x,int y)
{
	if(x == y) return x;
	if(dfn1[x] > dfn1[y]) swap(x,y);
	int l = lg[dfn1[y] - dfn1[x]];
	return get(st[dfn1[x] + 1][l],st[dfn1[y] - (1 << l) + 1][l]);
}
void dfs(int u,int fa)
{
	dfn1[u] = ++ ix;
	dep[u] = dep[fa] + 1;
	st[ix][0] = fa;
	bs[u] = bs[fa];
	if(u > n) bs[u].insert(s[u],dep[u]);
	for(auto x : e1[u])
		if(x.x != fa) dfs(x.x,u);
}
int main()
{
	ios::sync_with_stdio(false);
	cin.tie(0);
	cin>>n>>m>>q;
	for(int i = 1,x,y,z; i <= m; i ++)
	{
		cin>>x>>y>>z;
		if(x != y) e[x].push_back({y,z,i}),e[y].push_back({x,z,i});
	}
	idx = n;
	tarjan(1,0);
	dfs(1,0);
	for(int i = 2; i <= ix + 1; i ++) lg[i] = lg[i >> 1] + 1;
	for(int i = 1; i <= lg[ix + 1]; i ++)
		for(int j = 1; j + (1 << i) - 1 <= ix + 1; j ++) st[j][i] = get(st[j][i - 1],st[j + (1 << i - 1)][i - 1]);
	while(q --)
	{
		int x,y;
		cin>>x>>y;
		cout<<merge(bs[x],bs[y],d[x] ^ d[y],dep[lca(x,y)])<<'\n';
	}
	return 0;
}
```
