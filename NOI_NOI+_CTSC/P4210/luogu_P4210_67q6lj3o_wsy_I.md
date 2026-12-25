一道最小割好题。

由于我是做完了[这道题](https://www.luogu.com.cn/problem/P1361)才来的，所以这道题对我来说建模相对容易一些。

默认读者会最小割。

## 建图

先考虑单个城市的放置。首先建立超级源点和超级汇点，向每一个城市连接价值为这个城市放在两边的价值。

对于 $1$ 号和 $n$ 号，特殊考虑。因为 $1$ 号和 $n$ 号被放在两边的价值都为 $0$，所以向两边都连一条价值为 $0$ 的边？不对啊，这一条边不用连，因为权值为 $0$ 的边显然不会对最大流有影响。

但是我们要满足一个约束：$1$ 号和 $n$ 号在割开之后必须在不同侧。因此，我们从源点向 $1$ 连一条价值为 $\infin$ 的边，从 $n$ 向汇点连一条价值为 $\infin$ 的边。

现在图大概就长这样了，其中边上的红色字体表示边权。（图丑勿喷）：

![](https://cdn.luogu.com.cn/upload/image_hosting/dfvniz4l.png)

接着讨论道路的情况。其实道路在两边的条件，可以被写作这样：

- 如果道路的两端都在 $A$ 国家，那么获得 $EA_i$ 的收益。
- 如果道路的两端都在 $B$ 国家，那么获得 $EB_i$ 的收益。
- 否则，扣除 $EC_i$ 的收益。

那么就很好做了。我们先考虑只有前 $2$ 个条件的情况。对于每一个约束建两个虚点。然后，从源点向第一个虚点连一条价值为 $EA_i$ 的边，从第二个虚点向汇点连一条价值为 $EB_i$ 的边。

由于所有的节点对于这个约束的绑定不能被割掉，所以我们从第一个虚点向两边的节点都连一条价值为 $\infin$ 的边。从所有的节点向另一个虚点连一条价值为 $\infin$ 的边。

接着，扣除 $EC_i$ 的收益我们就认为是这条道路修建带来的收益变多了，变多了 $EC_i$。那么初始的收益也要加上 $EC_i$，因为假如一条道路不修的话会减一个 $EC_i$，而题目实际上是不会减去 $EC_i$ 的。

总价值（假如没有减去最小割）为：

$$\sum_{i=2}^{n-1}(VA_i+VB_i) + \sum_{i=1}^{m}(EA_i+EB_i+EC_i)$$

图建出来现在就长这样了（假设建了一条连接 $2$ 和 $n$ 的边，黄色的节点代表虚点，蓝色的边权表示新添加的边权）：

![](https://cdn.luogu.com.cn/upload/image_hosting/3ux8dgkt.png)

然后把最小割跑出来，总价值减去最小割就是答案。

记得这道题的边很多，尽量数组往大了开。~~由于数组开了 $10^6$ 喜提最大点 553ms。~~

::::success[代码]
```cpp
#include <bits/stdc++.h>
#define int long long
#define endl '\n' 
using namespace std;
const int N = 1e6 + 10;
const int M = 4e6 + 10;
const int INF = 0x3f3f3f3f3f;
int n, m, va[N], vb[N], u[M], v[M], ea[M], eb[M], ec[M], cnt, at;
struct node { int to, w, nex; } e[M];
int head[N], tot = -1;
void adde(int u, int v, int w) {
	e[++ tot] = {v, w, head[u]};
	head[u] = tot;
	e[++ tot] = {u, 0, head[v]};
	head[v] = tot;
}
int dep[N];
queue<int> q;
bool bfs(int s) {
	memset(dep, 0, sizeof dep);
	dep[s] = 1;
	q.push(s);
	while(!q.empty()) {
		int u = q.front();
		q.pop();
		for(int i = head[u]; i != -1; i = e[i].nex) {
			int v = e[i].to;
			if(e[i].w && !dep[v]) {
				dep[v] = dep[u] + 1;
				q.push(v);
			}
		}
	}
	return dep[2] != 0;
}
int cur[N];
int dfs(int u, int flow) {
	if(u == 2) return flow;
	int delta = flow;
	for(int i = cur[u]; i != -1; i = e[i].nex) {
		cur[u] = i;
		int v = e[i].to;
		if(dep[v] == dep[u] + 1 && e[i].w) {
			int f = dfs(v, min(delta, e[i].w));
			delta -= f;
			e[i].w -= f;
			e[i ^ 1].w += f;
			if(delta == 0) break;
		}
	}
	return flow - delta;
}
int mf;
void dinic() {
	while(bfs(1)) {
		memcpy(cur, head, sizeof head);
		mf += dfs(1, INF);
	}
}
signed main() {
	ios :: sync_with_stdio(0);
	cin.tie(0); cout.tie(0);
	memset(head, -1, sizeof head);
	cin >> n >> m;
	adde(1, 3, INF);
	adde(n + 2, 2, INF);
	for(int i = 2; i <= n - 1; i ++) {
		cin >> va[i];
		adde(1, i + 2, va[i]);
		at += va[i];
	}
	for(int i = 2; i <= n - 1; i ++) {
		cin >> vb[i];
		adde(i + 2, 2, vb[i]);
		at += vb[i];
	}
	cnt = n + 2;
	for(int i = 1; i <= m; i++) {
		cin >> u[i] >> v[i] >> ea[i] >> eb[i] >> ec[i];
		cnt ++;
		adde(1, cnt, ea[i] + ec[i]);
		adde(cnt, u[i] + 2, INF);
		adde(cnt, v[i] + 2, INF);
		cnt ++; 
		adde(cnt, 2, eb[i] + ec[i]);
		adde(u[i] + 2, cnt, INF);
		adde(v[i] + 2, cnt, INF);
		at += ea[i] + eb[i] + ec[i];
	}
	dinic();
	cout << at - mf << endl;
	return 0;
}
```
::::
