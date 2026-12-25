# P9036 「KDOI-04」挑战 NPC Ⅲ 题解

## 题意回顾

求出 $ n $ 点 $ m $ 边的无向图的大小为 $ n-k $ 的最大独立集的个数。

多测，$ T $ 组数据。

$ 1 \le n \le 10^5 $，$ 0 \le m \le 10^5 $，$ 0 \le k \le \min\{n-1,18\} $，$ 1 \le T \le 10^4 $，$ \sum n, \sum m \le 10^6 $。

数据范围不会同时取到上界，若一个测试点内最大的 $ k $ 的到达一定数值后，该测试点的 $ T $ 会有很严的限制（具体见原题面）。

## 分析

因为需要计算每个点的度数，先用 `set` 处理掉重边。

一般图最大独立集问题没有多项式时间做法，突破口在于 $ k $ 很小。

我们可以考虑不选哪些点，每条边都必须至少有一个端点被是不选的点，即选出 $ k $ 个点覆盖所有边，即找到大小为 $ k $ 的点覆盖集。

如果一个点的度数大于 $ k $，则这个点必须被选入点覆盖集，因为如果不选入的话为了覆盖这个点的所有连边，需要超过 $ k $ 个点选入点覆盖集，与大小为 $ k $ 矛盾。

实现时，我们每次找到一个度数大于 $ k $ 的点选入点覆盖集，将所有连边删除（因为已经覆盖），将 $ k $ 减少 $ 1 $，重复以上过程直到 $ k<0 $（即无解）或不存在度数大于 $ k $ 的点。

本代码中使用了线段树找最大值，但是因为只用找 $ k $ 次最大值且 $ k $ 很小其实没必要。

若未被覆盖边数大于 $ k^2 $，则无解，因为每个点度数不超过 $ k $，$ k $ 次选点最多覆盖 $ k^2 $ 条边（实际上不加这个特判也可过）。

此时我们剩下很多孤点，不超过 $ k^2 $ 条边，考虑设计爆搜枚举。每次覆盖一条未被覆盖的边，选择选入两个端点还是选入一个端点，**注意未被选入点覆盖集的点的状态需要设计为不可被选而不是未被选，否则会算重。**

如果所有边已经被覆盖，即剩下的全是孤点，可以直接组合数解决，需要用杨辉三角预处理组合数。

因为每次至少选入 $ 1 $ 个点以实现覆盖，所以最多搜 $ k $ 层，复杂度有保证。

一种写假的方式是将已经覆盖的边未确定是否选入的端点继续搜索，可以通过构造很多个互不相连的的菊花图来卡掉，会把时间复杂度卡到 $ O(2^{k^2}) $ 量级。应该没有这种极限数据所以如果想过的话可以把搜边的顺序随机打乱（实测可过）。

## AC 代码

```
#include <iostream>
#include <cstdio>
#include <algorithm>
#include <vector>
#include <set>
using namespace std;
const int mod = 998244353;
const int N = 1e5 + 5;
const int K = 19;
int T;
int n, m, k;
vector<int> g[N];
int deg[N];
struct node {
	int id;
	int val;
} d[N * 4], zero;
node operator+(node p1, node p2) {
	node res = zero;
	if(p1.val < p2.val) {
		res.id = p2.id, res.val = p2.val;
	} else {
		res.id = p1.id, res.val = p1.val;
	}
	return res;
}
void build(int s, int t, int p) {
	if(s == t) {
		d[p].id = s, d[p].val = deg[s];
		return;
	}
	int mid = (s + t) >> 1;
	build(s, mid, p * 2);
	build(mid + 1, t, p * 2 + 1);
	d[p] = d[p * 2] + d[p * 2 + 1];
}
void update(int x, int v, int s, int t, int p) {
	if(s == t) {
		d[p].val = v;
		return;
	}
	int mid = (s + t) >> 1;
	if(x <= mid) update(x, v, s, mid, p * 2);
	else update(x, v, mid + 1, t, p * 2 + 1);
	d[p] = d[p * 2] + d[p * 2 + 1];
}
int valid[N];
struct Edge {
	int u;
	int v;
	Edge(int uu, int vv) {
		u = uu;
		v = vv;
	}
};
bool operator<(Edge p1, Edge p2) {
	if(p1.u != p2.u) return p1.u < p2.u;
	return p1.v < p2.v;
}
vector<Edge> eg;
int c[N][K];
int ind;
int ans = 0;
int sta[N];
void solve(int csn) {
	if(csn > k) return;
	int id = -1;
	for(int i = 0; i < eg.size(); i++) {
		if(sta[eg[i].u] == 2 && sta[eg[i].v] == 2) return;
		if(sta[eg[i].u] != 1 && sta[eg[i].v] != 1) {
			id = i;
			break;
		}
	}
	if(id == -1) {
		ans += c[ind][k - csn];
		ans %= mod;
		return;
	}
	int u, v;
	u = eg[id].u, v = eg[id].v;
	int tu, tv;
	tu = sta[u], tv = sta[v];
	if(tu == 2 && tv == 2) return;
	for(int su = 1; su <= 2; su++) {
		for(int sv = 1; sv <= 2; sv++) {
			if(su == 2 && sv == 2) continue;
			if(tu != 0 && su != tu) continue;
			if(tv != 0 && sv != tv) continue;
			sta[u] = su, sta[v] = sv;
			ind -= (int)(tu == 0) + (int)(tv == 0);
			solve(csn + (int)(tu == 0 && su == 1) + (int)(tv == 0 && sv == 1));
			ind += (int)(tu == 0) + (int)(tv == 0);
		}
	}
	sta[u] = tu, sta[v] = tv;
}
set<Edge> se;
int main() {
	scanf("%d", &T);
	c[0][0] = 1;
	for(int i = 1; i <= 100000; i++) {
		c[i][0] = 1;
		for(int j = 1; j <= min(i, 18); j++) c[i][j] = (c[i - 1][j] + c[i - 1][j - 1]) % mod;
	}
	for(int ti = 1; ti <= T; ti++) {
		scanf("%d%d%d", &n, &m, &k);
		int u, v;
		for(int i = 1; i <= n; i++) {
			g[i].clear();
			deg[i] = 0;
			valid[i] = 1;
		}
		se.clear();
		ans = 0;
		eg.clear();
		for(int i = 1; i <= m; i++) {
			scanf("%d%d", &u, &v);
			if(u > v) swap(u, v);
			if(se.find(Edge(u, v)) != se.end()) continue;
			se.insert(Edge(u, v));
			g[u].push_back(v);
			g[v].push_back(u);
			deg[u]++;
			deg[v]++;
		}
		build(1, n, 1);
		while(k >= 0) {
			u = d[1].id;
			if(deg[u] <= k) break;
			valid[u] = 0;
			update(u, 0, 1, n, 1);
			deg[u] = 0;
			k--;
			for(int i = 0; i < g[u].size(); i++) {
				v = g[u][i];
				deg[v]--;
				update(v, deg[v], 1, n, 1);
			}
		}
		if(k < 0) {
			printf("0\n");
			continue;
		}
		for(int i = 1; i <= n; i++) {
			for(int j = 0; j < g[i].size(); j++) {
				v = g[i][j];
				if((valid[i] == 1) && (valid[v] == 1) && i < v) {
					eg.push_back(Edge(i, v));
				}
			}
		}
		if(eg.size() > k * k) {
			printf("0\n");
			continue;
		}
		ind = 0;
		for(int i = 1; i <= n; i++) {
			if(valid[i] == 1) ind++;
		}
		solve(0);
		printf("%d\n", ans);
	}
	return 0;
}
```
