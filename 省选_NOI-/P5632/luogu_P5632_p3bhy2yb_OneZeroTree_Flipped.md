# 前言
我是一个蒟蒻，欢迎卡数据。
# 题目大意
给定一张 $n$ 个点 $m$ 条边的无向带权图，求其全局最小割的边权和。若图不连通，输出 $0$。

数据范围：$n \le 600$，$m \le \frac{n(n-1)}{2}$，边权之和 $\le 10^9$。

# 算法背景
在图论中，最小割 通常有两种形式：

1. $s$-$t$ 最小割：指定源汇点的最小割，可通过最大流算法（如 Dinic）求解。

2. 全局最小割：所有点对之间割的最小值，朴素做法需枚举所有点对作为源汇，复杂度为 $O(n \cdot \text{MaxFlow})$，在稠密图上有点那啥。

1995 年，Mechthild-Stoer 和 Frank-Wagner 提出了一种**不依赖最大流**的直接求解全局最小割的算法，简称 Stoer-Wagner 算法。该算法思路简洁，时间复杂度为 $O(n^3)$，特别适合处理稠密图上的全局最小割问题。

# 核心思想
Stoer-Wagner 算法的核心基于以下事实：

> 对于任意无向图 $G=(V,E)$，任取两点 $s,t \in V$，全局最小割要么是 $s$ 和 $t$ 分离的最小割，要么存在于 将 $s$ 与 $t$ **合并后**的图 $G/{s,t}$ 中。

因此，算法反复执行以下两步：

- 找到一对点 $(s,t)$ 并计算它们分离的最小割（称为阶段割）。

- 将 $s$ 与 $t$ 合并为一个点，更新与这两点相连的边的边权，然后在缩点后的图上继续寻找。

当图中只剩一个点时，过程中得到的所有阶段割的最小值即为全局最小割。

# 算法流程
## 数据结构
- 邻接矩阵 `adj[u][v]` 记录两点间边权和（若有多条边则累加）。

- 数组 `vertex` 保存当前图中还存在的顶点编号。

- 数组 `weight[v]` 记录在当前阶段中顶点 $v$ 到已选集合 $A$ 的总边权。

## 过程
每一阶段的目标是找到一对点 $(s,t)$，并计算将 $t$ 从图中分离出去的割值。

1. 初始化集合 $A = \varnothing$。

2. 重复 $n$ 次（$n$ 为当前剩余点数）：

    - 找到不在 $A$ 中且 weight 最大的顶点 $u$，将其加入 $A$。

    - 若 $u$ 是本轮最后加入的点，则它就是 $t$，倒数第二个加入的点是 $s$。

    - 否则，更新其他不在 $A$ 中的顶点 $v$ 的权值：`weight[v] += adj[u][v]`。

3. 此时 $t$ 的 `weight[t]` 即为将 $t$ 从图中分离出去的割值（即阶段割）。

4. 用该阶段割更新全局最小割答案。

5. 合并 $s$ 与 $t$：将所有与 $t$ 相连的边权加到 $s$ 上，然后删除 $t$（从 vertex 中移除）。

## 算法正确性证明
**引理 1**：在上述阶段过程中，最后选出的两个点 $s$ 与 $t$ 之间的最小割等于 `weight[t]`。

证明思路（归纳法）：

- 考虑过程中每一步加入的点，证明任意一个将 $s$ 与 $t$ 分开的割的权值都不小于 `weight[t]`。

- 详细证明可参考 Stoer 与 Wagner 的原始论文（见参考文献）。

**引理 2**：全局最小割要么是某一次阶段割，要么是缩点后图的最小割。

- 由于 $s$ 与 $t$ 可能不在同一最小割的两侧，则最小割在缩点图中依然存在；若在两侧，则阶段割恰为最小割。

综上，经过 $n-1$ 次阶段操作后，记录的所有阶段割的最小值即为全局最小割。

### 不连通的情况

若原图本身不连通，最小割为 $0$。

在执行算法前进行一次 BFS/DFS 检查连通性，若不连通直接输出 $0$，可避免不必要的计算。

## 复杂度分析
- 每一阶段内部需要 $O(n^2)$ 时间寻找最大权值顶点并更新权值。

- 共进行 $n-1$ 个阶段。

- 总时间复杂度：$O(n^3)$，空间复杂度：$O(n^2)$。

对于 $n \le 600$，$O(n^3) \approx 2.16 \times 10^8$ 次操作，在常数较小时可以通过本题。

# AC code
::::success[AC code]
```cpp
#include <bits/stdc++.h>
using namespace std;
int find(vector<int>& parent, int x) {
	if (parent[x] != x) parent[x] = find(parent, parent[x]);
	return parent[x];
}
void unite(vector<int>& parent, int x, int y) {
	x = find(parent, x);
	y = find(parent, y);
	if (x != y) parent[y] = x;
}
long long swa(int n, vector<vector<long long>>& g) {
	if (n <= 1) return 0;
	vector<int> v(n);
	for (int i = 0; i < n; ++i) v[i] = i;
	long long best = LLONG_MAX;
	while (n > 1) {
		vector<long long> w(n, 0);
		vector<bool> used(n, false);
		int prev = -1;
		for (int i = 0; i < n; ++i) {
			int sel = -1;
			for (int j = 0; j < n; ++j) {
				if (!used[j] && (sel == -1 || w[j] > w[sel])) {
					sel = j;
				}
			}
			if (i == n - 1) {
				if (w[sel] < best) best = w[sel];
				for (int j = 0; j < n; ++j) {
					g[v[prev]][v[j]] += g[v[sel]][v[j]];
					g[v[j]][v[prev]] += g[v[j]][v[sel]];
				}
				v[sel] = v[n - 1];
				--n;
				break;
			}
			used[sel] = true;
			prev = sel;
			for (int j = 0; j < n; ++j) {
				if (!used[j]) {
					w[j] += g[v[sel]][v[j]];
				}
			}
		}
	}
	return best;
}
int main() {
	ios::sync_with_stdio(false);
	cin.tie(nullptr);
	int n, m;
	cin >> n >> m;
	if (n == 1) {
		cout << 0 << endl;
		return 0;
	}
	vector<vector<long long>> g(n, vector<long long>(n, 0));
	vector<int> parent(n);
	for (int i = 0; i < n; ++i) parent[i] = i;
	for (int i = 0; i < m; ++i) {
		int a, b, w;
		cin >> a >> b >> w;
		--a; --b;
		g[a][b] += w;
		g[b][a] += w;
		unite(parent, a, b);
	}
	int root = find(parent, 0);
	for (int i = 1; i < n; ++i) {
		if (find(parent, i) != root) {
			cout << 0 << endl;
			return 0;
		}
	}	
	long long ans = swa(n, g);
	cout << ans << endl;
	return 0;
}
```

::::

# 参考文献
1. Stoer, M., & Wagner, F. (1997). A simple min-cut algorithm. Journal of the ACM (JACM), 44(4), 585-591.

2. Cormen, T. H., Leiserson, C. E., Rivest, R. L., & Stein, C. (2009). Introduction to Algorithms (3rd ed.). MIT Press. Chapter 26: Maximum Flow.

::::info[AI 使用情况说明]
本文章在写作完成后使用了 DeepSeek 进行润色。
::::
