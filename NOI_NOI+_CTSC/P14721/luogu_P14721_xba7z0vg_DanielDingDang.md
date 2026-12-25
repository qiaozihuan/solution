一个显然充分的条件是：一个点覆盖一个点或他所在的一条边。实际上这个条件是必要的，考虑如何证明。

我们假设 $u$ 的所有儿子均为叶子且有至少一个儿子。可以证明，在树不是只剩一个节点的时候，必定存在这样的点。显然，为了使其合法，$u$ 的所有儿子中至多有一个位置不放卡皮巴拉。考虑分类讨论：

- 若 $u$ 的所有儿子就有一个位置没放卡皮巴拉，设这个儿子为 $s$。则 $u$ 不能离开 $u$ 和 $s$ 这条边，否则 $s$ 节点失守。以 $u$ 为根的子树只能处理内部，无法为父亲以上的节点做出贡献，所以可以删除 $u$ 这棵子树。
- 若 $u$ 的所有儿子都放置了卡皮巴拉且 $u$ 未放置卡皮巴拉，则所有儿子 $s$ 都不能离开 $u$ 和 $s$ 这条边，否则 $s$ 或 $u$ 失守。以 $u$ 为根的子树只能处理内部，无法为父亲以上的节点做出贡献，所以可以删除 $u$ 这棵子树。
- 若 $u$ 的所有儿子都放置了卡皮巴拉且 $u$ 也放置了卡皮巴拉，则可以删除所有 $u$ 和儿子 $s$ 的边。这样 $u$ 会成为叶子。

由上过程，直至整棵树只剩下一个节点。由于上文描述的是卡皮巴拉唯一的正确选择，而上述过程中一个点恰好只覆盖一个点或他所在的一条边，所以结论成立。接下来考虑计数。

实际上我们不需要重新构思计数的过程，直接利用上述证明设计状态即可。

具体来说：设 $f_{i,j,0/1/2}$ 表示：考虑以 $i$ 为根的子树，其中选了 $j$ 个位置放卡皮巴拉，$0$ 表示第 $i$ 个位置不选而且需要上面的点覆盖他，$1$ 表示第 $i$ 个位置选了而且他的儿子节点中没有需要他帮忙处理的，$2$ 表示第 $i$ 个位置没选而且他的儿子节点可以帮他处理或第 $i$ 个位置选了且他的儿子节点需要他帮忙处理。换句话说，在删边的过程中，$0$ 就代表着有这个节点且没选，$1$ 就代表着有这个节点且选了，$2$ 就代表可以无视这个节点。

复杂度就是树形背包的复杂度，即为 $\mathcal{O}(n^2)$。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define F(i, a, b) for (int i = (a); i <= (b); i ++ )
#define DF(i, a, b) for (int i = (a); i >= (b); i -- )
typedef long long LL;

const int mod = 998244353, N = 6010, M = 2 * N;

int h[N], e[M], ne[M], idx, sz[N];
LL dp[N][N][3];
LL tmp[N][3];

void add(int a, int b)
{
	e[idx] = b, ne[idx] = h[a], h[a] = idx ++ ;
}

void dfs(int u, int father)
{
	dp[u][0][0] = dp[u][1][1] = 1;
	sz[u] ++ ;
	for (int i = h[u]; ~i; i = ne[i])
	{
		int j = e[i];
		if (j == father) continue;
		dfs(j, u);
		F(k, 0, sz[u] + sz[j]) F(id, 0, 2) tmp[k][id] = 0;
		F(k1, 0, sz[u]) F(k2, 0, sz[j]) 
		{
			(tmp[k1 + k2][0] += dp[j][k2][2] * dp[u][k1][0] % mod) %= mod;
			(tmp[k1 + k2][1] += (dp[j][k2][1] + dp[j][k2][2]) * dp[u][k1][1] % mod) %= mod;
			(tmp[k1 + k2][2] += (dp[j][k2][1] + dp[j][k2][2]) * dp[u][k1][2] % mod + dp[u][k1][0] * dp[j][k2][1] % mod + dp[u][k1][1] * dp[j][k2][0]) %= mod;
		}
		F(k, 0, sz[u] + sz[j]) F(id, 0, 2) dp[u][k][id] = tmp[k][id];
		sz[u] += sz[j];
	}
}

vector<int> solve(int N, vector<int> U, vector<int> V)
{
	for (auto& i : U) i ++ ;
	for (auto& i : V) i ++ ;
	F(i, 1, N) h[i] = -1, sz[i] = 0; idx = 0;
	F(i, 0, N - 2) add(U[i], V[i]), add(V[i], U[i]);
	F(i, 0, N) F(j, 0, N) F(k, 0, 2) dp[i][j][k] = 0;
	dfs(1, -1);
	vector<int> res;
	F(i, 0, N) res.push_back((dp[1][i][1] + dp[1][i][2]) % mod);
	return res;
}
```
