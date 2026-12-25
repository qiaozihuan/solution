## 分析
题意：给定一个 $n$ 个点的无向完全图，点 $i$ 和点 $j$ 之间的边权为 $\min(P_i \mod P_j,P_j \mod P_i)$。求最小生成树。

首先，对于 $P$ 相同的点均可以删掉，因为它们之间的边权均为 $0$。

我们钦定 $P_i<P_j$。那么 $i$ 之间的边权即为 $\min(P_i,P_j \mod P_i)$。发现 $P_i$ 一定是大于 $P_j \mod P_i$。所以它们之间的边权就是 $P_j \mod P_i$。

于是我们对 $P$ 排个序，就消去了边权里的 $\min$。此时，对了 $i<j$，为了使边权更小，需要满足 $P_j\mod P_i$ 更小。对于每个 $i$，我们枚举其倍数 $kP_i$，然后求出 $[kP_i,(k+1)P_i)$ 内最小的 $P_j$，并由 $i$ 向 $j$ 连边。由调和级数可知，这样我们最多有 $O(n\ln V)$ 条边，其中 $V$ 是值域。直接排序跑 Kruskal，时间复杂度 $O(n\log^2 V\alpha(n))$，可以通过。注意使用路径压缩和按秩合并优化并查集。

考虑如何证明这么连边正确的。对于 $P_i$，若连接的不是 $[kP_i,(k+1)P_i)$ 内最小的 $P_j$，而连接的是另一个更大的 $P_m$，那么边权为 $P_m-kP_i$。而连接 $i,j$ 和 $j,m$ 的边权为 $P_m-P_j\lfloor{\frac{P_m}{P_j}}\rfloor+P_j-kP_i$。比较这两个式子。由于 $P_m>P_j$，$(1-\lfloor{\frac{P_m}{P_j}}\rfloor)P_j\leq0$ 可得连接 $i,j$ 和 $j,m$ 的边权更小，于是就证完了。

## 代码
```cpp
#include <bits/stdc++.h>
using namespace std;
const int N = 1e5 + 5;
int a[N], n, f[N], sz[N], mx; struct Edge { int u, v, w; }; vector <Edge> e;
bool cmp(Edge a, Edge b) { return a.w < b.w; }
int Find(int x) { return x == f[x] ? x : (f[x] = Find(f[x])); }
int Kruskal() {
	int cnt = 0, ans = 0;
	for(auto x : e) {
		if(cnt == n - 1) return ans;
		int u = Find(x.u), v = Find(x.v), w = x.w;
		if(u != v) {
			if(sz[u] > sz[v]) u ^= v, v ^= u, u ^= v;
			f[u] = v, sz[v] += sz[u], cnt++, ans += w;
		}
	}
	return ans;
}
int main() {
	scanf("%d", &n);
	for(int i = 1; i <= n; i++) { scanf("%d", &a[i]); mx = max(mx, a[i]); }
	sort(a + 1, a + n + 1); n = unique(a + 1, a + n + 1) - a - 1;
	for(int i = 1; i <= n; i++) sz[i] = 1, f[i] = i;
	for(int i = 1; i < n; i++) {
		for(int k = 1; k * a[i] <= mx; k++) {
			int j = lower_bound(a + i + 1, a + n + 1, k * a[i]) - a;
			if(j <= n && a[j] < (k + 1) * a[i]) e.push_back({i, j, a[j] % a[i]});
		}
	}
	sort(e.begin(), e.end(), cmp);
	printf("%d\n", Kruskal());
	return 0;
}
```
