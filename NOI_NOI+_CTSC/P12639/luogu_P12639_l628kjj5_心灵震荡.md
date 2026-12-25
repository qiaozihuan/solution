转化一下，是给一个有向图，满足每条边变成无向边之后会得到一颗树。求这个图的拓扑序数量。

首先有一个结论：一棵外向树的拓扑序数量是 $\displaystyle \frac{n!}{\prod siz_u}$。

这个结论本身并不关键，但重要的是思考这个结论的过程：总方案数是 $n!$，必须要满足根在所有子孙的拓扑序之前，于是根不在第一位就不合法。所以方案数就是 $\frac{n!}{n}$，然后就不用考虑这个根，递归地向子树处理，最终得出上式。所以给若干个连通块加上根产生的贡献系数就是 $(siz)^{-1}$。

套路地容斥，钦定一个集合 $S$ 中的内向边变成外向，剩下的**随意**，容斥系数显然是 $(-1)^{|S|}$。

随意的意思是，可以内向也可以外向。我们可以惊人地发现这条边两侧的部分竟然无关了，可以直接用组合系数乘起来。

考虑 DP，记 $f_{i, j, k}$ 表示 $i$ 子树内钦定了 $j$ 个点，$i$ 所在连通块大小为 $k$ 的贡献和。这样直接做是 $O(n^3)$ 的，不太可爱。

由于我们最后求的答案是 $\sum f_{\text{root}, j, k} (-1)^j$，第二维除了奇偶性决定容斥系数以外没有其他用处。于是记 $f_{i, 0/1, k}$ 表示 $i$ 子树内钦定了偶数/奇数个点，$i$ 所在连通块大小为 $k$ 的，带容斥系数的贡献之和。

转移是一个树上背包。

```cpp
#include <bits/stdc++.h>
using namespace std;

#define int long long
const int N = 3005, mod = 1e9 + 7;

int n, u, v, head[N], tot, f[N][2][N], g[2][N], siz[N], fac[N], ifac[N], inv[N];
char c;

inline int ksm(int x, int y)
{
	int res = 1;
	while(y)
	{
		if(y & 1) res = res * x % mod;
		y >>= 1, x = x * x % mod;
	}
	return res;
}

inline int C(int x, int y)
{
	return fac[x] * ifac[y] % mod * ifac[x - y] % mod;
}

struct edge
{
	int to, nxt, val;
} e[N << 1];

void addedge(int u, int v, int o)
{
	e[++tot] = {v, head[u], o};
	head[u] = tot;
}

void dfs(int u, int fa)
{
	siz[u] = 1, f[u][0][1] = 1;
	for(int i = head[u]; i; i = e[i].nxt)
	{
		int v = e[i].to, w = e[i].val;
		if(v == fa) continue;
		dfs(v, u);
		int tc = C(siz[u] + siz[v], siz[u]);
		if(w == 0)
		{
			for(int j = 0; j <= 1; j++)
			for(int k = 1; k <= siz[v]; k++)
			for(int k2 = 1; k2 <= siz[u]; k2++)
			{
				g[j][k2] += f[v][0][k] * f[u][j][k2] % mod * tc % mod, g[j][k2] %= mod;
				g[j][k2] += f[v][1][k] * f[u][j ^ 1][k2] % mod * tc % mod, g[j][k2] %= mod;
				
				g[j][k + k2] += -f[v][0][k] % mod * f[u][j ^ 1][k2] % mod * tc % mod, g[j][k + k2] %= mod;
				g[j][k + k2] += -f[v][1][k] % mod * f[u][j][k2] % mod * tc % mod, g[j][k + k2] %= mod;
			}
		}
		else
		{
			
			for(int j = 0; j <= 1; j++)
			for(int k = 1; k <= siz[v]; k++)
			for(int k2 = 1; k2 <= siz[u]; k2++)
			{				
				g[j][k + k2] += f[v][0][k] % mod * f[u][j][k2] % mod * tc % mod, g[j][k + k2] %= mod;
				g[j][k + k2] += f[v][1][k] % mod * f[u][j ^ 1][k2] % mod * tc % mod, g[j][k + k2] %= mod;
			}
		}
		
		siz[u] += siz[v];	
		for(int j = 0; j <= 1; j++)
		for(int k2 = 0; k2 <= siz[u]; k2++)
			f[u][j][k2] = g[j][k2] % mod, g[j][k2] = 0;
	}
	for(int j = 0; j <= 1; j++)
	for(int k2 = 1; k2 <= siz[u]; k2++)
		f[u][j][k2] *= inv[k2], f[u][j][k2] %= mod;
	return;
}

void solve()
{
	cin >> n;
	tot = 0;
	for(int i = 1; i <= n; i++) head[i] = siz[i] = 0;
	for(int i = 1; i <= n; i++) 
	for(int j = 0; j <= 1; j++)
	for(int k = 0; k <= n; k++)
		f[i][j][k] = 0;
	for(int j = 0; j <= 1; j++)
	for(int k = 0; k <= n; k++)
		g[j][k] = 0;
	for(int i = 1; i < n; i++)
	{
		cin >> u >> c; int v = i + 1;
		if(c == '>') swap(u, v);
		addedge(u, v, 1); // 1：叶向
		addedge(v, u, 0);
	}
	dfs(1, 0);
	int ans = 0;
	for(int k2 = 1; k2 <= n; k2++)	
		ans += (f[1][0][k2] + f[1][1][k2]) % mod, ans %= mod;
	cout << (ans + mod) % mod << '\n';
	return;
}

signed main()
{
	ios :: sync_with_stdio(false);
	cin.tie(0), cout.tie(0);
	fac[0] = 1;
	for(int i = 1; i <= 3000; i++) fac[i] = fac[i - 1] * i % mod;
	ifac[3000] = ksm(fac[3000], mod - 2);
	for(int i = 3000; i >= 1; i--) ifac[i - 1] = ifac[i] * i % mod;
	inv[0] = 1;
	for(int i = 1; i <= 3000; i++) inv[i] = fac[i - 1] * ifac[i] % mod;
	solve();
	return 0;
}
```
