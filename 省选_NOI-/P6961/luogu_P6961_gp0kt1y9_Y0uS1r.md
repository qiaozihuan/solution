我们枚举一条边，并钦定它是第 $k$ 大。设这条边的权值是 $w$，我们将 $<w$ 的边边权设为 $0$，将 $\geq w$ 的边边权设为 $x-w$，直接跑最短路，则我们认为 $dis_n+kw$ 为这次钦定的答案。

考虑这个答案和实际答案的关系：
* 若这条边就是第 $k$ 大的边，则答案就是实际答案。
* 若这条边为第 $k^{'}<k$ 大的边，则这时候等价于第 $1\sim k^{'}$ 大的边边权不变，$k^{'}+1\sim k$ 大的边边权变大为 $w$，故答案 $\geq$ 实际答案。
* 若这条边为第 $k^{'}>k$ 大的边，则有一些不用支付费用的边支付了，故答案还是 $\geq$ 实际答案。

综上所述，我们这么跑出来的最短路始终大于等于实际答案，而由于我们只要经过的边数 $\geq k$，则一定有第 $k$ 大的边，因此一定有一次求出了实际答案。

最后，如果我们经过了 $<k$ 条边，直接在原图上跑最短路并取 $\min$ 即可。

时间复杂度 $\mathcal O(m^2\log n)$。
:::success[代码]
```cpp
#include <bits/stdc++.h>
using namespace std;
const int N = 3005; typedef long long ll; const ll inf = 1e18;
struct Node { int v; ll w; bool operator < (const Node &r) const { return r.w < w; } }; vector <Node> e[N];
int n, m, k; ll a[N], dis[N]; bool vis[N]; priority_queue<Node> q;
ll dijkstra(ll t) {
	for(int i = 1; i <= n; i++) dis[i] = inf, vis[i] = false;
	dis[1] = 0; q.push({1, 0});
	while(!q.empty()){
		int u = q.top().v; q.pop(); if(vis[u]) continue ; vis[u] = true;
		for(auto x : e[u]) {
			int v = x.v; ll w = max(0ll, x.w - t);
			if(dis[v] > dis[u] + w) {
				dis[v] = dis[u] + w;
				q.push({v, dis[v]});
			}
		}	
	}
	return dis[n];
}
int main() {
	scanf("%d%d%d", &n, &m, &k);
	for(int i = 1; i <= m; i++) {
        int u, v; scanf("%d%d%lld", &u, &v, &a[i]);
        e[u].push_back({v, a[i]}); e[v].push_back({u, a[i]});
	}
    ll ans = dijkstra(0);
	for(int i = 1; i <= m; i++) ans = min(ans, dijkstra(a[i]) + k * a[i]);
	printf("%lld\n", ans);
	return 0;
}
```
