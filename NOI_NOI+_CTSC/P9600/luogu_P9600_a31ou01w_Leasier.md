- **Subtask 1：$dis_{x, y} \geq 2k$。**

此时 $x, y$ 可达的点至多只有一个交点，且如果存在交点，其一定固定。

对于不交的情况，我们预处理 $x, y$ 出发的最短路，直接排序后取前若干小即可；对于恰有一个交点的情况，特判即可。

时间复杂度为 $O(\sum n \log n)$。

- **Subtask 2 ~ 4：一条链。**

此时不交的情况仍然容易处理，我们只需要考虑在中间部分相交的情况。

对于任意一个 $i$，我们有三种选择：

- 花费 $a_i = \min(dis_{x, i}, dis_{y, i})$ 的代价，答案增加 $1$。
- 花费 $b_i = \max(dis_{x, i}, dis_{y, i})$ 的代价，答案增加 $2$。
- 如果 $i$ 不在 $(x, y)$ 路径上，我们还可以不花费代价，答案不变。
- **一个 $i$ 产生了 $a_i$ 的代价当且仅当 $i$ 在 $(x, y)$ 路径上或其存在相邻点产生了代价。**
- **一个 $i$ 产生了 $b_i$ 的代价当且仅当 $i$ 在 $(x, y)$ 路径上且其到 $x, y$ 中远端的路径上远近端相同的部分全部产生了 $b$ 的代价，或其存在相邻点产生了 $b$ 的代价。**

对于 $(x, y)$ 路径上的 $i$，注意到我们的花费至少为 $a_i$，则我们先花掉 $a_i$ 的代价，然后令 $a_i \leftarrow b_i - a_i, b_i \leftarrow \infty$ 即可。

此时问题变为以下形式：

- 对于一个 $i$，我们要么不花费代价、答案不变，要么花费 $a_i$ 的代价、答案增加 $1$，要么花费 $b_i$ 的代价、答案增加 $2$。
- 要求代价和 $\leq k$，求答案最大值。

如果不考虑前面的神秘限制，我们可以直接把 [CF436E Cardboard Box](https://www.luogu.com.cn/problem/CF436E) 的贪心搬过来。

注意到事实上从 $x \to y$ 走时一开始 $b_i$ 单调递减、在跨过远近端交界处后 $b_i$ 单调递增，则直接贪心必然会从中间开始选；而对于路径外的部分，随着远离路径端点 $a_i, b_i$ 单调递增、$b_i - a_i$ 不变，则直接贪心必然从近到远选、在反悔时选哪个都等价，于是我们直接做即可。

时间复杂度为 $O(\sum n \log n)$。

- **Subtask 5 ~ 9：无特殊限制。**

注意到对于链上任意点的“子树”，我们使用上面的贪心必然：在选 $a_i, b_i$ 时先选祖先再选自己，在反悔时选哪个都等价，于是我们仍然直接做即可。这一点与链上的情况几乎一致。

时间复杂度为 $O(\sum n \log n)$。

代码：
```cpp
#include <algorithm>
#include <queue>
#include <vector>
#include <functional>
#include <cstdlib>
#include "closing.h"

using namespace std;

typedef long long ll;

typedef struct {
	int nxt;
	int end;
	int dis;
} Edge;

typedef struct Node_tag {
	ll dis;
	int pos;
	Node_tag(ll dis_, int pos_){
		dis = dis_;
		pos = pos_;
	}
} Node1;

int cnt;
int head[200007];
Edge edge[400007];

bool operator <(const Node1 a, const Node1 b){
	return a.dis > b.dis;
}

typedef struct {
	ll dis[200007];
	ll sum[200007];
	bool vis[200007];
	queue<int> q;
	
	inline void init(int n){
		for (int i = 1; i <= n; i++){
			dis[i] = 0x7fffffffffffffffll;
			vis[i] = false;
		}
	}
	
	inline void bfs(int start){
		dis[start] = 0;
		q.push(start);
		while (!q.empty()){
			int cur = q.front();
			q.pop();
			for (int i = head[cur]; i != 0; i = edge[i].nxt){
				int x = edge[i].end;
				if (dis[x] == 0x7fffffffffffffffll){
					dis[x] = dis[cur] + edge[i].dis;
					q.push(x);
				}
			}
		}
	}
} Graph;

typedef struct Node2_tag {
	int pos;
	ll x;
	ll y;
	Node2_tag(){}
	Node2_tag(int pos_, ll x_, ll y_){
		pos = pos_;
		x = x_;
		y = y_;
	}
} Node2;

Graph g1, g2;
int vis1[200007];
ll save[400007];
bool vis2[200007];
Node2 a[200007];
priority_queue<Node2> q1;
priority_queue<Node2, vector<Node2>, greater<Node2> > q2;

bool operator <(const Node2 a, const Node2 b){
	return a.x > b.x;
}

bool operator >(const Node2 a, const Node2 b){
	return a.y > b.y;
}

inline void init(int n){
	cnt = 0;
	for (int i = 1; i <= n; i++){
		head[i] = 0;
	}
}

inline void add_edge(int start, int end, int dis){
	cnt++;
	edge[cnt].nxt = head[start];
	head[start] = cnt;
	edge[cnt].end = end;
	edge[cnt].dis = dis;
}

inline int solve(int n, int m, ll k, bool flag){
	int ans = 0;
	while (!q1.empty()) q1.pop();
	while (!q2.empty()) q2.pop();
	for (int i = 1; i <= n; i++){
		vis1[i] = 0;
		vis2[i] = false;
	}
	for (int i = 1; i <= m; i++){
		vis2[a[i].pos] = true;
		q1.push(a[i]);
	}
	for (int i = 1; i <= n; i++){
		if (!vis2[i]){
			ll x = max(g1.dis[i], g2.dis[i]);
			q1.push(Node2(i, min(g1.dis[i], g2.dis[i]), x));
			q2.push(Node2(i, 0, x));
		}
	}
	if (flag) q1.push(Node2(0, 0, 4e18));
	while (true){
		ll x, y;
		while (!q1.empty() && vis1[q1.top().pos] == 2) q1.pop();
		while (!q2.empty() && vis1[q2.top().pos] == 1) q2.pop();
		if (q1.size() <= 1){
			x = 4e18;
		} else {
			Node2 cur = q1.top();
			q1.pop();
			while (!q1.empty() && vis1[q1.top().pos] == 2) q1.pop();
			if (q1.empty()){
				x = 4e18;
			} else {
				x = cur.x + q1.top().x;
			}
			q1.push(cur);
		}
		if (q2.empty()){
			y = 4e18;
		} else {
			y = q2.top().y;
		}
		k -= min(x, y);
		if (k < 0) break;
		if (x < y){
			Node2 p, q;
			while (!q1.empty() && vis1[q1.top().pos] == 2) q1.pop();
			p = q1.top();
			q1.pop();
			while (!q1.empty() && vis1[q1.top().pos] == 2) q1.pop();
			q = q1.top();
			q1.pop();
			if (p.pos != 0){
				vis1[p.pos] = 1;
				q1.push(Node2(p.pos, p.y - p.x, 4e18));
				ans++;
			}
			if (q.pos != 0){
				vis1[q.pos] = 1;
				q1.push(Node2(q.pos, q.y - q.x, 4e18));
				ans++;
			}
		} else {
			Node2 cur = q2.top();
			q2.pop();
			vis1[cur.pos] = 2;
			ans += 2;
		}
	}
	return ans;
}

int max_score(int N, int X, int Y, ll K, vector<int> U, vector<int> V, vector<int> W){
    int m = 0, cnt = 0, must = 0, ans;
	ll sum = 0;
	X++;
	Y++;
	init(N);
	g1.init(N);
	g2.init(N);
	for (int i = 0; i < N - 1; i++){
		U[i]++;
		V[i]++;
		add_edge(U[i], V[i], W[i]);
		add_edge(V[i], U[i], W[i]);
	}
	g1.bfs(X);
	g2.bfs(Y);
	for (int i = 1; i <= N; i++){
		save[++m] = g1.dis[i];
		save[++m] = g2.dis[i];
	}
	sort(save + 1, save + m + 1);
	save[++m] = 4e18;
	for (int i = 1; i <= m; i++){
		sum += save[i];
		if (sum > K){
			ans = i - 1;
			break;
		}
	}
	for (int i = 1; i <= N; i++){
		if (g1.dis[i] + g2.dis[i] == g1.dis[Y]){
			K -= min(g1.dis[i], g2.dis[i]);
			must++;
			a[++cnt] = Node2(i, llabs(g1.dis[i] - g2.dis[i]), 4e18);
		}
	}
	if (K >= 0) ans = max(ans, max(solve(N, cnt, K, false), solve(N, cnt, K, true)) + must);
	return ans;
}
```
