## 题意简述

给定一棵 $n$ 个点的有边权的树，若一条路径上的边的边权依次为 $p_1,p_2,\dots,p_k$，则定义其权值为 $\max_{i=1}^k p_i$。求所有长度在 $[L,R]$ 之间的简单路径的权值之和。

$n \le 10^5$，权值在 $[1,10^5]$ 之间。

## 思路

对于树上的有长度限制的路径问题，考虑点分治。

考虑所有链中一条权值为 $w$ 的链，其可以与满足权值为 $w'(w' \le w)$ 的链产生 $w$ 的贡献，而 $w' > w$ 的部分不好处理，但是会在后面考虑 $w'$ 时被统计一次。所以我们只考虑 $w' \le w$ 的情况，最后答案乘以 $2$ 即可。

我们将所有链按 $w$ 排序，这样每一条链都会和数组前面的所有链产生 $w$ 的贡献，我们只需要考虑长度限制。不妨设这条链长 $x$，则另一条链的长度需要在 $[l-x,r-x]$ 之间。使用一个树状数组维护即可。

注意同一个子树内会被重复算，需要用相同的方法做一遍然后减掉。同时单独一条链也可以对答案做出贡献。点分治复杂度 $O(n \log n)$，树状数组复杂度 $O(\log n)$，故时间复杂度为 $O(n \log^2 n)$，可以通过。

## 代码

答案可能超过 `int` 能够表示的范围，需要 `long long`。

```cpp
#include<bits/stdc++.h>
using namespace std;
using ll = long long;
int n,l,r;
struct edge
{
	int v,w;
	edge(int _v=0,int _w=0):v(_v),w(_w){}	
};
vector<edge> g[100007];
int siz[100007];
int dp[100007];
bitset<100007> vis;
void get_size(int u,int fa)
{
	siz[u] = 1;
	for(auto v:g[u])
	{
		if(v.v==fa||vis[v.v])
			continue;
		get_size(v.v,u);
		siz[u] += siz[v.v]; 
	}
}
void get_centroid(int u,int fa,int tot,int& c)
{
	dp[u] = tot - siz[u];
	for(auto v:g[u])
	{
		if(v.v==fa||vis[v.v])
			continue;
		get_centroid(v.v,u,tot,c);
		dp[u] = max(dp[u],siz[v.v]);
	}
	if(c==-1||dp[u]<dp[c])
		c = u;
}
struct info
{
	int d,w; // 长度、权值
	info(int _d=0,int _w=0):d(_d),w(_w){}
	inline bool operator<(const info& oth) const
	{
		return w < oth.w;
	}
}stk[100007];
int top = 0;
ll ans = 0;
void get_dis(int u,int fa,int dep,int maxw)
{
	if(dep<=r)
	{
		stk[++top] = info(dep,maxw);
		if(dep>=l)
			ans += maxw;
	}
	else return;
	for(auto v:g[u])
	{
		if(v.v==fa||vis[v.v])
			continue;
		get_dis(v.v,u,dep+1,max(maxw,v.w));
	}
}
struct Fenwick
{
	int tree[100007];
	inline void add(int x,int d)
	{
		while(x<=r)
		{
			tree[x] += d;
			x += x & -x;
		}
	}
	inline int query(int x)
	{
		int res = 0;
		while(x>0)
		{
			res += tree[x];
			x -= x & -x;
		}
		return res;
	}
	inline int range_query(int s,int e)
	{
		return query(e) - query(s-1);
	}
}t;
ll getans(info* a,int cnt) // 统计答案
{
	sort(a+1,a+cnt+1);
	ll res = 0;
	for(int i=1;i<=cnt;i++)
	{
		res += (ll)a[i].w * t.range_query(l-a[i].d,r-a[i].d);
		t.add(a[i].d,1);
	}
	for(int i=1;i<=cnt;i++)
		t.add(a[i].d,-1);
	return res;
}
void solve(int rt) // 点分治
{
	get_size(rt,0);
	int u = -1;
	get_centroid(rt,0,siz[rt],u);
	vis[u] = true;
	int lst;
	top = 0; 
	for(auto v:g[u])
	{
		if(vis[v.v])
			continue;
		lst = top;
		get_dis(v.v,u,1,v.w);
		ans -= getans(stk+lst,top-lst);
	}
	ans += getans(stk,top);
	for(auto v:g[u])
		if(!vis[v.v])
			solve(v.v); 
}
signed main()
{
	cin.tie(nullptr);
	cout.tie(nullptr);
	ios::sync_with_stdio(false);
	cin>>n>>l>>r;
	for(int i=1,u,v,w;i<n;i++)
	{
		cin>>u>>v>>w;
		g[u].emplace_back(edge(v,w));
		g[v].emplace_back(edge(u,w));
	}
	solve(1);
	cout<<(ans<<1)<<'\n';
}
```
