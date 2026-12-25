## 题意

给定一棵树，$q$ 次询问，每次给出 $u,v$，求有多少连通块满足至少有一个点在 $u,v$ 的路径上。

## 分析

设 $w=\operatorname{LCA}(u,v)$。考察合法连通块深度最小的那个节点。这个节点可能在 $u,v$ 路径上，也有可能是 $w$ 的祖先。我们分开讨论两种情况。

如果在 $u,v$ 路径上，我们可以预处理 $f_u$ 表示 $u$ 子树内包含 $u$ 的连通块有多少种。转移考虑每个儿子所在连通块选不选即可。

$$f_u=\prod_{v\in\operatorname{son}(u)}(f_v+1)$$

那么在 $u,v$ 路径上的情况方案数即为路径上所有的点 $x$ 的 $f_x$ 之和。可以树上前缀和。

对于第二种情况，本质就是包含 $w$ 的连通块数量。这个可以换根 DP 解决。设 $h_u$ 为 $u$ 子树外包含 $u$ 的连通块数量，$p$ 是 $u$ 的父亲。

$$h_u=h_p\frac{f_p}{f_u+1}+1$$

实际逆元会被卡，需要前后缀合并。

:::info[什么是前后缀合并？]
有时候会出现除数是模数的倍数，导致不存在逆元的问题。我们采取下面的方法：

对于数列 $a_1,a_2,\dots,a_n$，显然有

$$\frac{\prod\limits_{i=1}^na_i}{a_k}=\left(\prod_{i=1}^{k-1}a_i\right)\left(\prod_{i=k+1}^na_i\right)$$

因此预处理前缀积后缀积即可避免逆元。
:::

实际上，这里采用计数子树外连通块数而非直接计数总数，就是因为直接计数总数无法前后缀合并。

第二种情况的答案即为 $f_wh_w$。

两种情况加起来就是答案。注意不要把 $w$ 处的答案算重（当 $w$ 是连通块中深度最小的点时可能会在两种情况都被计入）。

时间复杂度取决于 LCA 的求法。例如使用 DFS 序就是 $\mathcal O(n\log n+q)$。

```cpp
#include <bits/stdc++.h>
using namespace std;
const int N = 1e5 + 1, mod = 998244353;
int T;
int n, q;
vector<int> g[N];
vector<int> pre[N], suf[N];
long long f[N], sum[N], h[N];
int dep[N], fa[N], mn[17][N], dfn[N], dfc;
void DFS1(int u, int pa)
{
	fa[u] = pa;
	dep[u] = dep[pa] + 1;
	dfn[u] = ++dfc;
	f[u] = 1;
	for (int v: g[u])
	{
		if (v == pa)
		{
			pre[u].push_back(f[u]);
			continue;
		}
		DFS1(v, u);
		f[u] = f[u] * (f[v] + 1) % mod;
		pre[u].push_back(f[u]);
	}
	suf[u].resize(g[u].size());
	for (int i = int(g[u].size()) - 1, mul = 1; ~i; i--)
	{
		int v = g[u][i];
		if (v == pa)
		{
			suf[u][i] = mul;
			continue;
		}
		mul = mul * (f[v] + 1) % mod;
		suf[u][i] = mul;
	}
}
void DFS2(int u, int pa)
{
	sum[u] = (f[u] + sum[pa]) % mod;
	for (int i = 0; i < g[u].size(); i++)
	{
		int v = g[u][i];
		if (v == pa) continue;
		h[v] = (h[u] * (i ? pre[u][i - 1] : 1) % mod * (i + 1 < g[u].size() ? suf[u][i + 1] : 1) + 1) % mod;
		DFS2(v, u);
	}
}
int mini(int i, int j)
{
	return dep[i] < dep[j] ? i : j;
}
void STinit()
{
	for (int i = 1; i <= n; i++)
		mn[0][dfn[i]] = i;
	for (int k = 1; 1 << k <= n; k++)
		for (int i = 1; i + (1 << k) - 1 <= n; i++)
			mn[k][i] = mini(mn[k - 1][i], mn[k - 1][i + (1 << k - 1)]);
}
int Query(int l, int r)
{
	int k = __lg(r - l + 1);
	return mini(mn[k][l], mn[k][r - (1 << k) + 1]);
}
int LCA(int u, int v)
{
	if (u == v) return u;
	if (dfn[u] > dfn[v]) swap(u, v);
	return fa[Query(dfn[u] + 1, dfn[v])];
}
int main()
{
	cin >> T;
	while (T--)
	{
		for (int i = 1; i <= n; i++)
		{
			g[i].clear();
			pre[i].clear();
		}
		dfc = 0;
		cin >> n >> q;
		for (int i = 2, u; i <= n; i++)
		{
			cin >> u;
			g[i].push_back(u);
			g[u].push_back(i);
		}
		DFS1(1, 0);
		h[1] = 1;
		DFS2(1, 0);
		STinit();
		while (q--)
		{
			int u, v, w;
			cin >> u >> v;
			w = LCA(u, v);
			cout << (sum[u] + sum[v] - sum[w] * 2 % mod + mod + f[w] * h[w]) % mod << endl;
		}
	}
	return 0;
}
```
