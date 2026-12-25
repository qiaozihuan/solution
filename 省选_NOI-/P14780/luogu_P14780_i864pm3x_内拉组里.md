**upd Nov 10'26**：感谢 @[**Xwink**](https://www.luogu.com.cn/user/941178) 指出[复杂度错误](https://www.luogu.com.cn/ticket/VWXE464800)，应为 $ \Theta (N^2 d) $。

一道非常好的换根 **dp**。

# Subtask 1

暴力枚举首都和次级城市即可，每遍历到一个次级城市就统计并返回，最终比较统计到的与枚举的次级城市数量。

## Analyses：

> 总时间复杂度 $ \Theta (N^2 2^N) $。
>
> 总空间复杂度 $ \Theta (N) $。

***

# Subtask 3

暴力枚举首都，剩下的考虑 **dp**，显然是个树形 **dp**。

令 $ f_{u,i} $ 表示在子树 $ u $ 中挑选 $ i $ 个次级城市的方案数。

初始状态：$ f_{u,0} = 1 $。

转移：$ f_{u,i} = \sum\limits^i_{j = 0} f_{u,i - j} f_{v,j} $。

在求解子树 $ u $ 的答案时，还应考虑将 $ v $ 单独选作次级城市的方案。

最终改首都对规模为 $ k $ 的答案的贡献为 $ \sum\limits^n_{i = 1} f_{i,k - 1} $。

## Analyses：

> 总时间复杂度 $ \Theta (N^3 d) $。
>
> :::info[总时间复杂度证明]
>
> 令子树 $ u $ 包含的叶子节点的数量为 $ cnt_u $，那么每一棵子树中的有效转移可以归纳为 $ f_{u,i} \times f_{v,j} \rightarrow f_{u,i + j} $。
>
> 其中 $ i \in [0,cnt_u - cnt_v] $，$ j \in [0,cnt_v] $。
>
> 故这一部分时间复杂度为 $ \Theta (cnt_u \times \sum\limits_{v \in u} cnt_v) = \Theta (cnt_u^2) $，总时间复杂度为 $ \Theta (N \sum\limits cnt_u^2) $。
>
> 题目中提到**任意两座城市之间的最短路经过的道路数都小于 $ 36 $**，也就是说树的直径 $ d \lt 36 $。
>
> 每个叶子节点 $ v $ 对 $ \sum\limits^n_{u = 1} cnt_u $ 的贡献为 $ dep_v - 1 $，故 $ \sum\limits^n_{u = 1} cnt_u $ 还可以写作 $ \sum\limits^n_{u = 1} dep_i  - n $。
>
> 由于 $ dep_i \le d \le 35 $，故 $ \sum\limits^n_{u = 1} cnt_u = \sum\limits^n_{u = 1} dep_i  - n \le d n - n = (d - 1) n = \Theta (d N) $。
>
> 那么就有 $ \sum\limits^n_{u = 1} cnt_u^2 \le \max\limits^n_{u = 1}\{ cnt_u \} \sum\limits^n_{u = 1} cnt_u = \Theta (N^2 d) $。
>
> 综上所述，总时间复杂度为 $ \Theta (N^3 d) $，但实际上 $ d $ 跑不满，可以通过。
>
> :::
>
> 总空间复杂度 $ \Theta (N^2) $。

***

# Fullmark

考虑换根 **dp**。

其实还是非常板的换根，一步一步撤销贡献即可。

这里还有一个小小的优化，当根从 $ u $ 换到 $ v $ 的时候，只需撤销 $ f_{u,i \le sz_u} $ 的贡献即可。

难度并不大，具体的实现细节可以参考代码。

## Analyses：

> 总时间复杂度 $ \Theta (N^2 d) $。
>
> 总空间复杂度 $ \Theta (N^2) $。

:::success[Code]

```cpp
/* reference : @ZLOJ.qwert */
/* reference : @Luogu.wzhm54nr (1071328) */
/* construct : AUG 16-17'26 */
#include	<iostream>
#include	<cstring>
#include	<vector>
#define		int		long long
using namespace std;
constexpr int maxn = 3e3+4;
constexpr int modd = 1e9+7;

namespace pts18
{
	int n;
	int ans[maxn];
	int mark[maxn];
	vector<int> G[maxn];
	
	int dfs (int u, int rt)
	{
		if (mark[u])
			return 1;
		int ans = 0;
		for (auto v : G[u]) if (v != rt)
			ans += dfs (v, u);
		return ans;
	}
	
	signed main (void)
	{
		cin >> n;
		for (int u, v, i = 1; i < n; i++)
		{
			cin >> u >> v;
			G[u].emplace_back(v);
			G[v].emplace_back(u);
		}
		for (int i = 1; i <= n; i++)
		{
			for (int st = 1; st < (1 << n); st++) if (st & (1 << (i - 1)))
			{
				for (int j = 1; j <= n; j++)
					mark[j] = (st >> (j - 1)) & 1;
				mark[i] = 0;
				if (dfs (i, i) == __builtin_popcountll (st) - 1)
					ans[__builtin_popcountll (st)]++;
			}
		}
		for (int i = 1; i <= n; i++)
			cout << ans[i] << ' ';
		cout << endl;
		return 0;
	}
}

namespace pts61
{
	int n;
	int sz[maxn];
	int ans[maxn];
	int dp[maxn][maxn];
	vector<int> G[maxn];
	
	void dfs (int u, int rt)
	{
		memset (dp[u], 0, (n + 1) * sizeof (int));
		dp[u][0] = sz[u] = 1;
		for (auto v : G[u]) if (v != rt)
		{
			dfs (v, u);
			dp[v][1]++;
			for (int i = sz[u]; ~i; i--)
			{
				for (int j = 1; j <= sz[v]; j++)
					(dp[u][i + j] += dp[u][i] * dp[v][j] % modd) %= modd;
			}
			sz[u] += sz[v];
		}
	}
	
	signed main (void)
	{
		cin >> n;
		for (int u, v, i = 1; i < n; i++)
		{
			cin >> u >> v;
			G[u].emplace_back(v);
			G[v].emplace_back(u);
		}
		for (int i = 1; i <= n; i++)
		{
			dfs (i, 0);
			for (int j = 0; j < n; j++)
			{
				(ans[j + 1] += dp[i][j]) %= modd;
				// cout << dp[i][j] << ' ';
			}
			// cout << endl;
		}
		for (int i = 1; i <= n; i++)
			cout << ans[i] << ' ';
		cout << endl;
		// for (int i = 1; i <= n; i++)
		// {
		// 	for (int j = 1; j <= n; j++)
		// 		cout << dp[i][j] << ' ';
		// 	cout << endl;
		// }
		return 0;
	}
}

namespace pts100
{
	int n;
	int rt[maxn];
	int sz[maxn];
	int ans[maxn];
	int dp[maxn][maxn];
	vector<int> G[maxn];
	
	void dfs (int u)
	{
		dp[u][0] = sz[u] = 1;
		for (auto v : G[u]) if (v != rt[u])
		{
			rt[v] = u;
			dfs (v);
			dp[v][1]++;
			for (int i = sz[u]; ~i; i--)
			{
				for (int j = 1; j <= sz[v]; j++)
					(dp[u][i + j] += dp[u][i] * dp[v][j] % modd) %= modd;
			}
			sz[u] += sz[v];
		}
	}
	
	void rdfs (int u)
	{
		// cout << u << " : ";
		for (int i = 1; i <= n; i++)
		{
			(ans[i] += dp[u][i - 1]) %= modd;
			// cout << dp[u][i - 1] << ' ';
		}
		// cout << endl;
		for (auto v : G[u]) if (v != rt[u])
		{
			sz[u] -= sz[v];
			for (int i = 1; i <= sz[u]; i++)
			{
				for (int j = 1; j <= sz[v] && j <= i; j++)
					(dp[u][i] -= dp[u][i - j] * dp[v][j] % modd) %= modd;
			}
			dp[u][1]++;
			dp[v][1]--;
			for (int i = sz[v]; ~i; i--)
			{
				for (int j = 1; j <= sz[u]; j++)
					(dp[v][i + j] += dp[v][i] * dp[u][j] % modd) %= modd;
			}
			sz[v] += sz[u];
			rdfs (v);
			sz[v] -= sz[u];
			for (int i = 0; i <= sz[v]; i++)
			{
				for (int j = 1; j <= sz[u]; j++)
					(dp[v][i + j] -= dp[v][i] * dp[u][j] % modd) %= modd;
			}
			dp[v][1]++;
			dp[u][1]--;
			for (int i = sz[u]; i; i--)
			{
				for (int j = 1; j <= sz[v] && j <= i; j++)
					(dp[u][i] += dp[u][i - j] * dp[v][j] % modd) %= modd;
			}
			sz[u] += sz[v];
		}
	}
	
	signed main (void)
	{
		cin >> n;
		for (int u, v, i = 1; i < n; i++)
		{
			cin >> u >> v;
			G[u].emplace_back(v);
			G[v].emplace_back(u);
		}
		dfs (1);
		rdfs (1);
		for (int i = 1; i <= n; i++)
			cout << (ans[i] + modd) % modd << ' ';
		cout << endl;
		return 0;
	}
}

signed main (void)
{
	return pts100::main ();
}
```

:::
