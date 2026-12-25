### Preface

本题解部分记号含义：

- $(u,v,w)$，表示边 $u\rightarrow v$，权值为 $w$。
- $(u,v)$，表示边 $u\rightarrow v$。
- $w_{v,u}$，表示边 $(v,u)$ 的权值。

### Analysis

如果最短路已经被求出，此时断掉最短路上的一条边，那么有结论：新的最短路一定 **有且仅有一段路**（注意这里不是一条边）不在原来的最短路上。

证明是很显然的，因为要是有 $k\ge 2$ 段路不在原来的最短路上，那么把其中的 $k-1$ 段路挪到原来的最短路上，该路径的长度一定不会变长。$\square$

回到本题，我们发现只有当 BOSS 守住最短路上的边时，我们才有必要找新的最短路。而根据上面的结论，我们只需要从最短路中挪走一段，关键就在于找到这一段。

![](https://cdn.luogu.com.cn/upload/image_hosting/8hvp9oot.png)

首先，我们找到 $1\rightarrow n$ 的最短路，称为 **原最短路**，接着，求出 $1\rightarrow i$ 的最短路 $dis1_i$ 和 $i\rightarrow n$ 的最短路 $dis2_i$。然后，按照 $1\rightarrow n$ 的顺序给 **原最短路** 的边从小到大编号，别的边的编号设为 $0$。（如图所示，设边权均相等，那么 **原最短路** 为 $1\rightarrow 2\rightarrow 3\rightarrow 6$。给这三条边分别编号 $1,2,3$）。

设 $l_u$ 表示最小的不在 $1\rightarrow u$ 的最短路上但在 **原最短路** 上的边的编号，$r_u$ 表示最大的不在 $u\rightarrow n$ 的最短路上但在 **原最短路** 上的边的编号。（例如图中 $l_1=1,l_2=2,l_4=2,r_5=2$）。

接下来，若我们枚举 **原最短路** 上的边 $i$ 被删掉，就相当于强制走某条边 $(u,v,w)$，使得不能回到边 $i$，我们需要维护这些强制走的边的最短路的最小值。（例如图中枚举第 $2$ 条边被删掉，强制走的边可能是 $(2,4),(4,5),(5,3)$）。

当枚举到边 $i$ 时，如果强制选择了边 $(u, v, w)$，那么一定有 $l_u\le i,~r_v\ge i$。像扫描线那样，我们把这样的边 $(u,v,w)$ 存两份，一份存在 $l_u$，另一份存在 $r_v$，当 $i$ 枚举到 $l_u$ 时，将强制走过边 $(u,v,w)$ 的最短路 $dis1_u+w+dis2_v$ 加入 multiset（可能还要考虑反向边的细节），用 multiset 中的最小值更新答案，当 $i$ 枚举到 $r_v$ 时，从 multiset 中删掉该值。

最后，关于怎么求 $l_u$ 和 $r_u$。以求 $l_u$ 为例，**原最短路** 上的点的 $l_u$ 是很好求的，而发现如果存在点 $v$ 满足 $dis1_u= dis1_v+w_{v,u}$，就可以用 $l_v$ 来更新 $l_u$，即 $l_u\gets \min(l_u,l_v)$。所以把所有点按照 $dis1$ 从小到大排序，排完序以后递推就好了。

视 $n,m$ 同级，时间复杂度 $O(n\log n)$，常数很大。此外，注意当不论怎么删边都是最短路时，要输出 $m$。

### Implementation

```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long LL;
typedef pair<LL, int> PLI;
const int N = 1e5 + 10, M = 4e5 + 10;

struct Edge { int u, v, w; } ed[M];
int n, m;
int h[N], e[M], ne[M], w[M], idx, pre[N], l[N], r[N], tot, t[N], cnt;
LL dis1[N], dis2[N], res;
bool vis[N], st[M];
vector<LL> dp1[M], dp2[M];
multiset<LL> mn;

void add(int a, int b, int c) { e[idx] = b, w[idx] = c, ne[idx] = h[a], h[a] = idx++; }
bool cmp1(int a, int b) { return dis1[a] < dis1[b]; }
bool cmp2(int a, int b) { return dis2[a] < dis2[b]; }

void dijkstra(int s, LL *dis) {
	memset(vis, false, sizeof vis);
	priority_queue<PLI, vector<PLI>, greater<PLI> > heap;
	dis[s] = 0;
	heap.push({ 0, s });
	while (!heap.empty()) {
		int u = heap.top().second;
		heap.pop();
		if (vis[u]) continue;
		vis[u] = true;
		for (int i = h[u]; ~i; i = ne[i]) {
			int v = e[i];
			if (dis[v] > dis[u] + w[i]) {
				dis[v] = dis[u] + w[i];
				if (s == 1) pre[v] = i;
				if (!vis[v]) heap.push({ dis[v], v });
			}
		}
	}
}

int main() {
	memset(h, -1, sizeof h);
	memset(dis1, 0x3f, sizeof dis1), memset(dis2, 0x3f, sizeof dis2);
	cin >> n >> m;
	for (int i = 1; i <= m; i++) {
		int a, b, c;
		cin >> a >> b >> c;
		add(a, b, c), add(b, a, c);
		ed[i] = { a, b, c };
	}
	dijkstra(1, dis1), dijkstra(n, dis2);
	memset(l, 0x3f, sizeof l);
	l[1] = 1;
	for (int i = n; i != 1; i = e[pre[i] ^ 1]) tot++, st[pre[i]] = st[pre[i] ^ 1] = true;
	for (int i = n, cnt = tot + 1; i != 1; i = e[pre[i] ^ 1], cnt--) l[i] = cnt, r[i] = cnt - 1;
	for (int i = 1; i <= n; i++) t[i] = i;
	sort(t + 1, t + n + 1, cmp1);
	for (int i = 1; i <= n; i++) {
		int u = t[i];
		for (int i = h[u]; ~i; i = ne[i]) {
			int v = e[i];
			if (st[i]) continue;
			if (dis1[u] + w[i] == dis1[v] && l[v] > l[u]) l[v] = l[u];
		}
	}
	for (int i = 1; i <= n; i++) t[i] = i;
	sort(t + 1, t + n + 1, cmp2);
	for (int i = 1; i <= n; i++) {
		int u = t[i];
		for (int i = h[u]; ~i; i = ne[i]) {
			int v = e[i];
			if (st[i]) continue;
			if (dis2[u] + w[i] == dis2[v] && r[v] < r[u]) r[v] = r[u];
		}
	}
	for (int i = 1; i <= m; i++) {
		if (st[(i - 1) << 1]) continue;
		int u = ed[i].u, v = ed[i].v, w = ed[i].w; // 注意考虑反向边。
		if (l[u] <= r[v]) {
			dp1[l[u]].push_back(dis1[u] + w + dis2[v]);
			dp2[r[v]].push_back(dis1[u] + w + dis2[v]);
		}
		if (l[v] <= r[u]) {
			dp1[l[v]].push_back(dis1[v] + w + dis2[u]);
			dp2[r[u]].push_back(dis1[v] + w + dis2[u]);
		}
	}
	for (int i = 1; i <= tot; i++) {
		for (LL x : dp1[i]) mn.insert(x);
		if (*mn.begin() > res) res = *mn.begin(), cnt = 1;
		else if (*mn.begin() == res) cnt++;
		for (LL x : dp2[i]) mn.erase(mn.find(x));
	}
	if (res == dis1[n]) cnt = m; // 特判答案为 m 的情况。
	cout << res << " " << cnt << "\n";
	return 0;
}
```
