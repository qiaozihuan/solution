## 题意

[link](https://www.luogu.com.cn/problem/P3523)

## 题解

注意到答案具有单调性，考虑二分答案转换为判定性问题。即选择最小的点让所有点都被覆盖，一个点被覆盖当且仅当存在一个与他距离小于等于 $k$ 的点被选择。

令 $f_u$ 为 $u$ 的子树内离 $u$ 最远的且未被覆盖的关键节点和 $u$ 之间的距离，$g_u$ 为 $u$ 的子树内离 $u$ 最近的且被选择的节点和 $u$ 之间的距离。

特别地，若 $u$ 子树内不存在未被覆盖的节点，$f_u = -\infty$，若 $u$ 子树内不存在被选择的点，$g_u = \infty$。

因此有基本的转移 $f_u = \max_{v \in son_u}f_v+1$，$g_u = \min_{v \in son_u}g_v+1$。

当 $f_u + g_u \leq k$ 时，有转移 $f_u = -\infty$。这相当于 $u$ 子树内存在一个被选择的点能够覆盖一个未被覆盖的点。

当 $d_u = 1$ 且 $g_u > k$ 时，有转移 $f_u \leftarrow \max(f_u, 0)$，即这个时候点 $u$ 本身没有被覆盖。

最后，我们贪心地除根节点以外，只有在 $f_u = k$ 时才选择点 $u$。因为如果当 $f_u < k$ 就选择点 $u$ 一定不会优于选择点 $fa_u$，$fa_u$ 同样可以覆盖子树内未被覆盖的点，且 $fa_u$ 的覆盖范围还更大。

但是最后要特判根节点，如果最后根节点子树内还存在未被覆盖的点，就一定要选择根节点。

## Code

```cpp
// Problem: P3523
#include <bits/stdc++.h>
#define ll long long
#define sz(x) (int)x.size()
#define F(i, a, b) for (int i = (a); i <= (b); ++i)
#define D(i, a, b) for (int i = (a); i >= (b); --i)
using namespace std;
namespace IO {
#define typ ll
	inline typ rd() {
		typ x = 0; bool f = 1; char ch = getchar();
		while (ch < '0' || ch > '9') { if (ch == '-') f = 0; ch = getchar(); }
		while (ch >= '0' && ch <= '9') x = (x << 1) + (x << 3) + (ch ^ 48), ch = getchar();
		return (f ? x : (-x));
	}
	inline void wr(typ x) {
		if (x < 0) putchar('-'), x = -x;
		if (x < 10) putchar(x+'0');
		else wr(x / 10), putchar(x%10+'0');
	}
}
using namespace IO;
/*
f_u: u 的子树内离 u 最远的且未被覆盖的关键节点和 u 之间的距离。
g_u: u 的子树内离 u 最近的且被选择的节点和 u 之间的距离。
*/
const int N = 3e5 + 5, inf = 1e9;
int n, m, a[N], f[N], g[N], cnt;
vector<int> G[N];
void Dfs(int u, int p, int k) {
	f[u] = -inf, g[u] = inf;
	for (int v : G[u]) {
		if (v == p) continue;
		Dfs(v, u, k);
		f[u] = max(f[u], f[v] + 1);
		g[u] = min(g[u], g[v] + 1);
	}
	if (f[u] + g[u] <= k) f[u] = -inf;
	if (a[u] && g[u] > k) f[u] = max(f[u], 0);
	if (f[u] == k) f[u] = -inf, g[u] = 0, ++cnt;
}
bool check(int k) {
	cnt = 0, Dfs(1, 0, k);
	if (f[1] >= 0) ++cnt;
	return cnt <= m;
}
int main() {
	n = rd(), m = rd();
	F(i, 1, n) a[i] = rd();
	F(i, 1, n-1) {
		int u = rd(), v = rd();
		G[u].push_back(v), G[v].push_back(u);
	}
	int l = 0, r = N, mid, res = 0;
	while (l <= r) {
		mid = (l + r) >> 1;
		if (check(mid)) r = mid - 1, res = mid;
		else l = mid + 1;
	}
	wr(res), putchar('\n');
	return 0;
}
```
