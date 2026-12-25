高妙的容斥题。

考虑不同的连通块形态只有 $\operatorname{Bell}(10) = 115975$ 种，可以对每个连通块形态计算符合条件的图的数量。

我们钦定一个点集的划分 $P = \{S_1, S_2, \cdots, S_k\}$，要求 $S_i$ 内部无所谓，但不同的 $S_i, S_j$ 之间的点一定两两不连通。那么这相当于在不同连通块之间的边都不能选，剩下的随意。

设不能选的边集是 $E(P)$，我们把每张图 $G_i$ 的边集和 $E(P)$ 求交，然后用线性基计算异或和为 $\varnothing$ 的子集数 $f(P)$ 即可。

具体地，我们把所有值插进线性基，假设线性基大小为 $t$，这意味着我们将剩下的 $(s-t)$ 个元素的任意子集插入线性基，都会出现一个异或和为 $0$ 的集合。则异或和为 $\varnothing$ 的子集数量肯定是 $2^{s-t}$。

对一个图 $G$，记它的连通块集合为 $P'(G) = \{S'_1, S'_2, \cdots, S'_p\}$。那么一个钦定方案 $P = \{S_1, S_2, \cdots, S_k\}$ 会统计到这个图当且仅当把 $P$ 中的一些集合合并后可以得到 $P'$。例如对一个图有 $P'(G) = \{\{1, 2\}, \{3\}\}$，那 $P_1 = \{\{1, 2\}, \{3\}\}$ 和 $P_2 = \{\{1, 2, 3\}\}$ 都会统计它的贡献。这是一个集合分拆，相当于把 $p$ 个互不相同的元素放进 $k$ 个集合中，系数是第二类斯特林数。

记 $f_k$ 表示钦定 $k$ 个连通块的方案数，$g_k$ 表示恰好有 $k$ 个连通块的方案数。则答案为 $g_1$。

根据上面的观察，有

$$
f_k = \sum_{i=k}^n {i \brace k} g_i
$$

倒着考虑，有

$$
\begin{aligned}
f_n &= {n \brace n}g_n\\
f_{n-1} &= {n-1 \brace n-1}g_{n-1} + {n \brace n-1} g_n \\
f_{n-2} &= {n-2 \brace n-2}g_{n-2} + {n-1 \brace n-2} g_{n-1} + {n \brace n-2} g_{n} \\
\cdots
\end{aligned}
$$

可以简单地倒着解出所有 $g_i$。

```cpp
#include <bits/stdc++.h>
using namespace std;

#define int long long

int n, a[65], s, pw[65], S[11][11], f[11], c[11], p[10 * 9 / 2 + 5], siz, g[11];
string st[65];

inline void init()
{
	siz = 0;
	memset(p, 0, sizeof p);
	return;
}

void ins(int x)
{
	for(int i = n * (n - 1) / 2 - 1; i >= 0; i--)
	{
		if(!((x >> i) & 1)) continue;
		if(!p[i]) {p[i] = x, siz++; break;}
		x ^= p[i];
	}
	return;
}

int calc(int E)
{
	init();
	for(int i = 1; i <= s; i++)
		ins(a[i] & E);
	return pw[s - siz];
}

void dfs(int x, int lim)
{
	if(x == n + 1)
	{
		int o = 0, E = 0;
		for(int i = 1; i <= n; i++)
		for(int j = i + 1; j <= n; j++)
		{
			if(c[i] != c[j]) E |= (1ll << o);
			o++;
		}
		f[lim] += calc(E);
		return;
	}
	for(int i = 1; i <= lim; i++)
		c[x] = i, dfs(x + 1, lim);
	c[x] = lim + 1, dfs(x + 1, lim + 1);
	return;
}

signed main()
{
	ios :: sync_with_stdio(false);
	cin.tie(0), cout.tie(0);
	cin >> s;
	pw[0] = 1;
	for(int i = 0; i <= 10; i++)
	for(int j = 0; j <= i; j++)
	{
		if(j == 0) S[i][j] = (i == 0);
		else S[i][j] = S[i - 1][j - 1] + S[i - 1][j] * j;
	}
	for(int i = 1; i <= 60; i++)
		pw[i] = pw[i - 1] * 2ll;
	for(int i = 1; i <= s; i++) cin >> st[i];
	for(int i = 1; i <= 10; i++)
		if(i * (i - 1) / 2 == (int) st[1].size()) {n = i; break;}
	for(int i = 1; i <= s; i++)
	{
		int o = 0;
		for(auto c : st[i])
		{
			if(c == '1') a[i] |= (1ll << o);
			o++;
		}
	}
	dfs(1, 0);
	for(int i = n; i >= 1; i--)
	{
		g[i] = f[i];
		for(int j = i + 1; j <= n; j++) g[i] -= g[j] * S[j][i];
	}
	cout << g[1];
	return 0;
}
```
