模拟赛切了，写个题解纪念一下。

题意有一个点容易混淆：你可以把箱子取下来再拼上去，终态的一个位置的箱子数是可以多于初态的。摄像机只会对比你操作前和后的三视图是否相同，而不是在你操作的过程中随时只要三视图变化就报警。如果你不在写代码前手玩样例 2 就很容易被样例 1 误导，就会读出一个此题加强版的超级大分讨~~并浪费两个半小时~~。

考虑三视图不变有什么性质，发现对于俯视图只需要使本来有箱子的地方有箱子而本来没有箱子的地方依然没有箱子即可。

正视图和左视图不变，也就是每行每列的最大值不变。取一部分箱子再填一部分箱子是麻烦的，于是考虑先把所有箱子取下来，把原本有箱子的位置铺上一个箱子以满足俯视图，然后构造正视图和左视图。

由于我们只关注不同数之间的大小关系，先把 $10^9$ 的值域离散化到 $\mathcal O(n)$ 级别。

把需要构造的条件提取出来，用 vector 存储有哪些行列的最大值是这个数，并从大到小构造。对于一个数 $x$，设最大值为 $x$ 的行的集合为 $A$，列的为 $B$。有最劣的方案便是我们在这些行 / 列中找到一个与之前已经被处理过的列 / 行的交叉点放一摞高为 $x$ 的箱子。这样我们一共要用 $(|A| + |B|)\times x$ 个箱子。那更优的方案是什么呢？便是存在我们放的一摞高 $x$ 的箱子所处的行列分别都在 $A$、$B$ 内，也就是一摞箱子同时满足了两个行列，那么我们就能省下一摞箱子偷走。于是考虑最大化这样的情况。

由于我们还要满足俯视图的条件，所以对于行 $x\in A$ 和列 $y\in B$ 可以配对，其特征为原来的格子 $(x, y)$ 中存在箱子。于是我们把 $A$、$B$ 中交叉点原来有箱子的行列之间连边，得到一个二分图跑最大匹配即可。

```cpp
#include <iostream>
#include <algorithm>
#include <vector>
#include <cstring>

using namespace std;
using ll = long long;

const int N = 1e2 + 5;
int n, m, g[N][N];
int mxh[N], mxl[N];
int ls[N * N], len;
vector <int> hid[N * N];
vector <int> lid[N * N];
ll fnl;

vector <int> G[N];

int match[N];
bool vis[N];
bool dfs (int x) {
	for (int y : G[x]) {
		if (vis[y]) continue;
		vis[y] = true;
		if (!match[y] or dfs(match[y])) {
			match[y] = x;
			return true;
		}
	}
	return false;
}

int main () {
	freopen("Mission.in", "r", stdin);
	freopen("Mission.out", "w", stdout);
	cin >> n >> m;
	for (int i = 1; i <= n; ++ i) {
		for (int j = 1; j <= m; ++ j) {
			cin >> g[i][j];
			fnl += max(0, g[i][j] - 1);
			if (g[i][j]) ls[++ len] = g[i][j];
		}
	}
	sort(ls + 1, ls + len + 1);
	len = unique(ls + 1, ls + len + 1) - ls - 1;
	for (int i = 1; i <= n; ++ i) {
		for (int j = 1; j <= m; ++ j) {
			if (!g[i][j]) continue;
			g[i][j] = lower_bound(ls + 1, ls + len + 1, g[i][j]) - ls;
			mxh[i] = max(mxh[i], g[i][j]);
			mxl[j] = max(mxl[j], g[i][j]);
		}
	}
	for (int i = 1; i <= n; ++ i) hid[mxh[i]].push_back(i);
	for (int j = 1; j <= m; ++ j) lid[mxl[j]].push_back(j);
	for (int i = len; i; -- i) {
		for (int x : hid[i]) {
			G[x].clear();
			for (int y : lid[i]) {
				if (g[x][y]) G[x].push_back(y);
			}
		}
		int mx = 0;
		memset(vis, false, sizeof(vis));
		memset(match, 0, sizeof(match));
		for (int x : hid[i]) {
			if (dfs(x)) {
				memset(vis, false, sizeof(vis));
				mx ++;
			}
		}
		fnl -= 1ll * (ls[i] - 1) * (hid[i].size() + lid[i].size() - mx);
	}
	cout << fnl;
	return 0;
}
```
