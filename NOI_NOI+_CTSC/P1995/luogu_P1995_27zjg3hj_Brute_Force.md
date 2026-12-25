由于路线有无数种，我们无法在无限多的路线中不凭借特点进行决策。所以，我们可以得知最优路线一定有一些性质。

下面是解题的几个步骤。

::::info[第一步：猜]
:::info[性质 1：不走回头路]
一条路来回走肯定不优，路线一定是一条向右的路线。

这个结论非常好想，因此作为第一条性质。
:::
:::info[性质 2：一定是折线]
一条路线如果是曲线也不会优，两点之间线段最短，因此一定是由若干条线段组成的。

这个结论也比较好想，因此作为第二条结论。
:::
:::info[性质 3：拐点一定是关键点]
**关键点**定义：由各个矩形顶点以及起点、终点组成的点集。

想象一下，我们如果没有矩形的限制，那肯定是起点和终点一连距离最短。

如果不能取起点和终点相连的那一条线段，那么肯定希望取的某一条线段偏离标准线段的角度尽量小。因此，我们折点的拐点就选在**关键点**上，这样就能把偏离量撑到最小。

这个结论不太好想，因此作为第三条结论。
:::
::::

::::info[第二步：证]
:::info[性质 1 证明]
这个没有什么好说的，往回走的路纯粹浪费距离。
:::
:::info[性质 2 证明]
这个证明起来也是相当简单，我们可以在有限区域内将一条曲线拆分成若干条线段相连。
:::
:::info[性质 3 证明]
这个性质证明起来比较困难。

我们考虑起点的纵坐标小于终点的纵坐标的情况。那么把纵坐标大于终点的纵坐标的情况上下对称一下，就形成了我们讨论的情况，这样简化了问题。

下面是一张示例图：

![](https://cdn.luogu.com.cn/upload/image_hosting/ucw6a02u.png)

我们可以从终点出发，向各个点连线。折线必然会与 $KL$ 这样的边有交点。对于终点 $N$ 来说，$K$ 是最佳的交点，而对于其他点比如像 $Z$，可以对 $\triangle WNK$ 和 $\triangle WNZ$ 用勾股定理证明非最优。而对于 $K$ 来说，在 $EF$ 上的交点选 $D$ 更优。那在 $K,D$ 之间的点呢？可以用两点之间线段最短证明，不存在任意其他距离，比 $|KD|$ 的代价更优。以此类推，可以推到起点。至此，证毕。
:::
::::

那么根据这些性质，以及 $n$ 的范围较小，我们很快就能想到建图。但这里还有一个难点，就是 $O(n^3)$ 的暴力建图是我们无法忍受的。考虑优化建图，发现建图的瓶颈在于如何判定是否可行。所以这其中必有玄机。

::::info[玄机是什么]
首先我们肯定要枚举每个**关键点**。

玄机就在于，随着 $x$ 的变大，矩形限制的增多，可行的连线也变得越少。

这是非常重要的一条性质，由此，我们不再需要一个一个节点判定过去，只要在限制条件内，两点之间必能连线。那么，我们就按 $x$ 排序**关键点**，对于当前枚举的点，我们每遇到一个矩形竖直的边就改变这个点能连出的**斜率上下界**。我们就可以用 $O(n)$ 的代价完成该点的连边。
::::

我们发现玄机以后，直接将 $O(n^3)$ 的建图复杂度降为了 $O(n^2)$ 的时间复杂度，所有瓶颈就此解决。

剩下的交给 Dijkstra。由于本图是个 DAG，还可以 DP。这里我选择了前者，时间复杂度为 $O(n^2 \log ^2n)$。后者的时间复杂度为 $O(n^2)$。

代码：
```cpp
#include <bits/stdc++.h>
using namespace std;
const int N = 2e5 + 5;
const double INF = 1e18, eps = 1e-12;
typedef pair <int, double> P1;
typedef pair <double, int> P2;
struct node {
	int x, y, f1, f2;
	bool operator < (const node &nd) {return x < nd.x;}
} p[N];
vector <P1> g[N];
bitset <N> vis;
priority_queue <P2, vector <P2>, greater <P2> > q;
int n, x_1[N], x_2[N], y_1[N], y_2[N], m, sx, sy, tx, ty, s, t;
double dis[N],v;
double calc (node p1, node p2) {return sqrt (pow (p1.x - p2.x, 2) + pow (p1.y - p2.y, 2));}
void dijkstra () {
	for (int i = 1; i <= m; i++)
		dis[i] = 1e18;
	dis[s] = 0;
	q.push ({dis[s], s});
	while (!q.empty ()) {
		int u = q.top ().second;
		q.pop ();
		if (vis[u]) continue;
        vis[u] = 1;
		for (auto nd : g[u]) {
			int v = nd.first;
			double w = nd.second;
			if (dis[u] + w < dis[v]) {
				dis[v] = dis[u] + w;
				q.push ({dis[v], v});
			}
		}
	}
}
int main () {
	ios :: sync_with_stdio (0);
	cin.tie (0), cout.tie (0);
	cin >> n;
	for (int i = 1; i <= n; i++)
		cin >> x_1[i] >> y_1[i] >> x_2[i] >> y_2[i];
    cin >> sx >> sy >> tx >> ty >> v;
	m = 1, p[1] = {sx, sy, 0, 0};
	for (int i = 1; i < n; i++) {
		if (x_2[i] > tx) break;
		int l = max (y_1[i], y_1[i + 1]);
		int h = min (y_2[i], y_2[i + 1]);
		p[++m] = {x_2[i], l, 1, 0};
		p[++m] = {x_2[i], h, 1, 1};
	}
    p[++m] = {tx, ty, 0, 0};
	sort (p + 1, p + m + 1);
    for (int i = 1; i <= m; i++) {
        if (fabs (p[i].x - sx) < eps && fabs (p[i].y - sy) < eps) s = i;
        if (fabs (p[i].x - tx) < eps && fabs (p[i].y - ty) < eps) t = i;
    }
	for (int i = 1; i <= m; i++) {
		double l = -INF, h = INF;
		for (int j = i + 1; j <= m; j++) {
			if (p[j].x == p[i].x) {
				g[i].push_back ({j, fabs (p[i].y - p[j].y)});
				continue;
			}
			double k = (p[j].y - p[i].y) * 1.0 / (p[j].x - p[i].x);
			if (k >= l - eps && k <= h + eps)
				g[i].push_back ({j, calc (p[i], p[j])});
			if (p[j].f1 && !p[j].f2) l = max (l, k);
			if (p[j].f1 && p[j].f2) h = min (k, h);
		}
	}
	dijkstra ();
	return printf ("%.8lf", dis[t] / v) & 0;
}
```
