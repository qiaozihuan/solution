# 题面
[题面戳我哦](https://www.luogu.com.cn/problem/P6157)

题意简述：给你一颗树，树有点权。每次操作可以修改一个点的点权，使其点权加上 $y$；或者查询一条路径上两个点取模的最大值 $a\in L_{a,b}$，$b\in L_{a,b}$，求 $a\bmod b$ 的最大值，并且还要求出 $x \neq a$ 且 $x \neq b$ 且 $y \neq a$ 且 $y \neq b$ 的 $x \bmod y$ 的最大值。

# 分析
看到题面不难想到是树剖题目，并且树剖的操作很简单。但是有一个很困难的点：取模应该怎么维护？

取模有很多奇妙的性质，所以我们可以考虑转化一下维护的信息，不去维护取模。我们发现对于任何一个取模操作，最终的结果是一定小于模数的，所以要使结果大，那我们也应该使模数大。特别地，如果当模数与被模数相等的时候，结果为零。

那其实我们就是要维护一条路径上的最大值和**严格**次小值。

下面给出一个简单的证明：记该路径上所有点的点集为 $E$，假设 $x\in E$，$y\in E$，且 $x$ 是最大的，$y$ 是**严格**次大的，那么这条链上一个比较大的答案就是 $y \bmod x$。假设现在有一个数 $a$ 比 $x$ 和 $y$ 都严格小于，那么由于取模结果一定会小于模数，所以 $a \bmod y < y \bmod x$，又由于 $a<y$，所以 $a\bmod x<y\bmod x$。若 $a$ 作为模数，由于取模结果一定会小于模数，所以对于任意一点 $b$，$b \bmod a < b \bmod x$。即 $y \bmod x$ 一定是最大的答案。

那线段树维护的东西搞定了，对于第一问我们就搞定了，现在考虑如何解决第二问。

首先很容易想到开一个桶暴力维护，但是这种做法的时间我们是显然承受不了的，所以我们选择使用 STL。我们开一个可以有重复元素的 set，即 multiset 来存储，每次把第一问选择的两个点从 set 里面删除，然后找**严格**第二大的（证明同上），再将删掉的加进来。

如何寻找**严格**第二大的元素？首先我们可以找到 multiset 中的最大值，即 `*--s.end()`，找到最大值后，我们找第一个最大值的位置，即 `lower_bound(*--s.end())`，然后它前面一个元素就是严格第二大的了！即 `*(--s.lower_bound(*--s.end()))`。

# 代码
说了那么多，代码也不难实现了，就是树剖板子加上线段树板子加上一个 multiset。

```cpp
#include <bits/stdc++.h>
using namespace std;

const int N = 1e5+10 , M = N<<1 , INF = 1e8;

int n , m;
int h[N] , e[M] , ne[M] , w[N] , idx;
int dep[N] , fa[N] , sz[N] , son[N];
int dfn[N] , nw[N] , top[N] , timestamp;
struct node
{
	int l , r;
	int mx , sc;
	node operator +(const node &o) const
	{
		node res;
		res.mx = max(o.mx , mx);
		res.sc = max(o.mx==res.mx?o.sc:o.mx , mx==res.mx?sc:mx);
		res.l = min(l , o.l) , res.r = max(r , o.r);
		return res;
	}
}tr[N<<2];
multiset <int> s;

inline void add (int a , int b)
{
	e[idx] = b , ne[idx] = h[a] , h[a] = idx++;
}

void dfs1 (int u)
{
	sz[u] = 1;
	for (int i=h[u] ; i!=-1 ; i=ne[i])
	{
		int j = e[i];
		if (j==fa[u]) continue;
		dep[j] = dep[u]+1 , fa[j] = u;
		dfs1 (j);
		sz[u] += sz[j];
		if (sz[son[u]]<sz[j]) son[u] = j;
	}
}

void dfs2 (int u , int t)
{
	dfn[u] = ++timestamp , nw[timestamp] = w[u] , top[u] = t;
	if (!son[u]) return;
	dfs2 (son[u] , t);
	for (int i=h[u] ; i!=-1 ; i=ne[i])
	{
		int j = e[i];
		if (j==fa[u] || j==son[u]) continue;
		dfs2 (j , j);
	}
}

inline void pushup (int u)
{
	tr[u] = tr[u<<1] + tr[u<<1|1];
}

void build (int u , int l , int r)
{
	if (l==r)
	{
		tr[u] = {l , r , nw[l] , -INF};
	}
	else 
	{
		tr[u].l = l , tr[u].r = r;
		int mid = (l+r)>>1;
		build (u<<1 , l , mid) , build (u<<1|1 , mid+1 , r);
		pushup (u);
	}
}

void modify (int u , int id , int x)
{
	if (tr[u].l==dfn[id] && tr[u].r==dfn[id])
	{
		w[id] += x;
		tr[u].mx += x;
	}
	else 
	{
		int mid = (tr[u].l+tr[u].r)>>1;
		if (dfn[id]<=mid) modify (u<<1 , id , x);
		else modify (u<<1|1 , id , x);
		pushup (u);
	}
}

node query (int u , int l , int r)
{
	if (l<=tr[u].l && tr[u].r<=r)
	{
		return tr[u];
	}
	else 
	{
		int mid = (tr[u].l+tr[u].r)>>1;
		node res = {INF , -INF , -INF , -INF};
		if (l<=mid) res = res + query(u<<1 , l , r);
		if (r>mid) res = res + query(u<<1|1 , l , r);
		return res;		
	}
}

node query_path (int u , int v)
{
	node res = {INF , -INF , -INF , -INF};
	while (top[u]!=top[v])
	{
		if (dep[top[u]]<dep[top[v]]) swap (u , v);
		node tmp = query (1 , dfn[top[u]] , dfn[u]);
		res = res + tmp;
		u = fa[u];
	}
	if (dep[u]<dep[v]) swap (u , v);
	res = res + query (1 , dfn[v] , dfn[u]);
	return res;
} 

int main()
{
	ios::sync_with_stdio(false);
	cin.tie(NULL); cout.tie(NULL);
	
	memset (h , -1 , sizeof h);
	cin >> n;
	for (int i=1 ; i<n ; i++)
	{
		int a , b;
		cin >> a >> b;
		add (a , b) , add (b , a);
	}
	for (int i=1 ; i<=n ; i++)
	{
		cin >> w[i];
		s.insert(w[i]);
	}
	
	dep[1] = 0 , fa[1] = -1 , dfs1 (1);
	dfs2 (1 , 1);
	build (1 , 1 , n);
	
	cin >> m;
	while (m--)
	{
		int op , u , v;
		cin >> op >> u >> v;
		if (!op)
		{
			s.erase(s.find(w[u])) , s.insert(w[u]+v);
			modify (1 , u , v);
		}
		else 
		{
			node tmp = query_path(u , v);
			if (tmp.sc==-INF)
			{
				cout << -1 << '\n';
				continue;
			}
			cout << tmp.sc << ' ';
			s.erase(s.find(tmp.mx)) , s.erase(s.find(tmp.sc));
			int ans = *(--s.lower_bound(*--s.end()));
			cout << ans << '\n';
			s.insert(tmp.mx) , s.insert(tmp.sc); 
		}                
	}
	return 0;
}
```
