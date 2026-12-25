因为只有 $3$ 次操作，不妨枚举第一次选点 $u$，模拟剩余两次操作 $v,w$。

简单分析可以发现，如果 $v$ 选在了 $u$ 的 $v_k$ 子树中就会先给 Cherry 带来 $n-siz_{v_k}$ 的贡献，之后在 $v_k$ 子树中分析，不难发现 $w$ 要么选择 $v$ 的父节点把子树断掉来获得 $siz_{v_k}-siz_v$ 的贡献，要么选择 $v$ 在子树方向的重儿子 $mx_v$ 以获得 $mx_v$ 的贡献，因此选择好 $v$ 之后加上的贡献值是 $\max(siz_{v_k}-siz_v,mx_v)$。$v$ 会选择让贡献最小化，因此 $u$ 点的答案就是 $\min\limits_{v_k}\set{n-siz_{v_k}+\min\limits_{v\in\mathrm{subtree}(v_k)} \max(siz_{v_k}-siz_v,mx_v)}$。

考虑这坨式子怎么处理，一个很弱智的想法就是直接上点分治解决，其实也能做，但是细节巨多而且复杂度不优秀。先翻译一步，思考 $\min\limits_{v\in\mathrm{subtree}(v_k)} \max(siz_{v_k}-siz_v,mx_v)$ 的意义，发现 $v$ 取的就是“剥离掉这个点之后最大子树大小最小的点”，那不就是这个子树 $\mathrm{subtree}(v_k)$ 的重心吗？定根后，问题被转化成：

> 对每个点 $u$ 求其每个子树以及其子树补的重心的最大子树大小。

这个是 [[CSP-S 2019] 树的重心](https://www.luogu.com.cn/problem/P5666)，没有追忆到，复习一下这个经典问题。关于重心有以下性质：

- 所有 $2siz\ge m$ 的点构成一条根链，重心是这条链上深度最深的节点。证明：一定不会分叉，否则两个子树大小加起来超过 $m$，对于最深的点其儿子子树大小都不超过 $\frac{m}{2}$。

- 以任意 dfn 序标号，取 dfn 序的第 $\lceil\frac{m}{2}\rceil$ 个点，那么重心一定是这个点的祖先。证明：考虑重心子树对应的 dfn 区间，重心子树大小 $>\frac{m}{2}$，故一定跨过 dfn 序中点。

那么我们找到 dfn 序中间的点 $w$，则重心 $g$ 一定在 $\mathrm{rt}\leadsto w$ 的路径上，同时是满足 $2siz\ge m$ 的最深的点。因此我们从 $w$ 往上倍增跳，找到最深的、满足 $2siz\ge m$ 的点即可。

对应到原问题，子树或子树补的 dfn 序体现为连续区间或前后缀的并，容易找到中间点。对子树补部分，求出剖去 $u$ 子树后的子树大小可以在 dfn 序上计算，在找到 $g$ 后计算最大子树大小只需要维护一个最大和次大子树大小即可，这样子树和子树补的求解都能做到 $O(\log n)$，总时间复杂度 $O(n\log n)$。

:::success[代码]
```cpp
#include <bits/stdc++.h>
#define psb push_back
#define SZ(vec) ((int)vec.size())

using namespace std;

template<class T>void Min(T &x,T y) { if (y<x) x=y; }
template<class T>void Max(T &x,T y) { if (y>x) x=y; }
const int N = 100005, LOGN=17;
int n; vector<int> G[N];

int dfn[N], ti, to[N], L[N], R[N], fa[LOGN][N];
int sz[N], mx[N], mxid[N], mx2[N]; int dep[N];
void Dfs(int u,int fat)
{
	to[dfn[u]=++ti]=u; L[u]=ti; sz[u]=1; fa[0][u]=fat; dep[u]=dep[fat]+1;
	for (int k=1;k<=__lg(n);k++) fa[k][u]=fa[k-1][fa[k-1][u]];
	for (int v : G[u]) 
	{
		if (v==fat) continue;
		Dfs(v,u); sz[u]+=sz[v];
		if (sz[v] > mx[u]) mx2[u]=mx[u],mx[u]=sz[v],mxid[u]=v;
		else if (sz[v] > mx2[u]) mx2[u]=sz[v];
	}
	R[u]=ti;
}
bool in(int u,int v) { return L[u]<=L[v] && R[v]<=R[u]; }

int main()
{
	ios::sync_with_stdio(false);
	cin.tie(0),cout.tie(0);
	
	cin >> n; 
	for (int i=1;i<n;i++)
	{
		int u,v; cin >> u >> v;
		G[u].psb(v), G[v].psb(u);
	}
	Dfs(1,0); sz[0]=1e9; int ans=0;
	for (int u=1;u<=n;u++)
	{
		int res=1e9;
		for (int v : G[u])
		{
			if (v!=fa[0][u])
			{
				int w=to[(L[v]+R[v])>>1];
				for (int k=__lg(n);~k;k--) if (2*sz[fa[k][w]]<sz[v]) w=fa[k][w];
				if (2*sz[w]<sz[v]) w = fa[0][w]; 
				Min(res,max(sz[v]-sz[w],mx[w])+n-sz[v]);
			}
			else
			{
				// [1,L[u]-1], [R[u]+1,n]
				int len=(L[u]-1+n-R[u]+1)/2;
				int w=(L[u]-1>=len ? to[len] : to[R[u]+len-(L[u]-1)]);
				auto getsiz = [&](int v) -> int { return sz[v] + (in(v,u) ? -sz[u] : 0); }; 
				for (int k=__lg(n);~k;k--) if (2*getsiz(fa[k][w])<n-sz[u]) w=fa[k][w];
				if (2*getsiz(w)<n-sz[u]) w = fa[0][w];
				if (!in(w,u)) Min(res,max(mx[w],n-sz[u]-sz[w])+sz[u]);
				else 
				{
					int son=u;
					for (int k=__lg(n);~k;k--) if (dep[fa[k][son]]>dep[w]) son=fa[k][son];
					Min(res,max(n-sz[w],son==mxid[w] ? mx2[w] : mx[w])+sz[u]);  
				}
			}
		}
		Max(ans,res);
	}
	cout << ans << "\n";
		
	return 0;
}
```
:::
