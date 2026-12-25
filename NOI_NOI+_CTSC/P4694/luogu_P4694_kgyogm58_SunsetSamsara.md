## P4694 [PA2013] Raper

### 题意

有 $k$ 个物品需要加工，可以进行第一个、第二个加工步骤，第 $i$ 天进行第一个操作的代价是 $a_i$，进行第二个操作的代价是 $b_i$。每天可以且仅可以同时对一个物品进行第一个操作并对一个物品（可以相同）进行第二个操作。必须先进行第一个操作再进行第二个，问 $n$ 个物品加工完所需的最小代价。

### 标签

模拟费用流，wqs 二分。

### 做法

首先考虑朴素地建费用流。从源点向 $s$ 连边，容量为 $k$，代价为 $0$，表示有 $n$ 个物品；$s$ 向 $i$ 连边，容量为 $1$，代价为 $a_i$，表示进行第一个操作；从 $i$ 向汇点连边，容量为 $1$，代价为 $b_i$，表示进行第二个操作；再从 $i$ 向 $i + 1$ 连边，容量为 $+\infty$，代价为 $0$，表示将进行过第一个操作但未进行过第二个操作的物品保留到 $i + 1$ 天。

注意到可以建模为模拟费用流，所以费用关于流量具有凸性，即答案关于选取的物品数量是凸的，可以使用 wqs 二分。于是二分惩罚，对 $b$ 加上惩罚，就不需要考虑 $k$  的限制了。问题就变成了选择点使得代价最小。

考虑模拟费用流，回到原来费用流的图，从 $1$ 到 $n$ 添加点，在新增一个点 $i$ 时发现有如下几种情况：

+ 增广路 $s \rightarrow j \rightarrow i \rightarrow t$：表示对于一个物品在第 $j$ 天进行操作一，第 $i$ 天进行操作二。考虑惩罚 $c$，增广路对答案的贡献是 $b_i - c + v$，其中 $v$ 表示最小的未进行操作的 $a$。

+ 负环 $t \rightarrow j \rightarrow i \rightarrow t$：表示将一个原本在第 $j$ 天进行操作二的物品延缓到在第 $i$ 天进行操作二。考虑惩罚 $c$，增广路对答案的贡献是 $(b_i - c) - (v - c)$，其中 $v$ 表示最小的进行了操作的 $b$。

+ 负环 $s \rightarrow j \rightarrow i \rightarrow s$：表示将一个原本在第 $j$ 天进行操作一的物品延缓到在第 $i$ 天进行操作一。但是，既然能有负环，说明 $i - 1$ 向 $i$ 的边有流量，而新加入第 $i$ 个点时，如果 $i - 1$ 向 $i$ 的边有流量就说明第 $i$ 个点或之后有一个被匹配了的 $b$。因为当前第 $i$ 个点是最后一个点，因此只能是点 $i$ 的 $b$ 被匹配了，转化为第一种增广路的情况。

把需要维护的最小贡献（未进行操作的 $a$、进行了操作的 $b - c$）扔进小根堆里，每次取出最小的贡献，检查取出点数与 $k$ 的大小关系进行 wqs 二分即可。

### 代码

```cpp
#include <time.h>
#include <math.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <iostream>
#include <algorithm>
#include <string>
#include <vector>
#include <queue>
#include <deque>
#include <map>
#include <set>
typedef long long lld;
using namespace std;
const int N = 500010;
int k, n;
lld a[N], b[N];
struct node {
	lld val;
	int cnt;
};
inline bool operator < (const node &x, const node &y) {
	return x.val > y.val;
}
inline pair<lld, int> calc(lld t) {
	lld sum = 0;
	int cnt = 0;
	priority_queue<node> pq;
	for (int i = 1; i <= n; ++ i) {
		pq.push(node{a[i], 1});
		node u = pq.top();
		if (b[i] + u.val < t) {
			sum += b[i] - t + u.val;
			cnt += u.cnt;
			pq.pop();
			pq.push(node{-b[i] + t, 0});
		}
	}
//	printf("%lld: %d\n", t, cnt);
	return make_pair(sum, cnt);
}
int main() {
	scanf("%d%d", &n, &k);
	for (int i = 1; i <= n; ++ i) scanf("%lld", a + i);
	for (int i = 1; i <= n; ++ i) scanf("%lld", b + i);
	lld l = -0x3f3f3f3f3f3fll, r = 0x3f3f3f3f3f3fll, mid;
	lld ans = 0x3f3f3f3f3f3f3f3fll;
	pair<lld, int> res;
	for (; l < r; ) {
		mid = (l + r + 1) >> 1;
		res = calc(mid);
		if (res.second > k) r = mid - 1;
		else l = mid, ans = min(ans, res.first);
	}
	printf("%lld\n", ans + r * k);
}
```
