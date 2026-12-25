**宣称：本文没有任何动态规划和长链剖分，只有暴力维护数据结构。**

## 正文

首先不难发现合法情况只有“三头向日葵”。

具体的，只要存在一个点 $u$，满足 $\text{dis}(i,u)=\text{dis}(j,u)=\text{dis}(k,u)$，且 $i,j,k$ 分别处于 $u$ 的不同字树内。此时，$(i,j,k)$ 就是合法的。

那么考虑枚举 $u$，从这一步开始就进入暴力数据结构部分。容易发现并证明三个点至少有两个点在子树 $u$ 内，设 $u$ 的重儿子为 $ds_u$，显然此时必有至少一个点会在轻儿子子树内（因为只有一个重儿子）。

由经典的 dsu on tree 可知枚举所有轻儿子子树的点总复杂度是 $O(n\log n)$ 的，不妨假设目前枚举的是其中一个点 $j$，钦定还有一个点 $i$ 在重子树或点 $j$ 之前的轻子树，点 $k$ 在后面的轻子树或子树 $u$ 之外。对于每一个点维护一个线段树，第 $i$ 位表示子树 $u$ 内（目前）深度为 $i$ 的点有几个。最开始时，点 $u$ 处的线段树继承 $ds_u$ 处的线段树，此后枚举完每一个轻子树后将其所有点加入线段树，于是每次计算线段树中的就是重子树或之前的轻子树中的点，枚举点 $j$ 对应的方案数就是线段树第 $dep_j$ 位的数值。以上部分时间复杂度 $O(n\log^2n)$。



此时的还要计算 $k$ 的方案数，也就是要求距离点 $u$ 为 $x=\text{dis}(u,j)$ 且不在点 $j$ 所在以及之前的子树中点的个数。这可以用点分树维护，具体可以学习模板题，只是这里不用修改，因此可以配合 $O(1)$ 最近公共祖先实现 $O(\log n)$ 单次查询。由于 $j$ 在轻子树内，因此最大距离 $d\le \max_{v\in son_u,v\neq ds_u}sz_v\le \sum_{v\in son_u,v\neq ds_u}sz_v$，因此提前处理出所有距离的点对数量可以做到 $O(n\log^2 n)$。之后跑子树之前就将该子树内的点扣掉（直接遍历整个子树），具体可以参考代码。

在求距离时一定要使用 $O(1)$ 求最近公共祖先，否则时间复杂度会退化为 $O(n\log^3 n)$。

总时间复杂度 $O(n\log^2 n)$，空间复杂度 $O(n\log n)$。但实际线段树可能可以用线性数据结构代替，可以使复杂度更优。

:::success[AC Code]
```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;

const int N = 1e5 + 5;

int n;
vector <int> g[N] , G[N];
namespace LCA
{
	const int M = 17;
	int lg[N] , f[N][M + 1] , fa[N] , dep[N] , dfn[N] , cc;
	int cmp (int x , int y) {return (dep[x] < dep[y] ? x : y);}
	void dfs (int u)
	{
		f[dfn[u] = ++ cc][0] = u , dep[u] = dep[fa[u]] + 1;
		for (int v : g[u]) if (v != fa[u]) fa[v] = u , dfs (v);
	}
	int get (int l , int r)
	{
		int Log = lg[r - l + 1];
		return cmp (f[l][Log] , f[r - (1 << Log) + 1][Log]);
	}
	int lca (int u , int v)
	{
		if (u == v) return u;
		if ((u = dfn[u]) > (v = dfn[v])) swap (u , v);
		return fa[get (u + 1 , v)];
	}
	int dis (int u , int v)
	{
		return dep[u] + dep[v] - 2 * dep[lca (u , v)];
	}
	void init ()
	{
		lg[0] = -1;
		for (int i = 1;i < n;i ++)
			lg[i] = lg[i >> 1] + 1;
		dfs (1);
		for (int i = 1;i <= M;i ++)
			for (int u = 1;u + (1 << i) - 1 <= n;u ++)
				f[u][i] = cmp (f[u][i - 1] , f[u + (1 << i - 1)][i - 1]);
	}
}
const int M = 4e6;
struct Seg
{
	int idx = 0 , sum[M] , ls[M] , rs[M];
	void create (int &p)
	{
		p = ++ idx;
		ls[p] = rs[p] = sum[p] = 0;
	}
	void push_up (int p)
	{
		sum[p] = sum[ls[p]] + sum[rs[p]];
	}
	void upd (int &p , int ps , int s = 1 , int t = n)
	{
		if (!p) create (p);
		if (s == t)
		{
			sum[p] ++;
			return ;
		}
		int mid = s + t >> 1;
		if (mid >= ps) upd (ls[p] , ps , s , mid);
		else upd (rs[p] , ps , mid + 1 , t);
		push_up (p);
	}
	int qry (int p , int ps , int s = 1 , int t = n)
	{
		if (!p) return 0;
		if (s == t) return sum[p];
		int mid = s + t >> 1;
		if (mid >= ps) return qry (ls[p] , ps , s , mid);
		return qry (rs[p] , ps , mid + 1 , t);
	}
} T;
int rt2 , rt[N] , ds[N] , sz[N] , cnt[N] , mdep[N] , dfa[N];
int SZ[N] , W[N] , RT , _;
bool VIS[N];
void GRT (int u , int fa)
{
	if (VIS[u])
	{
		SZ[u] = 0;
		return ;
	}
	W[u] = 0 , SZ[u] = 1;
	for (int v : g[u]) if (v != fa)
	{
		GRT (v , u);
		SZ[u] += SZ[v];
		W[u] = max (W[u] , SZ[v]);
	}
	W[u] = max (W[u] , _ - SZ[u]);
	if (W[u] <= _ / 2) RT = u;
}
void divide (int u , int fa)
{
	if (_ == 1)
	{
		dfa[u] = fa;
		G[fa].push_back (u);
		return ;
	}
	RT = 0;
	GRT (u , 0);
	u = RT;
	dfa[u] = fa;
	G[fa].push_back (u);
	VIS[u] = 1;
	int Sz = _;
	for (int v : g[u]) if (!VIS[v]) _ = Sz - W[v] , divide (v , u);
}
int mxd;
void dfs1 (int u , int fa)
{
	sz[u] = 1;
	for (int v : g[u]) if (v != fa)
	{
		dfs1 (v , u);
		mdep[u] = max (mdep[u] , mdep[v] + 1);
		if (sz[ds[u]] < sz[v]) ds[u] = v;
		sz[u] += sz[v];
	}
}
int Cnt[N];
vector <int> S[N] , S_[N];
int ans = 0;


int Get (int u , int x)
{
	if (x >= S[u].size ()) return 0;
	return S[u][x];
}
int Get_ (int u , int x)
{
	if (x >= S_[u].size ()) return 0;
	return S_[u][x];
}
int Count (int u , int x)
{
	int p = u , sum = Get (u , x);
	while (dfa[p])
	{
		int q = p;
		p = dfa[p];
		int d = LCA::dis (u , p);
		if (d <= x) sum += Get (p , x - d) - Get_ (q , x - d);
	}
	return sum;
}

// 核心代码 
////////////// 
void calc (int u , int fa , int dep , int Rt , int dis)
{
	ans += Cnt[dis] * T.qry (rt[Rt] , dep);
	for (int v : g[u]) if (v != fa) calc (v , u , dep + 1 , Rt , dis + 1);
}
void dfs3 (int u , int fa , int dis)
{
	Cnt[dis] --;
	for (int v : g[u]) if (v != fa) dfs3 (v , u , dis + 1); 
}
void dfs2 (int u , int fa , int dep , int Rt)
{
	T.upd (rt[Rt] , dep);
	for (int v : g[u]) if (v != fa) dfs2 (v , u , dep + 1 , Rt); 
}
void dfs (int u , int fa , int dep)
{
	int md = 0;
	for (int v : g[u]) if (v != fa)
	{
		dfs (v , u , dep + 1);
		if (v != ds[u]) md = max (md , mdep[v] + 1);
	}
	rt[u] = rt[ds[u]];
	for (int i = 1;i <= md;i ++) Cnt[i] = Count (u , i) - T.qry (rt[u] , dep + i);
	for (int v : g[u]) if (v != fa && v != ds[u])
	{
		dfs3 (v , u , 1);
		calc (v , u , dep + 1 , u , 1);
		dfs2 (v , u , dep + 1 , u);
	}
	T.upd (rt[u] , dep);
}
////////////// 

void Dfs (int u)
{
	SZ[u] = 1;
	for (int v : G[u])
	{
		Dfs (v);
		SZ[u] += SZ[v];
	}
	S[u].resize (SZ[u] + 2);
	S_[u].resize (SZ[u] + 2);
}
signed main ()
{
	T.ls[0] = T.rs[0] = T.sum[0] = 0;
	ios::sync_with_stdio (0);
	cin.tie (0) , cout.tie (0);
	cin >> n;
	for (int i = 1;i < n;i ++)
	{
		int u , v;
		cin >> u >> v;
		g[u].push_back (v);
		g[v].push_back (u);
	}
	LCA::init ();
	_ = n;
	divide (1 , 0);
	dfs1 (1 , 0);
	Dfs (G[0][0]);
	for (int i = 1;i <= n;i ++)
	{
		int p = i;
		while (p)
		{
			S[p][LCA::dis (i , p)] ++;
			if (dfa[p]) S_[p][LCA::dis (i , dfa[p])] ++;
			p = dfa[p];
		}
	}
	dfs (1 , 0 , 1);
	cout << ans;
	return 0;
}
```
