说句闲话：考场的时候只会状压 DP 然后 T 了。

首先我们考虑二分，转化为一个判定问题。

然后考虑对每个点 $u$ 求出最晚种树时间 $r_u$，这个可以再套一个二分或者推式子，按照 $k\ge0$ 与 $k<0$ 分类讨论即可。

那么这时如果我们不考虑祖孙关系的限制那么可以直接贪心，具体地，我们求出 $s_i$ 表示 $r_u\le i$ 的 $u$ 个数，那么对于所有 $i$ 都有 $s_i\le i$ 当且仅当存在可行方案。

> $\Longrightarrow$：我们按照 $r_u$ 从小到大贪心，$s_i\le i$ 保证了我们不会出现来不及种树的情况。

> $\Longleftarrow$：既然我们对于每个点都可以及时种树，那么 $r_u\le i$ 的点一定是 $i$ 时间及之前就被种下了，所以一定有 $s_i\le i$。

现在加入了祖孙关系的限制，注意到我们直接 DFS 整棵树，对每个节点 $u$ 更新 $r_u=\min_{v\text{ 是 }u\text{ 的子节点}}(r_u,r_v)$，然后忽略祖孙关系贪心，那么可以得到正确的结果。

为什么呢？假设我们的方案中 $u,v$ 两个点中 $u$ 是 $v$ 的祖先，并且贪心得到的种树时间 $t_u,t_v$ 满足 $t_u>t_v$，即违反了祖先先种树的限制，那么可以知道 $t_v<t_u\le r_u\le r_v$，那么直接交换 $t_u,t_v$ 显然就可以了。

时间复杂度 $O(n\log^2V)$，但是可以做到 $O(n\log V)$。

代码：

```cpp
#include <cstdio>
using namespace std;
typedef long long ll;
const int N = 100005;
struct Edge {
	int v, next;
} edge[2 * N];
int head[N];
int cnt;
void add_edge(int u, int v) {
	cnt++;
	edge[cnt].v = v;
	edge[cnt].next = head[u];
	head[u] = cnt;
}
ll a[N];
int b[N], c[N];
__int128 ddl[N];
__int128 high(int u, __int128 x) {
	if (c[u] >= 0) {
		return b[u] * x + x * (x + 1) / 2 * c[u];
	} else {
		if (x <= ddl[u]) {
			return b[u] * x + x * (x + 1) / 2 * c[u];
		} else {
			return b[u] * ddl[u] + ddl[u] * (ddl[u] + 1) / 2 * c[u] + (x - ddl[u]);
		}
	}
}
bool enough(int u, __int128 x, __int128 target) {
	if (c[u] >= 0) {
		return b[u] * x + x * (x + 1) / 2 * c[u] <= target;
	} else {
		if (x <= ddl[u]) {
			return b[u] * x + x * (x + 1) / 2 * c[u] <= target;
		} else {
			return b[u] * ddl[u] + ddl[u] * (ddl[u] + 1) / 2 * c[u] + (x - ddl[u]) <= target;
		}
	}
}
int max(int a, int b) {
	return a > b ? a : b;
}
int min(int a, int b) {
	return a < b ? a : b;
}
int n, r[N], s[N];
void dfs(int u, int fa) {
	for (int v, i = head[u]; i != 0; i = edge[i].next) {
		v = edge[i].v;
		if (v != fa) {
			dfs(v, u);
			r[u] = min(r[u], r[v]);
		}
	}
}
bool check(int x) {
	if (x < n) {
		return false;
	}
	for (int u = 1; u <= n; u++) {
		__int128 target = high(u, x) - a[u];
		if (target < 0) {
			return false;
		}
		r[u] = 1;
		for (int i = 29; i >= 0; i--) {
			if (r[u] + (1 << i) <= x && enough(u, r[u] + (1 << i) - 1, target)) {
				r[u] += 1 << i;
			}
		}
	}
	dfs(1, 0);
	for (int i = 1; i <= n; i++) {
		s[i] = 0;
	}
	for (int u = 1; u <= n; u++) {
		if (r[u] < 1) {
			return false;
		}
		s[min(r[u], n)]++;
	}
	int sum = 0;
	for (int i = 1; i <= n; i++) {
		sum += s[i];
		if (sum > i) {
			return false;
		}
	}
	return true;
}
int main() {
	scanf("%d", &n);
	for (int i = 1; i <= n; i++) {
		scanf("%lld %d %d", &a[i], &b[i], &c[i]);
		if (c[i] < 0) {
			ddl[i] = (b[i] - 1) / (-c[i]);
		}
	}
	for (int u, v, i = 1; i < n; i++) {
		scanf("%d %d", &u, &v);
		add_edge(u, v);
		add_edge(v, u);
	}
	int ans = 1073741823;
	for (int i = 29; i >= 0; i--) {
		if (check(ans ^ (1 << i))) {
			ans ^= 1 << i;
		}
	}
	printf("%d", ans);
	return 0;
}
```
