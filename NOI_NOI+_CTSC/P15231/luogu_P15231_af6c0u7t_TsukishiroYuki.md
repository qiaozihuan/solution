我们只关心这起点与这 $2k$ 个点，因此将剩下的点直接缩掉，对这些点重建图。这个时候，对于每个点对，我们可以指定是第一个点不让走还是第二个点不让走，然后暴力跑即可。时间复杂度 $\mathcal{O}(n+m+2^kk^2)$，无法通过。

考虑状压 dp。设 $dp_{u,S}$ 表示我外层枚举到 $S$ 这个状态时，$u$ 是否可达，可以 bitset 优化转移，但是空间爆了。

于是将这两种结合起来。前 $k-6$ 个点的状态暴力枚举，最后 $6$ 个点压进一个 `unsigned long long` 内即可。时间复杂度 $\mathcal{O}(n+m+\frac{2^kk^2}{w})$，空间复杂度 $\mathcal{O}(n+m+k)$。

代码奇丑无比，看一乐呵就好。

```cpp
#include <bits/stdc++.h>

using namespace std;

typedef long long ll;
typedef unsigned long long ull;

const int MAXN = 3e5 + 10;
const int MAXM = 5e5 + 10;

struct node {
	int v, nxt;
	node(int v = 0, int nxt = 0) : v(v), nxt(nxt) {}
} e[MAXM]; int head[MAXN], tot;

inline 
void add(int u, int v) {
	e[++tot] = node(v, head[u]), head[u] = tot;
}

int n, m, k, l[25], r[25]; bool t[MAXN];

vector<int> g[51]; int d[51], td[51]; bool vis[MAXN];

int id[MAXN], cnt; bool ban[51], res[51];

ull dp[51], mask[51];

int main() {
	scanf("%d%d%d", &n, &m, &k), *t = 1;
	for (int i = 1, u, v; i <= m; i++) scanf("%d%d", &u, &v), add(u, v);
	for (int i = 0; i < k; i++) scanf("%d%d", &l[i], &r[i]), t[l[i]] = t[r[i]] = 1;
	for (int i = 0; i <= n; i++) if (t[i]) id[i] = cnt++;
	for (int i = 0; i <= n; i++) {
		if (!t[i]) continue;
		queue<int> q; q.emplace(i);
		for (int u; !q.empty(); ) {
			u = q.front(), q.pop();
			if (vis[u]) continue; vis[u] = 1;
			for (int _ = head[u]; _; _ = e[_].nxt) {
				int v = e[_].v;
				if (t[v]) g[id[i]].emplace_back(id[v]);
				else q.emplace(v);
			}
		}
		for (int j = 0; j <= n; j++) vis[j] = 0;
	}
	for (int i = 0; i < cnt; i++) {
		sort(g[i].begin(), g[i].end());
		g[i].erase(unique(g[i].begin(), g[i].end()), g[i].end());
		for (int j : g[i]) ++d[j];
	}
	if (k <= 6) {
		for (int i = 0; i < cnt; i++) {
			for (int s = 0; s < 1 << k; s++) mask[i] |= 1llu << s;
		}
		for (int i = 0; i < k; i++) {
			for (int s = 0; s < 1 << k; s++) {
				if (s >> i & 1) { if (mask[id[r[i]]] >> s & 1) mask[id[r[i]]] ^= 1llu << s; }
				else { if (mask[id[l[i]]] >> s & 1) mask[id[l[i]]] ^= 1llu << s; }
			}
		}
		dp[0] = mask[0];
		queue<int> q;
		for (int i = 0; i < cnt; i++) if (!d[i]) q.emplace(i);
		for (int u; !q.empty(); ) {
			u = q.front(), q.pop();
			for (int v : g[u]) {
				dp[v] |= dp[u] & mask[v];
				if (!--d[v]) q.emplace(v);
			}
		} 
		for (int i = 0; i < cnt; i++) if (dp[i]) res[i] = 1;
	} else {
		for (int i = 0; i < cnt; i++) td[i] = d[i];
		for (int S = 0; S < 1 << k - 6; S++) {
			for (int i = 0; i < cnt; i++) ban[i] = 0;
			for (int i = 0; i < k - 6; i++) {
				if (S >> i & 1) ban[id[l[i]]] = 1;
				else ban[id[r[i]]] = 1;
			}
			for (int i = 0; i < cnt; i++) mask[i] = 0;
			for (int i = 0; i < cnt; i++) {
				for (int s = 0; s < 64; s++) mask[i] |= 1llu << s;
			}
			for (int i = 0; i < 6; i++) {
				for (int s = 0; s < 64; s++) {
					if (s >> i & 1) { if (mask[id[r[k - i - 1]]] >> s & 1) mask[id[r[k - i - 1]]] ^= 1llu << s; }
					else { if (mask[id[l[k - i - 1]]] >> s & 1) mask[id[l[k - i - 1]]] ^= 1llu << s; }
				}
			}
			for (int i = 0; i < cnt; i++) dp[i] = 0;
			dp[0] = mask[0];
			queue<int> q;
			for (int i = 0; i < cnt; i++) d[i] = td[i];
			for (int i = 0; i < cnt; i++) if (!d[i]) q.emplace(i);
			for (int u; !q.empty(); ) {
				u = q.front(), q.pop();
				for (int v : g[u]) {
					if (!ban[u] && !ban[v]) dp[v] |= dp[u] & mask[v];
					if (!--d[v]) q.emplace(v);
				}
			} 
			for (int i = 0; i < cnt; i++) if (dp[i]) res[i] = 1;
		}
	}
	for (int i = 0; i <= n; i++) {
		if (!t[i] || !res[id[i]]) continue;
		queue<int> q; q.emplace(i);
		for (int u; !q.empty(); ) {
			u = q.front(), q.pop();
			if (vis[u]) continue; vis[u] = 1;
			for (int _ = head[u]; _; _ = e[_].nxt) if (!t[e[_].v]) q.emplace(e[_].v);
		}
	}
	vector<int> ans;
	for (int i = 1; i <= n; i++) if (vis[i]) ans.emplace_back(i);
	printf("%u\n", ans.size());
	for (int u : ans) printf("%d ", u);
}
```
