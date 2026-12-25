> 给定一个 $n$ 个点的完全二叉树状 DAG，求拓扑序个数。

## 思路

虽然题目给的是一个 DAG，但是是树状的，我们把有向边看成无向边，就是一颗完全二叉树，显然更容易求，于是我们考虑树形 DP。

我们应该考虑每个点在树上的排名，那么定义 $dp_{u, i}$ 表示考虑 $u$ 的子树，$u$ 排名为 $i$ 的方案数（这里和许多树形 DP 一样，优化掉了一维 $j$ 表示考虑前 $j$ 个子节点，所以转移时需要先复制一遍），然后由子节点向父节点合并。

首先考虑当 $u$ 在子节点 $v$ 前面时如何转移。

枚举一个 $i$ 表示 $u$ 的排名，再枚举一个 $j$，表示 $v$ 的排名，合并时再枚举一个 $k$，表示 $v$ 子树中有 $k$ 个在 $u$ 前面。

那么，合并后的新状态为 $dp_{u, i + k}$，两个子树合并的方案数为 $dp_{u, i} \times dp_{v, j}$；然后合并之后在排名在 $u$ 之前的 $i + k - 1$ 个元素中选出 $k$ 个来自原来在 $v$ 子树中，方案数为 $\dbinom{i + k - 1}{k}$；在排名在 $v$ 之后的 $siz_u - i + siz_v - k$ 个元素中，选 $siz_v - k$ 个元素来自原来的 $v$ 子树中，方案数为 $\dbinom{siz_u - i + siz_v - k}{siz_v - k}$。整合：

$$
dp_{u, i + k} = \sum_{i = 1}^{siz_u} \sum_{j = 1}^{siz_v} \sum_{k = 0}^{j - 1} 
dp_{u, i} \times dp_{v, j} \times \binom{i + k - 1}{k} \times \binom{siz_u - i + siz_v - k}{siz_v - k}
$$

对于 $u$ 在 $v$ 后面的情况，变成 $v$ 子树中至少 $j\le k\le siz_v$ 个在 $u$ 前面，状态转移方程为：

$$
dp_{u, i + k} = \sum_{i = 1}^{siz_u} \sum_{j = 1}^{siz_v} \sum_{k = j}^{siz_v} 
dp_{u, i} \times dp_{v, j} \times \binom{i + k - 1}{k} \times \binom{siz_u - i + siz_v - k}{siz_v - k}
$$

时间复杂度为 $O(n^3)$，本题做到这里已经够了，但是还可以优化成 $O(n^2)$。

:::info[$O(n^2)$ 做法]
**此处使用 DeepSeek 帮我优化了 Markdown**。

可以通过加强版 [P4099](https://www.luogu.com.cn/problem/P4099)。

考虑变换求和顺序，并提出 $dp_{v, j}$：

$$
\begin{aligned}
dp_{u, i + k} 
&= \sum_{i = 1}^{siz_u} \sum_{j = 1}^{siz_v} \sum_{k = 0}^{j - 1} 
dp_{u, i} \times dp_{v, j} \times \binom{i + k - 1}{k} \times \binom{siz_u - i + siz_v - k}{siz_v - k} \\
&= \sum_{i = 1}^{siz_u} \sum_{k = 0}^{siz_v - 1} \sum_{j = k + 1}^{siz_v} 
dp_{u, i} \times dp_{v, j} \times \binom{i + k - 1}{k} \times \binom{siz_u - i + siz_v - k}{siz_v - k} \\
&= \sum_{i = 1}^{siz_u} \sum_{k = 0}^{siz_v - 1} 
\left( \sum_{j = k + 1}^{siz_v} dp_{v, j} \right) \times dp_{u, i} \times \binom{i + k - 1}{k} \times \binom{siz_u - i + siz_v - k}{siz_v - k}
\end{aligned}
$$

$$
\begin{aligned}
dp_{u, i + k} 
&= \sum_{i = 1}^{siz_u} \sum_{j = 1}^{siz_v} \sum_{k = j}^{siz_v} 
dp_{u, i} \times dp_{v, j} \times \binom{i + k - 1}{k} \times \binom{siz_u - i + siz_v - k}{siz_v - k} \\
&= \sum_{i = 1}^{siz_u} \sum_{k = 1}^{siz_v} 
\left( \sum_{j = 1}^{k} dp_{v, j} \right) \times dp_{u, i} \times \binom{i + k - 1}{k} \times \binom{siz_u - i + siz_v - k}{siz_v - k}
\end{aligned}
$$

括号中均可以使用前缀和快速求解。
:::

## 代码

```cpp
//使用的 O(n^2) 代码
#include <bits/stdc++.h>
#define int long long
#define dsa + 
using namespace std;
const int MAXN = 2e3 + 10;
const int szh = 1e9 + 7;//某个 dsa，大家快来 % 他
int T, n;
struct node {
	int v;
	char w;
}; 
vector <node> G[MAXN];
int siz[MAXN], dp[MAXN][MAXN], tmp[MAXN];
int fact[MAXN], inv[MAXN];
int qpow(int a, int b) {
	int res = 1;
	while (b) {
		if (b & 1) res = res * a % szh;
		a = a * a % szh;
		b >>= 1; 
	}
	return res;
}
void init() {
	int N = 2e3;
	fact[0] = inv[0] = 1;
	for (int i = 1; i <= N; i++) {
		fact[i] = fact[i - 1] * i % szh;
		inv[i] = qpow(fact[i], szh - 2);
	}
}
int C(int n, int m) {
	if (n < m) return 0;
	return fact[n] * inv[m] % szh * inv[n - m] % szh; 
}//计算组合数 
void dfs(int u, int fa) {
	siz[u] = 1;
	dp[u][1] = 1;//初始化 
	for (auto x : G[u]) {
		int v = x.v;
		char w = x.w;
		if (v == fa) continue;
		dfs(v, u);
		int qwq = siz[u];//转移时注意使用合并前的 siz 
		siz[u] += siz[v];
		for (int i = 0; i <= siz[u]; i++) {
			tmp[i] = dp[u][i];
			dp[u][i] = 0;
		}//将 dp 复制进 tmp，并清零 dp
		//按照 dp 式转移即可 
		if (w == '<') {
			for (int i = 1; i <= qwq; i++)
				for (int k = 0; k < siz[v]; k++)
					dp[u][i + k] = (dp[u][i + k] + (dp[v][siz[v]] - dp[v][k] dsa szh/*后缀和，dsa szh 就是 + mod*/) % szh * tmp[i] % szh * C(i + k - 1, k) % szh * C(qwq - i + siz[v] - k, siz[v] - k) % szh) % szh;
		} else {
			for (int i = 1; i <= qwq; i++)
				for (int k = 1; k <= siz[v]; k++)
					dp[u][i + k] = (dp[u][i + k] + dp[v][k]/*前缀和*/ * tmp[i] % szh * C(i + k - 1, k) % szh * C(qwq - i + siz[v] - k, siz[v] - k) % szh) % szh;
		}
	}
	for (int i = 1; i <= siz[u]; i++) dp[u][i] = (dp[u][i] + dp[u][i - 1]) % szh;//前缀和 
} 
signed main() {
	ios::sync_with_stdio(0);
	cin.tie(0), cout.tie(0);
    T = 1;
	init();
	while (T--) {
		cin >> n;
		memset(dp, 0, sizeof(dp));
		memset(siz, 0, sizeof(siz));
		memset(tmp, 0, sizeof(tmp));
		for (int i = 1; i <= n; i++) G[i].clear();
        for (int i = 2; i <= n; i++) {
            int u = i / 2, v = i;
            char w;
            cin >> w;
			//建双向边 
            if (w == '<') G[u].push_back({v, w}), G[v].push_back({u, '>'});
			else G[u].push_back({v, w}), G[v].push_back({u, '<'}); 
        }
		dfs(1, 0);
		cout << dp[1][n] << '\n';
	}
	return 0;
}
```
