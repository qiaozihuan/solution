这么连边真有啥意义吗。

对于所有可以相邻的数连边，事实上可以发现所有边都是双向的。连出后可以发现图一定连通。

完美的序列事实上就是一条简单路径，好的三元组 $(x,y,z)$ 其实就是存在一条从 $z$ 出发的简单路径，使得 $x$ 到 $y$ 的所有简单路径都和这条路径有恰好一个交点。

那么对于固定的 $z$，哪些 $(x,y,z)$ 是好的呢？我们声称若 $x$ 到 $y$ 的路径有必经点，且存在一条 $z$ 出发的路径经过此必经点，且这条路径不与任意一条 $x$ 到 $y$ 路径在必经点外重合。证明是比较显然的，如果 $x$ 到 $y$ 的所有简单路径与 $z$ 开始的简单路径相交于至少两个点，则必然存在某条简单路径也经过至少两个点。

对图建立圆方树，则判定条件变为 $x$ 到 $y$ 路径上离 $z$ 最近的点为圆点。枚举这个最近点，然后枚举 $z$ 所在子树，做子树加，最后进行查询，直接差分维护 DFN 序即可。复杂度线性。建图若实现不精细则是 $O(n \log n)$ 的。

代码：


```cpp
#include <iostream>
#include <cstdio>
#include <algorithm>
#include <cmath>
#include <cstring>
#include <string>
#include <queue>
#include <stack>
#include <array>
#include <set>
#include <vector>
using namespace std;

using ll = long long;

constexpr int N = 6e5 + 5;

array<vector<int>, N> G, NG;
int n, w, nc;
array<int, N> dfn, low, ra;
int idx;
stack<int, vector<int>> st;
array<bool, N> vis;
array<int, N> sz, sum;
array<ll, N> cfs;
int dfnid;

inline void rangeadd(int l, int r, ll v)
{
	if (l > r) return;
	cfs[l] += v, cfs[r + 1] -= v;
}

inline void addedge(int u, int v)
{
	if (u < 0 || v < 0 || u > n || v > n) return;
	if (u ^ v)
	{
		G[u].emplace_back(v), G[v].emplace_back(u);
	}
}

void Init()
{
	for (int i = 0; i <= n; i++)
	{
		addedge(i, i / 3);
		if (i <= w && i % 3 != 0)
		{
			int x = i % 3;
			int len = ceil(log(i) / log(3));
			int ni = i / 3 + (int)pow(3, len - 1) * x;
			addedge(i, ni);
		}
	}
}

inline void tarjan(int u)
{
	dfn[u] = low[u] = ++idx;
	st.emplace(u);
	for (auto& j : G[u])
	{
		if (!dfn[j])
		{
			tarjan(j);
			low[u] = min(low[u], low[j]);
			if (low[j] == dfn[u])
			{
				nc++;
				for (int y = 0; y ^ j;)
				{
					y = st.top();
					st.pop();
					NG[nc].emplace_back(y), NG[y].emplace_back(nc);
				}
				NG[nc].emplace_back(u), NG[u].emplace_back(nc);
			}
		}
		else
		{
			low[u] = min(low[u], dfn[j]);
		}
	}
}

void dfs(int u, int fa)
{
	dfn[u] = dfnid++;
	ra[dfnid] = u;
	sz[u] = 1;
	sum[u] = (u <= n);
	for (auto& j : NG[u])
	{
		if (j == fa) continue;
		dfs(j, u);
		sz[u] += sz[j], sum[u] += sum[j];
	}
}

void dfs2(int u, int fa)
{
	ll totc = 2ll * (n + 1 - sum[u]) * sum[u];
	ll sp = 0ll;
	for (auto& j : NG[u])
	{
		if (j == fa) continue;
		dfs2(j, u);
		sp += sum[j];
	}
	if (u > n) return;
	for (auto& j : NG[u])
	{
		if (j == fa) continue;
		totc += 1ll * sum[j] * (sp - sum[j]);
	}
	totc += 2ll * (sum[u] - 1);
	rangeadd(dfn[u], dfn[u], totc);
	for (auto& j : NG[u])
	{
		if (j == fa) continue;
		ll npc = totc - 2ll * sum[j] * (n + 1 - sum[j]);
		rangeadd(dfn[j], dfn[j] + sz[j] - 1, npc);
	}
	totc -= 2ll * (n + 1 - sum[u]) * sum[u];
	rangeadd(0, dfn[u] - 1, totc);
	rangeadd(dfn[u] + sz[u], nc, totc);
}

int main()
{
	ios::sync_with_stdio(0), cin.tie(0);
	cin >> n >> w;
	Init();
	nc = n;
	tarjan(0);
	dfs(0, -1);
	dfs2(0, -1);
	for (int i = 1; i <= nc; i++)
	{
		cfs[i] += cfs[i - 1];
	}
	for (int i = 0; i <= n; i++)
	{
		cout << cfs[dfn[i]] << "\n";
	}
	return 0;
}
```
