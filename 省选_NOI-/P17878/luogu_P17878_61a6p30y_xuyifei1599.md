考虑二分答案。设当前二分的答案为 mid，对于一个连通块，若其权值不小于 mid，则记其贡献为 $1$，否则记为 $-1$。

假设最终划分出了 $2k+1$ 个连通块，其中权值不小于 mid 的连通块有 $p$ 个，权值小于 mid 的连通块有 $q$ 个，那么有：

$$
p+q=2k+1
$$

要使中位数不小于 mid，当且仅当：

$$
p\ge k+1
$$

移项可得：

$$
p-q\ge 1
$$

而所有连通块的贡献之和恰好为 $p-q$，所以只需要判断是否存在一种划分，使得贡献之和为正数。注意，每个连通块的贡献都是 $1$ 或 $-1$，因此贡献之和的奇偶性与连通块数量的奇偶性相同。题目要求连通块数量为奇数，所以最终只需要判断是否存在一种划分，使贡献之和为正奇数。

接下来考虑树形 DP。将整棵树以 $1$ 为根，对于节点 $u$，考虑其子树内部的划分。由于子树中只有包含 $u$ 的连通块可能继续与父亲合并，因此需要特殊维护这个连通块的权值和。

记 $s$ 为子树中除去包含 $u$ 的连通块之外，所有已经确定的连通块的贡献之和，记 sum 为包含 $u$ 的连通块的权值和，那么当前总贡献为：

$$
s+
\begin{cases}
1,&sum\ge mid\\
-1,&sum<mid
\end{cases}
$$

直接以 $s$ 为状态进行树形背包，需要维护 $O(n)$ 个状态，复杂度为 $O(n^2)$，无法通过本题。

考虑利用贡献之和的奇偶性进行状态压缩。设 $g_{u,0/1}$ 表示在节点 $u$ 的子树内，当前总贡献为对应奇偶性时的最大值。

对于一个总贡献为 $g_{u,p}$ 的状态，有：

$$
s=g_{u,p}-
\begin{cases}
1,&sum\ge mid\\
-1,&sum<mid
\end{cases}
$$

因此，已经确定的连通块贡献之和只可能达到以下两个最大值：

$$
s=g_{u,p}-1
$$

或者：

$$
s=g_{u,p}+1
$$

为什么只需要考虑这两种情况？因为对于相同奇偶性的状态，总贡献不可能超过 $g_{u,p}$，而贡献之和与总贡献的奇偶性相反，所以更小的 $s$ 至少比这两种情况中的较大者小 $2$。即使后续合并导致两个未封闭连通块的权值和分别跨过 mid，它们的贡献变化最多也只有 $2$，因此较小的 $s$ 不可能得到更优的结果。对于相同的 $s$，保留最大的未封闭连通块权值和即可，因为后续合并时加入的权值相同，权值和越大越容易达到 mid。

于是再定义 $dp_{u,p,0/1}$：

- $dp_{u,p,0}$ 表示在对应奇偶性 $p$ 下，已经确定的连通块贡献之和为 $g_{u,p}-1$ 时，包含 $u$ 的连通块权值和的最大值。
- $dp_{u,p,1}$ 表示在对应奇偶性 $p$ 下，已经确定的连通块贡献之和为 $g_{u,p}+1$ 时，包含 $u$ 的连通块权值和的最大值。

这样每个节点只需要维护两个 $g$ 状态和四个 $dp$ 状态。

考虑初始化。对于节点 $u$，一开始只有它自己，尚未确定其他连通块，因此：

$$
g_{u,1}=
\begin{cases}
1,&w_u\ge mid\\
-1,&w_u<mid
\end{cases}
$$

同时：

$$
dp_{u,1,[w_u<mid]}=w_u
$$

其余状态均初始化为负无穷。

接下来考虑合并节点 $u$ 和它的儿子 $v$。

设当前 $u$ 的状态为 $(i,j)$，则已经确定的连通块贡献之和为：

$$
s_u=g_{u,i}+2j-1
$$

对应的未封闭连通块权值和为 $dp_{u,i,j}$。

同理，若儿子 $v$ 的状态为 $(k,k_1)$，则：

$$
s_v=g_{v,k}+2k_1-1
$$

对应的未封闭连通块权值和为 $dp_{v,k,k_1}$。

合并时考虑两种情况。

第一种情况，断开边 $(u,v)$。此时 $v$ 所在的连通块不再与外界相连，其子树中的所有连通块都已经确定，因此可以直接将 $g_{v,k}$ 加入贡献之和。此时得到的候选状态为：

$$
(s_u+g_{v,k},dp_{u,i,j})
$$

第二种情况，不断开边 $(u,v)$。此时 $u$ 和 $v$ 所在的连通块合并，原来两个未封闭连通块的权值和需要相加，已经确定的连通块贡献之和也需要相加。因此得到的候选状态为：

$$
(s_u+s_v,dp_{u,i,j}+dp_{v,k,k_1})
$$

将两种情况产生的候选状态统一记作 $(s,sum)$。

对于每个候选状态，重新计算当前总贡献：

$$
now=s+
\begin{cases}
1,&sum\ge mid\\
-1,&sum<mid
\end{cases}
$$

根据 now 的奇偶性更新：

$$
\max(g_{u,now\bmod 2},now)
$$

需要注意，必须先遍历完所有候选状态，更新完 $g$，再进行第二次遍历更新 $dp$。对于每个候选状态 $(s,sum)$，令：

$$
p=(s+1)\bmod 2
$$

如果：

$$
s=g_{u,p}-1
$$

则用 sum 更新 $dp_{u,p,0}$；如果：

$$
s=g_{u,p}+1
$$

则用 sum 更新 $dp_{u,p,1}$。

这样便完成了两个子树的合并。

最后处理完根节点后，只需要判断：

$$
g_{1,1}>0
$$

是否成立。如果成立，说明存在一种划分，使贡献之和为正奇数，即存在一种方案使中位数不小于 mid。

由于判定具有单调性，可以二分答案。对于答案范围，设：

$$
L=\sum_{i=1}^{n}\min(w_i,0)
$$

$$
R=\sum_{i=1}^{n}\max(w_i,0)
$$

任意一个连通块的权值和都在 $[L,R]$ 内，因此答案也在这个范围内。

时间复杂度 $O(n\log(R-L+1))$，空间复杂度 $O(n)$。

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int INF = 1e18;
int Caseid, t, n, w[100005], g[100005][2], dp[100005][2][2], f[100005];
vector<int> gra[100005], id;
void init(int u, int mid) {
	g[u][0] = -(n + 1);
	g[u][1] = (w[u] >= mid ? 1 : -1);
	dp[u][0][0] = dp[u][0][1] = dp[u][1][0] = dp[u][1][1] = -INF;
	dp[u][1][w[u] < mid] = w[u];
}
void work(int u, int v, int mid) {
	pair<int, int> a[24];
	int cnt = 0;
	for (int i = 0; i < 2; i ++) {
		if (g[u][i] == -(n + 1)) {
			continue;
		}
		for (int j = 0; j < 2; j ++) {
			if (dp[u][i][j] == -INF) {
				continue;
			}
			for (int k = 0; k < 2; k ++) {
				if (g[v][k] == -(n + 1)) {
					continue;
				}
				a[cnt++] = {g[u][i] + 2 * j - 1 + g[v][k], dp[u][i][j]};
				for (int k1 = 0; k1 < 2; k1 ++) {
					if (dp[v][k][k1] == -INF) {
						continue;
					}
					a[cnt++] = {g[u][i] + 2 * j - 1 + g[v][k] + 2 * k1 - 1, dp[u][i][j] + dp[v][k][k1]};
				}
			}
		}
	}
	g[u][0] = g[u][1] = -(n + 1);
	dp[u][0][0] = dp[u][0][1] = dp[u][1][0] = dp[u][1][1] = -INF;
	for (int i = 0; i < cnt; i ++) {
		int now = a[i].first + (a[i].second >= mid ? 1 : -1);
		g[u][now & 1] = max(g[u][now & 1], now);
	}
	for (int i = 0; i < cnt; i ++) {
		int p = ((a[i].first + 1) % 2 + 2) % 2;
		if (a[i].first == g[u][p] - 1) {
			dp[u][p][0] = max(dp[u][p][0], a[i].second);
		} else if (a[i].first == g[u][p] + 1) {
			dp[u][p][1] = max(dp[u][p][1], a[i].second);
		}
	}
}
void dfs(int u, int father, int mid) {
	f[u] = father;
	for (auto i : gra[u]) {
		if (i == father) {
			continue;
		}
		dfs(i, u, mid);
	}
	init(u, mid);
	for (auto i : gra[u]) {
		if (i == father) {
			continue;
		}
		work(u, i, mid);
	}
}
bool check(int mid) {
	dfs(1, 0, mid);
	return g[1][1] > 0;
}
signed main() {
	ios_base::sync_with_stdio(false);
	cin.tie(0);
	cout.tie(0);
	cin >> Caseid >> t;
	while (t --) {
		cin >> n;
		for (int i = 1; i <= n; i ++) {
			cin >> w[i];
		}
		for (int i = 1; i < n; i ++) {
			int x, y;
			cin >> x >> y;
			gra[x].push_back(y);
			gra[y].push_back(x);
		}
		int l = 0, r = 0;
		for (int i = 1; i <= n; i ++) {
			l += min(w[i], 0ll);
			r += max(w[i], 0ll);
		}
		int ans = l, mid = (l + r) >> 1;
		while (l <= r) {
			if (check(mid)) {
				ans = mid;
				l = mid + 1;
				mid = (l + r) >> 1;
			} else {
				r = mid - 1;
				mid = (l + r) >> 1;
			}
		}
		cout << ans << "\n";
		for (int i = 1; i <= n; i ++) {
			gra[i].clear();
		}
	}
	return 0;
}
```
