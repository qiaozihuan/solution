## P7011

### 题意

你有一棵 $n$ 个点的树还有值 $s$，初始时 $s = 0$。树上每个点又有参数 $a_i$，表示：

+ 如果 $a_i = 0$，那么什么也不会发生。

+ 如果 $a_i > 0$，那么第一次抵达点 $i$ 时，$s$ 会加上 $a_i$。

+ 如果 $a_i < 0$，那么第一次抵达点 $i$ 时，$s$ 会减去 $a_i$。

初始时在点 $1$，请问在 $s$ 始终非负的情况下能不能到达点 $t$。

### 标签

思维，dp

### 做法

添加一个 $t$ 的儿子，参数为 $+\infty$，问题就变成了 $s$ 的最大值能不能达到 $+\infty$。

首先考虑一个暴力的 dp：$f_{u, x}$ 表示在 $u$ 子树内，在 $s = x$ 的初始条件下，最多能额外增加多少。最终的结果就是 $f_{1, 0}$ 是否是 $+\infty$。

显然 $f_{u, x}$ 是在 $u$ 固定时是关于 $x$ 单调不减的，并且具有有限个分界点，只需要关注那些与上一项 $f_{u, x - 1}$ 不同的 $f_{u, x}$。

于是就可以通过这样的 $x$ 和 $f_{u, x}$ 完全描述子树 $u$ 的状态。先考虑如何在子树已经合并的情况下在这样的描述中更新 $a_u$ 的影响。

+ 当 $a_u > 0$ 时，新增一个 $(x, f_{u, x})$ 的一对 $(0, a_u)$

+ 当 $a_u < 0$ 时。初始进入 $u$ 时所需的 $s$ 至少为 $x' = -a_u$，进入后 $s$ 会增加 $f_{u, x}' = a_u$。以 $x$ 从小到大的顺序遍历子树合并后的二元组 $(x, y)$，如果 $x \ge x'$ 或者 $f_{u, x}' < 0$，就让 $x' = \max\{x', x - f_{u, x}'\}, f_{u, x}' = f_{u, x}' + y$，否则再遍历也不会增加任何收益，不需要再遍历了。如果 $f_{u, x}' > 0$，那么最后再在 $(x, f_{u, x})$ 的集合中加入 $(x', f_{u, x}')$

接下来考虑如何合并子树。发现对于两个子树的二元组 $(x, f_{u, x})$ 与 $(y, f_{v, y})$ 可以合并的条件是走完一棵子树后能用这棵子树提供的收益更新另外一棵子树，相当于区间 $[x, x + f_{u, x}]$ 与区间 $[y, y + f_{v, y}]$ 有交，这样合并之后的二元组就变成了 $(\min\{x, y\}, f_{u, x} + f_{v, y})$。在每次对于 $a_u < 0$ 的 $u$ 进行更新 $a_u$ 的影响时不断用堆不断取出并合并 $x$ 最小的二元组即可。

### 代码

```cpp
//#pragma GCC optimize("Ofast")
#include <stdio.h>
#include <vector>
#include <queue>
typedef long long lld;
using namespace std;
const int N = 400010;
int T;
int n, t;
vector<int> G[N];
struct node {
	lld x, y;
	int id;
} a[N];
inline bool operator < (const node &x, const node &y) {
	if (y.x <= y.y && x.x > x.y) return 1;
	if (y.x > y.y && x.x <= x.y) return 0;
	if (x.x <= x.y) return x.x > y.x;
	return x.y < y.y;
}
int fa[N];
inline void dfs(int u, int f) {
	fa[u] = f;
	for (int v : G[u])
		if (v != f) dfs(v, u);
}
int ffa[N];
inline int find(int u) {
	return (ffa[u] ^ u) ? (ffa[u] = find(ffa[u])) : u;
}
priority_queue<node> pq;
bool vis[N];
int main() {
	scanf("%d", &T);
	for (; T --; ) {
		scanf("%d%d", &n, &t);
		for (int i = 1; i <= n; ++ i) vector<int>().swap(G[i]), fa[i] = 0;
		lld p;
		for (int i = 1; i <= n; ++ i) {
			scanf("%lld", &p);
			if (p > 0) a[i] = {0, p, i};
			else a[i] = {-p, 0, i};
			if (i == t) a[i].y = 0x3f3f3f3f3f3f3f3fll;
		}
		for (int i = 1, u, v; i < n; ++ i) {
			scanf("%d%d", &u, &v);
			G[u].push_back(v);
			G[v].push_back(u);
		}
		dfs(1, 0);
		for (int i = 1; i <= n; ++ i) pq.push(a[i]), ffa[i] = i, vis[i] = 0;
		vis[1] = 1;
		for (int u; pq.size(); ) {
			u = pq.top().id; pq.pop();
			if (!vis[u]) {
				vis[u] = 1;
				int v = find(fa[u]);
				a[v].x = max(a[v].x, a[v].x - a[v].y + a[u].x);
				a[v].y = max(a[u].y, a[u].y - a[u].x + a[v].y);
				ffa[u] = v;
				pq.push(a[v]);
			}
		}
		puts(a[1].x ? "trapped" : "escaped");
	}
}
```
