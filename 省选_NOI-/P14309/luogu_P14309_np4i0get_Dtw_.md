来自 chb 大手子的思路。

## Solution
### First.
先考虑没有交换操作，我如何算出最小贡献。

首先可以手玩一个性质，两两匹配的 $1$ 中间不会跨过任何 $1$。否则你可以通过调整来减小答案。

* 那么对于 $\sum c_i$ 为偶数，说明一定会两两匹配，且全部匹配完。这个可以贪心解决，我们肯定能合并就合并，否则的话是更劣的。可以画图试试。
* 那奇数呢？我们肯定是有一个点可以不被贡献，相当于这个点是 $0$，然后可以枚举这个点来算贡献。

然后你枚举交换操作，对于偶数情况时间复杂度 $O(n^3)$，奇数情况时间复杂度 $O(n^4)$，可以通过 50 分。这也是我在场上拿到的分数。
### Second.
考虑奇数情况我可以扣掉一个，那么可以 $f(u, 0/1)$ 表示以 $u$ 为根的子树中，去掉了 $0/1$ 个黑点的贡献，最终贡献的最小值。

然后就可以做到 $O(n^3)$。
### Third.
考虑交换操作，同样的，他的本质是 $1\to 0$ 以及 $0 \to 1$，那么我们可以添加两维状态 $0/1,0/1$ 分别表示 $1$ 反转了吗，$0$ 反转了吗。

所以最终状态就是 $f(u, 0/1,0/1,0/1)$ 表示以 $u$ 为根的子树中，$1$ 反转了吗，$0$ 反转了吗，去掉了 $0/1$ 个 $1$ 的贡献。

* 那么对于偶数答案要么反转，要么没反转且 $1$ 全部贡献即 $\min\{f(1, 0, 0, 0), f(1, 1, 1,0)\}$。
* 奇数就是反转没反转且少一个 $1$ 的贡献 $\min\{f(1, 0, 0, 1), f(1, 1, 1, 1)\}$。
## Code
```cpp
#include <bits/stdc++.h>

using namespace std;

using i64 = long long;

const int N = 1e6 + 10;
const i64 inf = 1e18;

#define t(o) int (o) = 0; (o) < 2; (o)++

int n, a[N], cnt[N], sz[N];
i64 f[N][2][2][2], dp[2][2][2];
vector<pair<int, int>> e[N];

void getmn(i64 &a, i64 b) { if (a > b) a = b; }

void dfs(int u, int fa)
{
	sz[u] = 1, cnt[u] = a[u];
	// sz 表示子树大小, cnt 表示子树内 1 的个数
	for (t(i)) for (t(j)) for (t(k))
		f[u][i][j][k] = 0, dp[i][j][k] = inf;
	// dp 数组用来辅助转移
	for (auto t : e[u]) {
		int v = t.first, w = t.second;
		if (v == fa) continue;
		dfs(v, u);
		for (t(i)) for (t(j)) for (t(k)) {
			if (i + k > cnt[u]) continue; // 如果所需黑点个数 > 有的黑点个数 那这个状态就不合法
			if (j > sz[u] - cnt[u]) continue; // 同理
			for (t(i1)) for (t(j1)) for (t(k1)) {
				if (i1 + k1 > cnt[v]) continue; // 同理
				if (j1 > sz[v] - cnt[v]) continue; // 同理
				if (i + i1 > 1 || j + j1 > 1 || k + k1 > 1) continue; // 排除不合法的状态
				i64 val = ((cnt[v] + j1 - i1 - k1) % 2 + 2) % 2 * w; // 1 的个数 + 反转的 0 的个数 - 反转的 1 的个数
				getmn(dp[i + i1][j + j1][k + k1], f[u][i][j][k] + f[v][i1][j1][k1] + val);
			}
		}
		sz[u] += sz[v], cnt[u] += cnt[v];
		for (t(i)) for (t(j)) for (t(k))
			f[u][i][j][k] = dp[i][j][k], dp[i][j][k] = inf;
	}
}

int main()
{
    cin.tie(0)->ios::sync_with_stdio(false);
    cin >> n;
    int c = 0;
    for (int i = 1; i <= n; i++) cin >> a[i], c += a[i];
    for (int i = 1; i < n; i++) {
        int u, v, w; cin >> u >> v >> w;
        e[u].emplace_back(v, w), e[v].emplace_back(u, w);
    }
	dfs(1, 0);
	if (c & 1) cout << min(f[1][0][0][1], f[1][1][1][1]);
	else cout << min(f[1][0][0][0], f[1][1][1][0]);
    return 0;
}
```
