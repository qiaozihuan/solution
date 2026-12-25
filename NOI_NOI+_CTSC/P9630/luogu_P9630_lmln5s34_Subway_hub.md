一道非常神秘综合的计算几何，思维含量还是蛮高的。

对于这么一道题，直接看 Kotori 是否能穿过会非常复杂，但是我们可以换一个角度看问题：障碍物将 Kotori 拦住的小代价是什么？我们成为了拦截 Kotori 的人。

什么时候障碍物会将 Kotori 拦住？相当于左边界（定义为 $0$ 节点）和右边界（定义为 $n+1$ 节点）是连通的。

换句话说，我们（你也可以认为障碍物们）可以定义代价 $w_{i,j}$ 为在 $i$ 障碍物与 $j$ 障碍物（把它们看做 $i$ 和 $j$ 节点）连一条边，那么根据木桶原理，拦截能力取决于最小的地方，而障碍物会让这个值尽可能大，穿过这个 $n$ 个节点的答案是个最大的最小路径，这个我们可以用一个 Dijsktra 解决，在所有路径中让其中最小值尽可能大！

上面的有点绕，细细评鉴一下。

这样我们把二维平面问题转化为图论，接着就是考虑代价。

根据题目要求的，代价 $w_{i,j}$ 就是只考虑穿过 $i$ 和 $j$ 节点所需的最大 $v_x$，因为要。考虑到我们可以枚举端点（因为极限情况下端点一定取到最小），接着按题意计算即可：

$w_{i,j}= \frac {\Delta x}{t_{通过}}=\frac{\Delta x}{\frac {\Delta y}{v_y}}=v_y \times \frac {\Delta x}{\Delta y}$

但我们要考虑特殊情况：

1. 绝对的死路：两个障碍物 $y$ 有交集，但本该在左边的障碍物其 $x$ 值大于右侧，说明被严格封死，代价 $+ \infty$。

2. 枚举端点时，若 $y$ 相等则无意义跳过。

3. 如果 $y1\not =y2$，那么如果 $x1<x2$，则中间有空隙，可以直接穿过去，所以代价中应该是 $\max (0,\Delta x)$。

这样我们就做完了：

```cpp
#include <iostream>
#include <vector>
#include <iomanip>
#include <queue>
using namespace std;
namespace CZW {
#define endl "\n"
#define vec std::vector
#define pb push_back
#define eb emplace_back
	using ll = long long;
	using ull = unsigned long long;
	using i128 = __int128;
	constexpr double inf = 1e9;
	void init() {
//		freopen("1.in","r",stdin);
//		freopen("my.out","w",stdout);
		ios::sync_with_stdio(false);
		cin.tie(nullptr);
		cout.tie(nullptr);
	}
	struct Node {
		int x1, y1, x2, y2;
		Node (int _1 = 0, int _2 = 0, int _3 = 0, int _4 = 0) : x1(_1), y1(_2), x2(_3), y2(_4) {}
	};
	void Main() {
		int n, m, v;
		cin >> n >> m >> v;
		vec<Node> a(n + 1);
		for (int i = 1; i <= n; ++i) cin >> a[i].x1 >> a[i].y1 >> a[i].x2 >> a[i].y2;
		auto get = [&](const Node & x, const Node & y)->double{//两个障碍物最大代价
			double mi = max(min(x.y1, x.y2), min(y.y1, y.y2));
			double ma = min(max(x.y1, x.y2), max(y.y1, y.y2));
			if (mi <= ma) {
				double mid = (mi + ma) / 2.0;
				auto get_x = [&](const Node & aa, double y, bool is)->double{
					if (aa.y1 == aa.y2) return is ? max(aa.x1, aa.x2) : min(aa.x1, aa.x2);
					return aa.x1 + (aa.x2 - aa.x1) * (y - aa.y1) / (double)(aa.y2 - aa.y1);
				};
				if (get_x(x, mid, true) - get_x(y, mid, false) >= 1e-8) return inf;
			}
			ma = 0;
			vec<pair<int, int>> p1 = {{x.x1, x.y1}, {x.x2, x.y2}}, p2 = {{y.x1, y.y1}, {y.x2, y.y2}};
			for (auto [x1, y1] : p1) {
				for (auto [x2, y2] : p2) {
					if (y1 != y2) {
						ma = max(ma, (double)v * max(0, x1 - x2) / abs(y1 - y2));
					}
				}
			}
			return ma;
		};
		vec<double> dis(n + 2, -1.0);
		dis[0] = inf;
		priority_queue<pair<double, int>> q;
		q.emplace(inf, 0);
		while (!q.empty()) {
			auto [d, u] = q.top();
			q.pop();
			if (d < dis[u]) continue;
			if (u == n + 1) break;
			for (int nxt = 1; nxt <= n + 1; ++nxt) {
				if (u == nxt) continue;
				double w = 0;
				if (u == 0 && nxt == n + 1) w = 0;
				else if (!u) {
					w = min(a[nxt].x1, a[nxt].x2) == -m ? inf : 0;
				} else if (nxt == n + 1) {
					w = max(a[u].x1, a[u].x2) == m ? inf : 0;
				} else {
					w = get(a[u], a[nxt]);//获取连接的最大价值
				}
				double nd = min(d, w);//当前答案取决于这段路中最小的一个
				if (nd > dis[nxt]) {
					dis[nxt] = nd;
					q.emplace(nd, nxt);
				}
			}
		}
		if (dis[n + 1] >= inf / 2) cout << -1 << endl;
		else cout << fixed << setprecision(10) << dis[n + 1];
	}
}
int main() {
	CZW::init();
	int Test = 1;
//	cin >> Test;
	while (Test--)
		CZW::Main();
	return 0;
}
```

感觉非常巧妙！！
