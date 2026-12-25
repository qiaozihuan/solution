**背景**：被神奇做法惊艳到了，写一篇题解记录一下，同时加深我对这题的理解。

### 前置知识

贪心，并查集，优先队列的应用。

### 朴素想法

枚举每个点，依次求出每个点的答案，发现使用二分答案和树形动态规划，即可做到 $O(n^2 V)$，其中 $V$ 为二分次数。不过复杂度爆炸，遗憾爆零。

### 正解

观察到一个简单的性质：对于点权最大的点 $x$，选取任何点和它合并为一个连通块都不会使答案变优，因此这个结点只能单独作战。同时，假如一个最优连通块包含 $p_x$，那么也一定包含 $x$，因为 $x$ 的加入不会使答案变劣。此时，我们可以将 $x$ 与 $p_x$ 进行合并，我们称之为捆绑点，合并可以使用并查集进行维护。连通块信息的记录可以使用优先队列。

于是我们抽象出最终算法：初始时每个点单独为连通块，每次从堆中选取平均点权 $perw$ 最大的连通块，记连通块根节点为 $root$，则 $ans_{root} = perw$，同时若其存在父节点，则将父节点所在连通块与该连通块进行合并，放入优先队列中。

时间复杂度显然为 $O(n \log n)$，可以通过本题测试数据。

### 代码

```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long double ld;
typedef long long ll;
const int N = 200005;
int n, p[N], f[N], w[N], num[N];
ld ans[N];
ll sum[N];
struct Node {
	int idx, num;
	ll sum;
	Node () {}
	Node (int idx, int num, ll sum) : idx(idx), num(num), sum(sum) {}
	bool operator < (const Node cmp) const {
		return (sum * cmp.num < cmp.sum * num);
	}
};
priority_queue <Node> pq;
int find(int x) {
	return (f[x] == x ? x : f[x] = find(f[x]));
}
int main(void) {
	scanf("%d", &n);
	for (int i = 2; i <= n; ++i)
		scanf("%d", &p[i]);
	for (int i = 1; i <= n; ++i)
		scanf("%d", &w[i]);
	for (int i = 1; i <= n; ++i)
		sum[i] = w[i], num[i] = 1, f[i] = i;
	for (int i = 1; i <= n; ++i)
		pq.push(Node(i, 1, w[i]));
	while (!pq.empty()) {
		int x = pq.top().idx;
		pq.pop();
		if (f[x] != x) continue;
		int y = find(p[x]);
		f[x] = y;
		ans[x] = (ld)sum[x] / num[x];
		if (p[x]) {
			sum[y] += sum[x];
			num[y] += num[x];
			pq.push(Node(y, num[y], sum[y]));
		}
	}
	for (int i = 1; i <= n; ++i)
		printf("%.12Lf\n", ans[i]);
	return 0;
}
```
