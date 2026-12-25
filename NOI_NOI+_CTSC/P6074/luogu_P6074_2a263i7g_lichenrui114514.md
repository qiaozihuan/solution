# P6074 最小路径

## 题解

首先看到 $\frac{\sum a_i}{\sum b_i}$，可以容易想到01分数规划（[没学过可以看一下](http://oi-wiki.com/misc/frac-programming/)）+ 二分答案求解。

- 先将原式 $\frac{\sum a_i}{\sum b_i} \le mid$ 转化为 $\sum(a_i + mid \times b_i) \le 0$ 的形式。
  
- 这样我们就可以将点权转化为 $v_i = a_i - mid \times b_i$。
  

那么接下来难点就在于求长为 $m$ 的路径上的点权和最小值。

我们发现，树上的路径存在以下两种情况：

- 一条自下而上的链；
  
- 一条先向上在向下的链。
  

我们可以考虑树形DP，设 $f_{i,j}$ 表示从节点 $i$ 向下延申长度为 $j$ 的路径上的最小点权和，则有以下状态转移方程：

$$
f_{i, j} = \begin{cases} v_i & j = 0 \\ f_{son, j - 1} & j > 0 \end{cases}
$$

其中 $son$ 表示 $i$ 的子节点。

而最小值就等于

$$
\min (f_{i, m}, f_{i, j} + f_{son, m - j - 1}) (len_i \ge m, j) (0 \le m - j - 1 \le len_{son})
$$

其中 $len_i$ 表示已 $i$ 为起点向下延申的最长路径的长度。

这样做的时间复杂度为 $O(nm)$，显然 TLE。

所以我们考虑对其优化，我们设 $g_{i, j}$ 表示从根节点从向节点 $i$ 在向下延申长度为 $j$ 的路径上的最小点权和，这样不难发现 $f_{i,j} = g_{i, j} - g_{father,0}$。

这样表示后，我们就可以发现 $g_{i,j} = g_{son,j - 1}$，也就是说 $i$ 的状态与其子节点有重合，所以我们考虑长链剖分优化（[没学过可以看一下](http://oi-wiki.com/graph/hld/)），将重合状态合并。

我们就可以用指针优化空间与时间，时间复杂度 $O(n)$，空间复杂度 $O(n)$。

## AC code

```cpp
#include <iostream>
#include <vector>
#define INF 1e9
#define maxn 200005
using namespace std;
int n, m, x, y, mx_len;
int len[maxn];
int son[maxn];
int a[maxn], b[maxn];
double v[maxn];
double res, dp[maxn];
double *nxt, *f[maxn];
vector<int> G[maxn];
void DFS_1 (int x, int fa);
void DFS_2 (int x, int fa);
double binary_search (double l, double r);
int main() {
	ios::sync_with_stdio (false);
	cin.tie (nullptr);
	cin >> n >> m;
	for (int i = 1; i <= n; i++) cin >> a[i];
	for (int i = 1; i <= n; i++) cin >> b[i];
	for (int i = 2; i <= n; i++) {
		cin >> x >> y;
		G[x].push_back (y);
		G[y].push_back (x);
	}
	len[0] = -1;
	DFS_1 (1, 0);
	if (mx_len < m) return cout << "-1\n", 0;    // 判断最长链是否大于 m
	printf ("%.2lf\n", binary_search (0, 2000) );    // 二分答案
	return 0;
}
void DFS_1 (int x, int fa) {
// 预处理出最长链以及长孩子
	for (auto &y : G[x]) {
		if (y == fa) continue;
		DFS_1 (y, x);
		mx_len = max (mx_len, len[x] + len[y] + 1);
		if (len[y] > len[son[x]])
			len[x] = len[y] + 1, son[x] = y;
	}
	mx_len = max (mx_len, len[x]);
}
void DFS_2 (int x, int fa) {
// DP 的长链剖分优化
	f[x][0] = f[fa][0] + v[x];
	if (son[x]) {
		f[son[x]] = f[x] + 1;
		DFS_2 (son[x], x);
		// 合并状态
	}
	for (auto &y : G[x]) {
		if (y == son[x] ||
		    y == fa) continue;
		f[y] = nxt;
		nxt += len[y] + 1;
		DFS_2 (y, x);
		for (int i = 0; i <= len[y]; i++) {
			int len_x = m - i - 1;
			if (len_x < 0 || len_x > len[x]) continue;
			double fx = f[x][len_x] -  f[fa][0] ;
			double fy = f[y][i] - f[x][0];
			res = min (res, fx + fy);
			// 求情况二的路径的最小点权和
		}
		for (int i = 0; i <= len[y]; i++)
			f[x][i + 1] = min (f[x][i + 1], f[y][i]);
			// 状态转移
	}
	if (len[x] >= m) res = min (res, f[x][m] - f[fa][0]);
	// 求情况一的路径的最小点权和
}
double binary_search (double l, double r) {
// 二分答案
	for (int k = 1; k <= 30; k++) {
		double mid = (l + r) / 2.0;
		for (int i = 1; i <= n; i++)
			v[i] = (double) a[i] - mid * (double) b[i];
			// 计算点权
		f[0] = dp, f[1] = dp + 1;
		nxt = dp + len[1] + 2;
		res = INF;
		DFS_2 (1, 0);
		// DP
		if (res <= 0) r = mid;
		else l = mid;
	}
	return l;
}
```
