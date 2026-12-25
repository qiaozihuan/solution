[题目传送门](https://www.luogu.com.cn/problem/P14780)
## 思路
首先考虑一种朴素的树形 DP。暴力枚举每一个点并将其钦定为根，那么设 $dp_{u, i}$ 代表在 $u$ 子树内选了 $i$ 个点的方案数，当然需要满足题目的要求。转移是容易的，因为这就是一个树上背包，依次枚举 $u$ 的每一棵子树选了几个点，然后转移。当然，还需要 $dp_{u, 1} \leftarrow dp_{u, 1} + 1$，因为我们还可以只选 $u$ 这个点。实现优秀的话可以做到 $\mathcal{O}(n^3)$。

然后考虑怎么优化。我们发现，瓶颈在于枚举每一个作为根的点。所以考虑换根 DP。换根 DP 实际上就是一个回退背包，每次从 $dp_u$ 转移到 $dp_v$ 的时候（$v \in \operatorname{son}(u)$），将 $v$ 对 $u$ 的贡献减去，再将 $u$ 对 $v$ 的贡献加上，这样就可以得到以 $v$ 为根的答案。这样可以做到 $\mathcal{O}(Dn^2)$，这里 $D \le 36$，为直径长度。

::::info[时间复杂度分析]
为什么是 $\mathcal{O}(Dn^2)$ 呢？

首先我们需要先找一个点并做一次树形 DP。这是 $\mathcal{O}(n^2)$ 的。我们考虑树上背包的过程。当枚举到 $u$ 的一个儿子 $v$ 时，有两类点：一类是 $v$ 左边那些已经被处理的点，一类是 $v$ 子树内的点。这两类点中分别选一个的方案数就是这次循环的计算次数。我们发现，对于一个点对 $(a, b)$，只会在 $\operatorname{lca}(a, b)$ 的位置被统计一次。所以这部分的时间复杂度就是点对的数量，即 $\mathcal{O}(n^2)$。

然后我们需要分析换根 DP 的复杂度。实际上，换根的时候，我们对 $u \to v$ 这一条边进行处理。具体的，从 $u$ 向 $v$ 进行一次换根的代价为 $sz_v (n - sz_v)$。而有一个等式：
$$
\sum_v sz_v (n - sz_v) = \sum_{u \neq v} \operatorname{dist}(u, v)
$$
这里 $\operatorname{dist}(u, v)$ 为 $u, v$ 在树上的简单路径的边数。为什么这是对的呢？实际上，左边的式子求的就是每一条边被经过多少次的总和。由于题目限制直径 $D \le 36$，而 $\operatorname{dist}(u, v) \le D$，所以 $\sum \limits_{u \neq v} \operatorname{dist}(u, v) \le Dn^2$，所以总时间复杂度为 $\mathcal{O}(Dn^2)$。
::::

---
但是实际上这道题还有更优秀的，不依赖直径长度的做法。这里参考了 @[complexor](https://www.luogu.com.cn/user/368995) 的题解。

我们先不考虑首都在哪里，只考虑当前选的次级城市。令选的次级城市的集合为 $S$。如果存在两个点 $x, y \in S$，且 $x, y$ 相邻，那么一定不合法，因为无论首都在哪里，这两个点都有祖先后代关系。同时，如果存在 $x, y, z \in S$，且 $y$ 在 $x \to z$ 的简单路径上，那也不合法，因为 $x, y$ 或 $y, z$ 中一定有一对被份到首都的一侧，且有祖先后代关系。

否则，我们能够证明一定存在一个点满足它可以作为首都。我们考虑钦定 $1$ 为根。如果在这种情况下，$S$ 中所有点均没有祖先后代关系，那么 $1$ 就是一个合法的根。否则，对于一个 $u \in S$，满足 $v$ 是 $u$ 的子节点，且 $v$ 子树中还存在处于 $S$ 中的点（这里我们指定一个点 $x$）。我们发现，$u$ 子树外一定没有属于 $S$ 的点，否则这个点到 $x$ 的路径上一定有 $u$。而 $u$ 子树内的任意点 $p, q$ 也不能有祖先后代关系，否则 $p$ 到 $u$ 的路径上一定有 $q$（这里钦定 $p$ 比 $q$ 深）。

那么所以，能作为首都的点有 $n - \sum \limits_{u \in S} sz'_u$ 个，也就是那些不在任何一个 $u \in S$ 的 $u$ 的子树中的点，其中 $sz'_u$ 是以 $v$ 为根的时候，$u$ 子树的大小。

现在钦定以 $1$ 为根。设 $dp_{u, i}$ 代表在以 $u$ 为根的子树中选出 $i$ 个的方案数。由于上述的式子还需要 $\sum sz_u$，所以再设 $f_{u, i}$ 代表这些方案数的 $\sum sz_u$ 之和。考虑怎么转移。$dp$ 的转移就是一个树上背包，直接 $dp_{u, i + j} \leftarrow dp_{u, i} \times dp_{v, j}$ 即可，这里 $dp_{u, i}$ 是更新 $v$ 之前的值。而对于 $f$ 的转移。我们考虑还是套用树上背包的思路。假设之前已经处理的点所选的集合为 $S_1$，$v$ 子树内选的集合为 $S_2$，那么如果令 $w(S)$ 代表选的集合为 $S$ 时，$\sum \limits_{u \in S} sz_u$ 的值的话，那我们需要求出 $\sum \limits_{S_1, S_2} (w(S_1) + w(S_2)) = \sum \limits_{S_1} w(S_1) + \sum \limits_{S_2} w(S_2)$。所以我们可以将这两个部分的贡献分开考虑。以 $S_1$ 为例，任意一个 $S_1$ 都能与所有 $S_2$ 得到 $w(S_1)$ 的贡献，而对于 $S_2$ 同理。所以 $f_{u, i + j} \leftarrow f_{u, i} \times dp_{v, j} + dp_{u, i} \times f_{v, j}$。

那么我们就可以在 $\mathcal{O}(n^2)$ 的复杂度内得出以 $1$ 为根的 $dp, f$ 的值。然后当首都是 $1$ 时，就好算了，方案数就是 $n \times dp_{1, i} - f_{1, i}$，这里一共选了 $i + 1$ 个点（$i$ 个刺激城市和 $1$ 个首都（编号为 $1$））。

但是首都不一定是 $1$，还可以是其他点。所以我们还需要考虑这些点的贡献怎么算。考虑这第二种方案是怎么构成的。实际上，$S = \{u\} \cup T$，如果令 $v$ 是 $u$ 的一个儿子，那么需要保证 $T$ 中的所有点都在 $v$ 的子树内，且 $v$ 是从 $u$ 走到 $T$ 中的点所经过的第一个点。同时，我们还需要保证 $T$ 中所有点互相都没有祖先后代关系。我们发现，选 $T$ 的方案数恰好就是 $dp_v$。这样，如果我们以 $v$ 为根，那么 $u$ 在其中一侧，$T$ 中的所有点在另一侧，这样满足条件，因为 $T$ 的前提条件。那么我们可以用 $n - \sum \limits_{x \in S} sz'_x$ 来算出首都的数量。但是这里需要注意，$sz'_x$ 并不是以 $1$ 为根时的值，而是以 $v$ 为根时的值。我们发现，对于 $u$，$sz'_u = n - sz_v$。而对于 $y \in T$，$sz'_y = sz_y$。所以这里的贡献就是：
$$
\sum_{T}(n - (\sum_{y \in T} sz_y + n - sz_v)) = sz_v \times dp_{v, i} - f_{v, i}
$$
当然，这一部分选了 $i + 2$ 个点，因为除了 $T$ 中的 $i$ 个点，还有一个首都和次要城市 $u$。这样时间复杂度就是 $\mathcal{O}(n^2)$。
## 代码
### $\mathcal{O}(Dn^2)$：
```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;

const int N = 3005, mod = 1e9 + 7;

int n;
int sz[N], dp[N][N], ans[N];
vector<int> tr[N];

void init()
{
	for (int i = 1; i <= n; i++)
		for (int j = 0; j <= sz[i]; j++)
			dp[i][j] = 0;
}

void dfs(int u, int fa)
{
	sz[u] = dp[u][0] = 1;
	for (int v : tr[u])
	{
		if (v == fa) continue;
		dfs(v, u);
		for (int i = sz[u]; i >= 0; i--)
			for (int j = 1; j <= sz[v]; j++)
				dp[u][i + j] = (dp[u][i + j] + dp[u][i] * dp[v][j] % mod) % mod;
		sz[u] += sz[v];
	}
	if (u != 1) dp[u][1]++;
}

void dfs2(int u, int fa)
{
	for (int i = 0; i < n; i++)
		ans[i + 1] = (ans[i + 1] + dp[u][i]) % mod;
	for (int v : tr[u])
	{
		if (v == fa) continue;
		sz[u] -= sz[v];
		for (int i = 1; i <= sz[u]; i++)
			for (int j = 1; j <= min(i, sz[v]); j++)
				dp[u][i] = ((dp[u][i] - dp[u][i - j] * dp[v][j] % mod) % mod + mod) % mod;
		dp[u][1]++, dp[v][1]--;
		for (int i = sz[v]; i >= 0; i--)
			for (int j = 1; j <= sz[u]; j++)
				dp[v][i + j] = (dp[v][i + j] + dp[v][i] * dp[u][j] % mod) % mod;
		sz[v] += sz[u];
		dfs2(v, u);
		sz[v] -= sz[u];
		for (int i = 0; i <= sz[v]; i++)
			for (int j = 1; j <= sz[u]; j++)
				dp[v][i + j] = ((dp[v][i + j] - dp[v][i] * dp[u][j] % mod) % mod + mod) % mod;
		dp[v][1]++, dp[u][1]--;
		for (int i = sz[u]; i; i--)
			for (int j = 1; j <= min(i, sz[v]); j++)
				dp[u][i] = (dp[u][i] + dp[u][i - j] * dp[v][j] % mod) % mod;
		sz[u] += sz[v];
	}
}

signed main()
{
	scanf("%lld", &n);
	for (int i = 1, u, v; i < n; i++)
	{
		scanf("%lld%lld", &u, &v);
		tr[u].push_back(v);
		tr[v].push_back(u);
	}
	dfs(1, 0);
	dfs2(1, 0);
	for (int i = 1; i <= n; i++)
	{
		ans[i] = (ans[i] % mod + mod) % mod;
		printf("%lld ", ans[i]);
	}
	return 0;
}
```
### $\mathcal{O}(n^2)$：
```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;

const int N = 3005, mod = 1e9 + 7;

int n;
int sz[N], dp[N][N], f[N][N], tmpdp[N], tmpf[N], dep[N], ans[N];
vector<int> tr[N];

void dfs(int u, int fa)
{
	sz[u] = dp[u][0] = 1, dep[u] = dep[fa] + 1;
	for (int v : tr[u])
	{
		if (v == fa) continue;
		dfs(v, u);
		for (int i = 0; i <= sz[u]; i++) tmpdp[i] = dp[u][i];
		for (int i = 0; i <= sz[u]; i++) tmpf[i] = f[u][i];
		for (int i = 0; i <= sz[u]; i++)
			for (int j = 1; j <= sz[v]; j++)
				dp[u][i + j] = (dp[u][i + j] + tmpdp[i] * dp[v][j] % mod) % mod;
		for (int i = 0; i <= sz[u]; i++)
			for (int j = 1; j <= sz[v]; j++)
				f[u][i + j] = (f[u][i + j] + (tmpf[i] * dp[v][j] % mod) + (tmpdp[i] * f[v][j] % mod)) % mod;
		sz[u] += sz[v];
	}
	dp[u][1] = (dp[u][1] + 1) % mod;
	f[u][1] = (f[u][1] + sz[u]) % mod;
}

signed main()
{
	scanf("%lld", &n);
	for (int i = 1, u, v; i < n; i++)
	{
		scanf("%lld%lld", &u, &v);
		tr[u].push_back(v);
		tr[v].push_back(u);
	}
	dfs(1, 0);
	ans[1] = n, ans[2] = n * (n - 1) % mod;
	for (int i = 2; i < n; i++)
		ans[i + 1] = (ans[i + 1] + ((n * dp[1][i] - f[1][i]) % mod + mod) % mod) % mod;
	for (int u = 1; u <= n; u++)
	{
		for (int v : tr[u])
		{
			if (dep[v] < dep[u]) continue;
			for (int i = 1; i <= sz[v]; i++)
				ans[i + 2] = (ans[i + 2] + ((dp[v][i] * sz[v] - f[v][i]) % mod + mod) % mod) % mod;
		}
	}
	for (int i = 1; i <= n; i++)
	{
		ans[i] = (ans[i] % mod + mod) % mod;
		printf("%lld ", ans[i]);
	}
	return 0;
}
```
