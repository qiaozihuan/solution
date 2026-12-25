### 题意

给定若干个人进入和出去大门的时间。没有钥匙的人只能出去时把大门打开（必须开），会来把大门关上（或者不关），并且回来时要求大门是开着的。有钥匙的人可以在进去和出去的时候任意改变门的状态。问门最长关多长时间门。

### 分析

$N \le 2000$，**往 DP 方向考虑**。

**先尝试顺序 DP 是否可行**。我们从前往后 DP 每一个时刻，并记录已分配钥匙个数和门的状态 $0 / 1$。当遍历到一个人出去时，分讨是否分配一个钥匙给这个人，可以简单转移。当遍历到一个人进入时，对于这个人是否有钥匙分类讨论。此时我们发现需要再记录每个人是否被分配钥匙，这是不可接受的。

**我们先计算出每个人分配钥匙情况固定后的答案**。一共有 $4$ 种可能的时间状态：没有钥匙出，没有钥匙入，有钥匙出，有钥匙入。由于有钥匙进入时不需要考虑门是否开着（如果关上可以使用钥匙开启），所以有钥匙出和有钥匙入不需要区分，它们相当于可以对门的状态任意修改。于是变成了 $3$ 种状态：没有钥匙出，没有钥匙入，任意修改。我们将其分别标记为 $S$，$T$，$t$ 并进行分类讨论，此时我们只需要 **考虑相邻两个时刻之间是否可以关门** 。

 - $S \to S$ 开头为 $S$ 所以一直开门。
 - $S \to T$ 同上，开门。
 - $S \to t$ 同上，开门。
 - $T \to S$ 开头把门关上，并不影响结尾从里面开门，所以关门。
 - $T \to T$ 把门关上会导致结尾不能回来，所以开门。
 - $T \to t$ 同第四条，关门。
 - $t \to S$ 同第四条，关门。
 - $t \to T$ 同第五条，开门。
 - $t \to t$ 同第四条，关门。

观察发现一段区间可以关门当且仅当开头不是 $S$ 且结尾不是 $T$。相当于 总方案数 $-$ 开头是 $S$ $-$ 结尾是 $T$ $+$ 开头是 $S$ 且结尾是 $T$。

把序列按所给时刻分段。如果不算 开头是 $S$ 且结尾是 $T$ 的情况，就相当于每一个区间贡献为 $S$ 到下一个的长度 $+$ $T$ 到上一个的长度。两两区间独立，所以直接贪心即可。

如果算上不好直接处理。考虑所有 开头是 $S$ 且结尾是 $T$ 的情况 相当于如果两个都不分配钥匙则把重复情况剪掉。**预处理出所有这种贡献构成的图的构成的图**。如果把**不**分配钥匙表示为选上某一个点，则问题相当于，至少选 $N - K$ 个点，每个点有点权，每条边有边权，选上一个点则加上这个点的点权，一条边的两个端点都选上则减去边权，最小化总权值（这里算的是开门时间）。

不同联通块分开处理。发现这还是一个很困难的问题，但是我们发现每个点只有一条连向 $S$ 比它小的点的边和一条连向 $S$ 比他大的点的边。所以**每个连通块都是一条链**。

此时可以直接 DP，设 $g_{i, j, 0/1}$ 表示处理到某个连通块，分配了 $j$ 个钥匙，第 $i$ 个点是否分配钥匙的最小权值。可以直接转移。最终再使用一个 $f_i$ 表示全局分配了 $i$ 个钥匙的最小权值，可以从每个连通块的 $g$ 数组转移（相当于背包问题）。时间复杂度 $O(n ^ 2)$。空间复杂度 $O(n ^ 2)$。

### 代码实现

```cpp
#include <iostream>
#include <cstring>
#include <algorithm>
#include <vector>

#define int long long

using namespace std;

const int N = 4010;

int n, m, K;
int h[N], v[N], d[N], e[N * 2], w[N * 2], ne[N * 2], idx;
int s[N], t[N], pos[N];
vector<int> nums;
int f[N], g[N][N][2], tmp[N];
bool st[N];
vector<int> p, val;

void add(int a, int b, int c)
{
	e[idx] = b, w[idx] = c, ne[idx] = h[a], h[a] = idx ++ ;
}

void dfs(int u)
{
	st[u] = true;
	p.push_back(u);
	for (int i = h[u]; ~i; i = ne[i])
	{
		int j = e[i];
		if (!st[j])
		{
			val.push_back(w[i]);
			dfs(j);
		}
	}
}

signed main()
{
	cin >> n >> m >> K;
	memset(h, -1, sizeof h);
	for (int i = 1; i <= n; i ++ )
	{
		cin >> s[i] >> t[i];
		nums.push_back(s[i]);
		nums.push_back(t[i]);
	}
	sort(nums.begin(), nums.end());
	for (int i = 1; i <= n; i ++ )
	{
		s[i] = lower_bound(nums.begin(), nums.end(), s[i]) - nums.begin() + 1;
		t[i] = lower_bound(nums.begin(), nums.end(), t[i]) - nums.begin() + 1;
		pos[s[i]] = i;
		v[i] = nums[s[i]] - nums[s[i] - 1] + nums[t[i] - 1] - nums[t[i] - 2];
		if (s[i] + 1 == t[i]) v[i] /= 2;
	}
	for (int i = 1; i <= n; i ++ )
		if (pos[t[i] - 1] && pos[t[i] - 1] != i)
		{
			add(i, pos[t[i] - 1], nums[t[i] - 1] - nums[t[i] - 2]);
			add(pos[t[i] - 1], i, nums[t[i] - 1] - nums[t[i] - 2]);
			d[pos[t[i] - 1]] ++, d[i] ++ ;
		}
	
	memset(f, 0x3f, sizeof f);
	f[0] = 0;
	for (int root = 1; root <= n; root ++ )
		if (!st[root] && d[root] <= 1)
		{
			p.clear(); p.push_back(0);
			val.clear(); val.push_back(0);
			dfs(root);
			memset(g[0], 0x3f, sizeof g[0]);
			g[0][0][0] = g[0][0][1] = 0;
			for (int i = 1; i < p.size(); i ++ )
				for (int j = 0; j < N; j ++ )
				{
					g[i][j][0] = min(g[i - 1][j][0], g[i - 1][j][1]);
					if (j) g[i][j][1] = min(g[i - 1][j - 1][0], g[i - 1][j - 1][1] - val[i - 1]) + v[p[i]];
					else g[i][j][1] = 0x3f3f3f3f;
				}
			memset(tmp, 0x3f, sizeof tmp);
			for (int j = 0; j < p.size(); j ++ )
			{
				int res = min(g[p.size() - 1][j][0], g[p.size() - 1][j][1]);
				for (int k = N - 1; k >= j; k -- )
					tmp[k] = min(tmp[k], f[k - j] + res);
			}
			memcpy(f, tmp, sizeof tmp);
		}
	int res = 0x3f3f3f3f3f3f3f3f;
	for (int i = n - K; i <= n; i ++ ) res = min(res, f[i]);
	cout << m - res << '\n';
	return 0;
}
```
